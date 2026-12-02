<script>
  import { onMount } from 'svelte';
  import L from 'leaflet';
  import { createMap, summitMarker, hillMarker, parkingMarker, trackLayer, routeTrack, esc, summitLinks, whPopupLinks, sizeSummitsOnZoom, mapZoom } from '../lib/map.js';
  import { getSummits, getHills, getTrip, getGpxText, gpxUrl, photoUrl, googleMapsUrl, getPace, getZones, saveZones, getLidarZones } from '../lib/store.js';
  import { activationZone, ZONE_SOURCE } from '../lib/elevation.js';
  import { zoneCurrent, zoneFromGpx, ZONE_DROP } from '../lib/zones.js';
  import { showFlash } from '../lib/flash.svelte.js';
  import { paceFor, ridePaceFor, statsMinutes, round5, TERRAINS, COMPANY } from '../lib/pace.js';
  import { parseGpx } from '../lib/gpx.js';
  import { routeWalkMinutes, routeTimes, oneWayKm } from '../lib/plan.js';
  import { fmtDuration } from '../lib/time.js';
  import { routeInfo, tripStats } from '../lib/trip.js';
  import Timetable from '../components/Timetable.svelte';
  import Photos from '../components/Photos.svelte';
  import ElevationProfile from '../components/ElevationProfile.svelte';

  let { id, edit = false } = $props();

  let mapEl;
  let map;
  let trip = $state(null);
  let summitsData = $state(null);
  let hillsData = $state(null);
  let lines = $state({}); // route id -> GPX lines
  let error = $state('');
  let copied = $state(null);
  const trackLayers = new Map();

  const info = $derived(trip && summitsData ? routeInfo(trip, summitsData.byRef) : new Map());
  const multi = $derived((trip?.routes.length ?? 0) > 1);
  const totals = $derived(trip ? tripStats(trip.routes) : null);
  const photos = $derived((trip?.photos ?? []).map((p) => ({ src: photoUrl(id, p.file), caption: p.caption })));

  const summit = (ref) => summitsData?.byRef.get(ref) ?? { ref, name: '?' };
  const hill = (hid) => hillsData?.byId.get(hid);

  // Where you'd drive from to reach route i: the previous route's parking.
  function previousParking(i) {
    for (let j = i - 1; j >= 0; j--) if (trip.routes[j].parking) return trip.routes[j].parking;
    return null;
  }

  // Save the GPX as a file. A plain download link only works for files on this
  // site: in GitHub mode the GPX is on raw.githubusercontent.com, and browsers
  // then ignore `download` and show the XML. So fetch it and save it from here.
  async function downloadGpx(e, r, i) {
    e.preventDefault();
    try {
      const text = await getGpxText(id, r.gpx);
      const url = URL.createObjectURL(new Blob([text], { type: 'application/gpx+xml' }));
      const a = Object.assign(document.createElement('a'), { href: url, download: `${id}-${i + 1}.gpx` });
      document.body.append(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 10000);
    } catch {
      location.href = gpxUrl(id, r.gpx); // fall back to opening it
    }
  }

  async function copyParking(r) {
    await navigator.clipboard.writeText(`${r.parking.lat}, ${r.parking.lon}`);
    copied = r.id;
    setTimeout(() => (copied = null), 1500);
  }

  function focusRoute(rid) {
    const layer = trackLayers.get(rid);
    const r = trip.routes.find((x) => x.id === rid);
    if (layer) map.fitBounds(layer.getBounds(), { padding: [40, 40], maxZoom: mapZoom(map, 14) });
    else if (r?.parking) map.setView([r.parking.lat, r.parking.lon], mapZoom(map, 13, r.parking.lat));
  }

  function highlight(rid) {
    for (const [k, layer] of trackLayers) {
      layer.setStyle({ weight: k === rid ? 6 : 4, opacity: rid && k !== rid ? 0.35 : 0.9 });
    }
  }

  // Activation zones: saved ones from data/zones.json, the rest worked out here
  // from terrain heights and (when you can edit) saved so it's only done once.
  let zones = $state.raw({}); // ref -> zone
  let zoneWorking = $state.raw(new Set()); // refs being worked out
  let zoneFailed = $state.raw(new Set());
  let zoneLayer;
  const zonePolys = new Map(); // ref -> its outline on the map
  let zoneColors = new Map(); // ref -> its route's colour
  let lidarZones = {};
  let zoneBusy = $state.raw(new Set()); // refs being uploaded or removed

  /** Where a zone came from, for tooltips. */
  const zoneSource = (zone) => (zone.manual
    ? `your uploaded GPX${zone.name ? ` "${zone.name}"` : ''}${zone.added ? `, added ${zone.added}` : ''}`
    : zone.source
      ? `surveyed: ${zone.source} terrain${zone.by ? ` by ${zone.by}` : ''}${zone.credit ? `, © ${zone.credit}` : ''}, ${zone.licence}`
      : `estimated from ${ZONE_SOURCE}, about 10 m detail`);
  const zoneKind = (zone) => (zone.manual ? 'Your uploaded GPX' : zone.source ? `Surveyed (${zone.source} LiDAR)` : 'Estimated from terrain tiles');

  function drawZone(ref, zone) {
    zonePolys.get(ref)?.remove();
    zonePolys.delete(ref);
    if (!zone) return;
    const alt = summit(ref).alt;
    // Uploaded and surveyed outlines solid, estimated ones dashed.
    const poly = L.polygon([zone.ring, ...(zone.holes ?? [])], {
      pane: 'zones', color: zoneColors.get(ref), weight: zone.manual ? 2.5 : 2,
      dashArray: zone.manual || zone.source ? null : '5 4', fillOpacity: 0.12,
    })
      .bindTooltip(`${ref} activation zone${alt != null ? `: above ${alt - ZONE_DROP} m` : ''}${zone.truncated ? ' (larger than shown)' : ''}<br><span class="muted">${esc(zoneKind(zone))}</span>`, { sticky: true })
      .addTo(zoneLayer);
    zonePolys.set(ref, poly);
  }

  function setZone(ref, zone) {
    zones = { ...zones, [ref]: zone };
    drawZone(ref, zone);
  }

  /** Work out a summit's zone from terrain heights; returns it, or null if that fails. */
  async function workOutZone(ref) {
    const s = summit(ref);
    if (s.lat == null) return null;
    zoneWorking = new Set([...zoneWorking, ref]);
    try {
      const z = await activationZone(s);
      setZone(ref, z);
      return z;
    } catch (e) {
      console.warn(`Activation zone for ${ref}:`, e);
      zoneFailed = new Set([...zoneFailed, ref]);
      return null;
    } finally {
      zoneWorking = new Set([...zoneWorking].filter((r) => r !== ref));
    }
  }

  async function loadZones(colors) {
    // Your uploaded zones first, then surveyed (LiDAR) ones, then ones worked out
    // earlier, then work out the rest.
    zoneColors = colors;
    const [lidar, saved] = await Promise.all([getLidarZones(), getZones().catch(() => ({}))]);
    lidarZones = lidar;
    if ([...colors.keys()].some((ref) => lidar[ref] && !saved[ref]?.manual)) {
      map.attributionControl.addAttribution('Surveyed zones: AD8IS, Scottish Remote Sensing Portal LiDAR (OGL v3)');
    }
    const added = {};
    for (const ref of colors.keys()) {
      const known = saved[ref]?.manual ? saved[ref] : lidar[ref] ?? (zoneCurrent(saved[ref]) ? saved[ref] : null);
      if (known) { setZone(ref, known); continue; }
      const z = await workOutZone(ref);
      if (z) added[ref] = z;
    }
    if (edit && Object.keys(added).length) {
      saveZones(added).catch((e) => console.warn("Couldn't save activation zones:", e));
    }
  }

  async function uploadZone(ref, input) {
    const file = input.files?.[0];
    input.value = ''; // so choosing the same file again still fires
    if (!file) return;
    zoneBusy = new Set([...zoneBusy, ref]);
    try {
      const zone = zoneFromGpx(await file.text(), summit(ref));
      if (!zone.name) zone.name = file.name.replace(/\.gpx$/i, '').slice(0, 80);
      await saveZones({ [ref]: zone });
      setZone(ref, zone);
      zoneFailed = new Set([...zoneFailed].filter((r) => r !== ref));
      showFlash(`Saved your activation zone for ${ref}: it's shown instead of the surveyed or estimated one.`);
    } catch (e) {
      showFlash(`Couldn't use that GPX for ${ref}: ${e.message}`);
    } finally {
      zoneBusy = new Set([...zoneBusy].filter((r) => r !== ref));
    }
  }

  async function removeZone(ref) {
    if (!confirm(`Remove your uploaded activation zone for ${ref}? The surveyed or estimated one will show instead.`)) return;
    zoneBusy = new Set([...zoneBusy, ref]);
    try {
      await saveZones({ [ref]: null });
      setZone(ref, lidarZones[ref] ?? null);
      if (!lidarZones[ref]) {
        const z = await workOutZone(ref);
        if (z) await saveZones({ [ref]: z });
      }
      showFlash(`Removed your activation zone for ${ref}.`);
    } catch (e) {
      showFlash(`Couldn't remove it: ${e.message}`);
    } finally {
      zoneBusy = new Set([...zoneBusy].filter((r) => r !== ref));
    }
  }

  let pace = $state.raw({ walks: [] });
  const walkEstimate = (r) => {
    const p = paceFor(pace, r.terrain, r.company);
    const who = COMPANY[r.company] && r.company !== 'solo' ? `, w${COMPANY[r.company].slice(1)}` : ''; // ', with Fraser'
    const l = lines[r.id];
    if (l?.length && r.bikeDrops?.length) {
      const rp = ridePaceFor(pace, r.company);
      const t = routeTimes(l, r.bikeDrops, p.params, rp.params);
      return {
        minutes: round5(t.walk), cycleMinutes: round5(t.cycle), rideBasis: rp.basis,
        basis: p.basis + (oneWayKm(l) != null ? ', there and back' : ''), terrain: TERRAINS[r.terrain ?? 'moderate'] + who,
      };
    }
    const minutes = l?.length ? routeWalkMinutes(l, p.params) : statsMinutes(r.stats, p.params);
    return { minutes: round5(minutes), basis: p.basis + (l?.length && oneWayKm(l) != null ? ', there and back' : ''), terrain: TERRAINS[r.terrain ?? 'moderate'] + who };
  };

  onMount(() => {
    map = createMap(mapEl).map;
    sizeSummitsOnZoom(map);
    map.createPane('zones').style.zIndex = 350; // under tracks and markers
    zoneLayer = L.layerGroup().addTo(map);
    map.attributionControl.addAttribution('Activation zones from <a href="https://mapterhorn.com" target="_blank" rel="noopener">Mapterhorn</a> terrain');
    (async () => {
      try {
        [trip, summitsData, hillsData, pace] = await Promise.all([
          getTrip(id), getSummits(), getHills(), getPace().catch(() => ({ walks: [] })),
        ]);
        const loaded = {};
        await Promise.all(trip.routes.filter((r) => r.gpx).map(async (r) => {
          loaded[r.id] = parseGpx(await getGpxText(id, r.gpx));
        }));
        lines = loaded;
      } catch (e) {
        error = `Couldn't load this trip (${e.message}).`;
        return;
      }
      const bounds = L.latLngBounds([]);
      const routes = routeInfo(trip, summitsData.byRef);
      const zoneColors = new Map(); // summit ref -> its route's colour
      for (const r of trip.routes) {
        const ri = routes.get(r.id);
        if (lines[r.id]?.length) {
          const t = routeTrack(lines[r.id], r.bikeDrops, { color: ri.color, opacity: 0.9 })
            .bindTooltip(multi ? `${ri.number}. ${ri.label}` : ri.label, { sticky: true })
            .addTo(map);
          trackLayers.set(r.id, t);
          bounds.extend(t.getBounds());
        }
        if (r.parking) {
          parkingMarker(r.parking, { label: multi ? `P${ri.number}` : 'P', color: multi ? ri.color : null })
            .bindTooltip(`${multi ? `${ri.number}. ` : ''}${r.parking.label || 'Parking'}`)
            .addTo(map);
          bounds.extend([r.parking.lat, r.parking.lon]);
        }
        for (const w of r.waypoints ?? []) {
          L.marker([w.lat, w.lon], {
            icon: L.divIcon({ className: 'parking-wrap', html: `<div class="waypoint-icon" style="border-color:${ri.color}">📍</div>`, iconSize: [22, 22] }),
          }).bindTooltip(`${multi ? `${ri.number}: ` : ''}${esc(w.label || 'Waypoint')}${w.minutes ? ` (${w.minutes} min stop)` : ''}`).addTo(map);
        }
        (r.bikeDrops ?? []).forEach((d, k) => {
          L.marker([d.lat, d.lon], {
            icon: L.divIcon({ className: 'parking-wrap', html: `<div class="bike-icon" style="border-color:${ri.color}">🚲</div>`, iconSize: [24, 24] }),
          }).bindTooltip(`${multi ? `${ri.number}: ` : ''}Bike drop${r.bikeDrops.length > 1 ? ` ${k + 1}` : ''}`).addTo(map);
        });
        for (const ref of r.summits) {
          const s = summit(ref);
          if (s.lat == null) continue;
          summitMarker(s, { planned: true, ring: ri.color }).addTo(map)
            .bindTooltip(`${s.ref} ${s.name}`, { permanent: true, direction: 'right', offset: [8, 0] })
            .bindPopup(`<h4><span class="ref">${esc(s.ref)}</span> ${esc(s.name)}</h4>
              <div class="muted">${s.alt} m · ${s.points} pts</div>
              <div class="row small">
                <a href="${summitLinks(s.ref).sotlas}" target="_blank" rel="noopener">SOTLAS</a>
                ${whPopupLinks(summitLinks(s.ref, s.name))}
              </div>`);
          bounds.extend([s.lat, s.lon]);
          if (!zoneColors.has(ref)) zoneColors.set(ref, ri.color);
        }
        for (const hid of r.hills) {
          const h = hill(hid);
          if (!h) continue;
          hillMarker(h, { selected: true }).addTo(map).bindTooltip(`${h.name} (${h.type})`);
          bounds.extend([h.lat, h.lon]);
        }
      }
      if (bounds.isValid()) map.fitBounds(bounds, { padding: [40, 40], maxZoom: mapZoom(map, 14) });
      loadZones(zoneColors);
    })();
    return () => map.remove();
  });
</script>

<div class="page">
  {#if error}
    <p class="error">{error} <a href="#/">Back to the map</a></p>
  {:else if !trip}
    <p class="muted">Loading…</p>
  {/if}

  <div class="layout" class:hidden={!trip}>
    <div class="info">
      {#if trip && summitsData}
        <div class="title row">
          <h1>{trip.name}</h1>
          <span class="spacer"></span>
          {#if edit}<a class="button" href="#/trip/{encodeURIComponent(id)}/edit">Edit</a>{/if}
        </div>
        {#if trip.tags?.length}
          <div class="row">{#each trip.tags as t}<span class="chip">{t}</span>{/each}</div>
        {/if}
        {#if multi && totals}
          <p class="muted tabular">
            {trip.routes.length} routes · {totals.distanceKm} km · {totals.ascentM} m ascent in total
          </p>
        {/if}

        {#each trip.routes as r, i (r.id)}
          {@const ri = info.get(r.id)}
          <section class="route card" style="--route: {ri.color}" role="group"
                   onmouseenter={() => highlight(r.id)} onmouseleave={() => highlight(null)}>
            <div class="route-head row">
              {#if multi}<span class="route-badge" style="background:{ri.color}">{ri.number}</span>{/if}
              <h2>{multi ? ri.label : 'Route'}</h2>
              <span class="spacer"></span>
              <button class="small" onclick={() => focusRoute(r.id)}>Show on map</button>
            </div>

            <ul class="plain">
              {#each r.summits as ref}
                {@const s = summit(ref)}
                {@const wl = summitLinks(s.ref, s.name)}
                <li>
                  <span class="chip summit"><span class="ref">{s.ref}</span></span>
                  {s.name}
                  <span class="muted small">{s.alt ?? '?'} m · {s.points ?? '?'} pts</span>
                  {#if zones[ref]}
                    <span class="muted small" title="Activation zone: within {ZONE_DROP} m of the top ({s.alt} m) and joined to it. The outline on the map is {zoneSource(zones[ref])}.{zones[ref].truncated ? ' It reaches further than worked out.' : ''}">· AZ above {s.alt - ZONE_DROP} m{zones[ref].manual ? ' (your GPX)' : zones[ref].source ? ' (surveyed)' : ''}</span>
                  {:else if zoneWorking.has(ref)}
                    <span class="muted small">· working out AZ…</span>
                  {:else if zoneFailed.has(ref)}
                    <span class="muted small" title="Couldn't load terrain heights">· AZ unavailable</span>
                  {/if}
                  <a class="small" href={summitLinks(s.ref).sotlas} target="_blank" rel="noopener">SOTLAS</a>
                  <a class="small" href={wl.walkhighlands} target="_blank" rel="noopener" title={wl.whTitle}>{wl.whLabel}</a>
                  {#if edit && s.lat != null}
                    {#if zoneBusy.has(ref)}
                      <span class="muted small">saving…</span>
                    {:else}
                      <label class="file-link small" title="Upload a GPX outline of the activation zone (a track or route around it). It's shown instead of the surveyed or estimated zone.">
                        {zones[ref]?.manual ? 'Replace AZ GPX' : 'Upload AZ GPX'}
                        <input type="file" accept=".gpx,application/gpx+xml" onchange={(e) => uploadZone(ref, e.currentTarget)} />
                      </label>
                      {#if zones[ref]?.manual}
                        <button class="link small" onclick={() => removeZone(ref)}>Remove</button>
                      {/if}
                    {/if}
                  {/if}
                </li>
              {/each}
              {#each r.hills as hid}
                {@const h = hill(hid)}
                {#if h}
                  <li>
                    <span class="chip hill">{h.type}</span>
                    {h.name}
                    <span class="muted small">{Math.round(h.alt)} m{h.sota ? ` · SOTA ${h.sota}` : ''}</span>
                  </li>
                {/if}
              {/each}
            </ul>

            {#if r.stats}
              {@const est = walkEstimate(r)}
              <div class="stats">
                <div><span class="muted small">Distance</span><strong>{r.stats.distanceKm} km</strong></div>
                <div><span class="muted small">Ascent</span><strong>{r.stats.ascentM} m</strong></div>
                {#if r.stats.maxEleM != null}
                  <div><span class="muted small">High point</span><strong>{r.stats.maxEleM} m</strong></div>
                {/if}
                <div title="{est.terrain}. Based on {est.basis}."><span class="muted small">{est.basis.startsWith('Naismith') ? 'Naismith' : 'Walking'}</span><strong>{fmtDuration(est.minutes)}</strong></div>
                {#if est.cycleMinutes != null}
                  <div title="Based on {est.rideBasis}."><span class="muted small">Cycling</span><strong>{fmtDuration(est.cycleMinutes)}</strong></div>
                {/if}
              </div>
              {#if lines[r.id]}<ElevationProfile lines={lines[r.id]} color={ri.color} />{/if}
              <a class="small" href={gpxUrl(id, r.gpx)} download="{id}-{i + 1}.gpx" onclick={(e) => downloadGpx(e, r, i)}>Download GPX</a>
            {/if}

            {#if r.parking}
              {@const from = previousParking(i)}
              <div class="parking">
                <h3>{multi ? `Parking P${ri.number}` : 'Parking'}</h3>
                {#if r.parking.label}<p class="park-label">{r.parking.label}</p>{/if}
                <div class="row">
                  <code class="tabular">{r.parking.lat}, {r.parking.lon}</code>
                  <button class="small" onclick={() => copyParking(r)}>{copied === r.id ? 'Copied ✓' : 'Copy'}</button>
                  <a class="button small" href={googleMapsUrl(r.parking)} target="_blank" rel="noopener">Directions</a>
                  {#if from}
                    <a class="button small" href={googleMapsUrl(r.parking, from)} target="_blank" rel="noopener">
                      Drive from P{info.get(trip.routes.find((x) => x.parking === from).id).number}
                    </a>
                  {/if}
                </div>
              </div>
            {/if}
          </section>
        {/each}

        <section>
          <h3>Timetable</h3>
          <Timetable timetable={trip.timetable} summitsByRef={summitsData.byRef} {trip} routes={info} />
        </section>

        {#if trip.notes}
          <section>
            <h3>Notes</h3>
            <p class="notes">{trip.notes}</p>
          </section>
        {/if}

        {#if trip.links?.length}
          <section>
            <h3>Links</h3>
            <ul class="plain">
              {#each trip.links as l}
                <li><a href={l.url} target="_blank" rel="noopener">{l.label || l.url}</a></li>
              {/each}
            </ul>
          </section>
        {/if}
      {/if}
    </div>

    <div class="side">
      <div class="map" bind:this={mapEl}></div>
      {#if photos.length}
        <section>
          <h3>Photos</h3>
          <Photos {photos} />
        </section>
      {/if}
    </div>
  </div>
</div>

<style>
  .page { padding: 1rem; max-width: 1500px; margin: 0 auto; }
  .layout { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1.3fr); gap: 1.2rem; align-items: start; }
  .layout.hidden { visibility: hidden; }
  .info { display: flex; flex-direction: column; gap: 1rem; }
  .side { display: flex; flex-direction: column; gap: 1rem; position: sticky; top: 0; }
  .map { height: 60vh; min-height: 340px; border-radius: var(--radius); border: 1px solid var(--line); }
  .title h1 { margin: 0; }
  .route { border-left: 5px solid var(--route); display: flex; flex-direction: column; gap: 0.6rem; }
  .route-head h2 { margin: 0; }
  section h3 { margin-bottom: 0.4rem; }
  .plain { list-style: none; padding: 0; margin: 0; display: flex; flex-direction: column; gap: 0.35rem; }
  .plain a { white-space: nowrap; }
  .stats { display: flex; gap: 1.5rem; flex-wrap: wrap; }
  .stats div { display: flex; flex-direction: column; }
  .stats strong { font-size: 1.15rem; }
  .park-label { margin: 0 0 0.3rem; }
  .notes { white-space: pre-wrap; margin: 0; }
  .file-link { color: var(--accent); cursor: pointer; text-decoration: underline; white-space: nowrap; }
  .file-link input { display: none; }
  button.link { background: none; border: 0; padding: 0; color: var(--accent); text-decoration: underline; cursor: pointer; }
  .spacer { flex: 1; }
  @media (max-width: 900px) {
    .layout { grid-template-columns: 1fr; }
    .side { position: static; order: -1; }
  }
</style>
