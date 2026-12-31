<script lang="ts">
  // The Explore step's centre. Trade-offs: the kept designs plotted (a scatter matrix of the
  // five scores, or parallel lines across every measure, brushable), beside the plan of the
  // design selected; pointing at a design anywhere shows it on the plan. Compare: two plans on
  // one camera, and their scores against the run's range. Every kind: MAP-Elites' archive.
  // The selected design can also be seen in 3D, every typed lot built as its precedent with its
  // ponds and trees (ui/scene/design3d.ts, as on the classic page).
  import { onDestroy } from "svelte";
  import * as E from "../../engine";
  import type { DesignView } from "../scene/design3d";
  import type { Kept } from "../../engine/worker";
  import * as Draw from "../draw";
  import * as X from "../explore";
  import * as Tree from "../tree";
  import { tokens as T } from "../tokens";
  import { bench } from "./bench.svelte";
  import MapCanvas from "./MapCanvas.svelte";
  import * as Paint from "./paint";

  const P = Draw.palette();
  const r = $derived(bench.result!);
  const site = $derived(bench.runSite!);
  const kept = $derived(r.kept);
  const indexOf = (name: string | null) => (name ? kept.findIndex((k) => k.name === name) : -1);

  // what colours the points: front membership, or one measure (better is deeper)
  // COPY: colour-by names
  const COLOURS = [["front", "on the front"], ...X.AXES.map((a) => [a.key, a.label])];
  const colour = $derived.by(() => {
    const a = X.AXES.find((x) => x.key === bench.exColour);
    if (!a) return undefined;
    const vs = kept.map(a.get), lo = Math.min(...vs), hi = Math.max(...vs);
    return (k: number) => { const t = hi > lo ? (vs[k] - lo) / (hi - lo) : 0.5; return Draw.ramp(T.measure, 0.2 + 0.8 * (a.up === false ? 1 - t : t)); };
  });
  const passes = $derived(X.brushed(kept, X.AXES, bench.brush));

  // the plot
  let plotBox = $state<HTMLDivElement>();
  let plot = $state<HTMLCanvasElement>();
  let width = $state(0);
  let hit: ((x: number, y: number) => number) | X.ParallelHit | null = null;
  $effect(() => {
    if (!plot || !width) return;
    const marks = { selected: indexOf(bench.exSel), hover: indexOf(bench.exHover), colour, out: (k: number) => !passes[k] };
    hit = bench.exPlot === "matrix"
      ? X.scatterMatrix(plot, kept, P, marks)
      : X.parallel(plot, kept, P, marks, X.AXES, bench.brush, 0.75);
  });
  $effect(() => {
    if (!plotBox) return;
    const ro = new ResizeObserver(() => (width = plotBox!.clientWidth));
    ro.observe(plotBox);
    return () => ro.disconnect();
  });

  let brushing: { a: number; from: number } | null = null;
  const at = (e: PointerEvent) => { const b = plot!.getBoundingClientRect(); return [e.clientX - b.left, e.clientY - b.top]; };
  function down(e: PointerEvent) {
    if (!hit) return;
    const [x, y] = at(e);
    if (bench.exPlot === "parallel") {
      const h = hit as X.ParallelHit, a = h.axisAt(x);
      if (a >= 0) { brushing = { a, from: h.valueAt(a, y) }; plot!.setPointerCapture(e.pointerId); return; }
    }
    const k = hit(x, y);
    if (k >= 0) choose(kept[k].name);
  }
  function move(e: PointerEvent) {
    if (!hit) return;
    const [x, y] = at(e);
    if (brushing) {
      const v = (hit as X.ParallelHit).valueAt(brushing.a, y);
      bench.brush = { ...bench.brush, [X.AXES[brushing.a].key]: [brushing.from, v] };
      return;
    }
    const k = hit(x, y);
    bench.exHover = k >= 0 ? kept[k].name : null;
  }
  function up() {
    if (!brushing) return;
    // a click on an axis without a drag clears its brush
    const key = X.AXES[brushing.a].key, b = bench.brush[key];
    if (!b || Math.abs(b[1] - b[0]) < 1e-9) { const { [key]: _, ...rest } = bench.brush; bench.brush = rest; }
    brushing = null;
  }
  function choose(name: string) {
    if (bench.exView === "compare") bench.pair = [bench.pair[0] ?? bench.exSel, name];
    bench.exSel = name;
  }

  // the plan: the design pointed at if it has grown, else the selected one
  const hovered = $derived(bench.exHover ? bench.grown.get(bench.exHover) ?? null : null);
  const selected = $derived(bench.designOf(bench.exSel));
  const shown = $derived(hovered ? { name: bench.exHover!, d: hovered } : selected ? { name: bench.exSel!, d: selected } : null);
  // a day's rain on the public ground's storm chain (plan/storm.ts), from dry to past the site's design storm
  const bigMm = $derived(E.bigStorm(site));
  const storm = $derived(shown?.d.plan && bench.exStorm > 0 ? E.stormOn(shown.d.plan, bench.exStorm, bigMm) : null);
  const paintOf = (d: E.Design | null, layer: Draw.PlanLayer = "plan") => (ctx: CanvasRenderingContext2D, v: Draw.View) => { if (d) Paint.design(ctx, v, site, d, P, layer, layer === "public" ? storm : null); };
  // the public ground's scores (metrics/publicground.ts) for the design shown
  const PUBLIC_KEYS = ["storm_held", "storm_usable", "places_to_sit", "street_shade", "doors_on_spaces", "canopy_cover", "safe_to_walk"] as const;
  const pubScores = $derived.by(() => {
    const G = bench.runGround(), d = shown?.d;
    if (bench.exLayer !== "public" || !G || !d?.plan?.shared?.spaces) return null;
    const net = E.network(d, G);
    return PUBLIC_KEYS.map((k) => { const m = E.METRICS[k] as E.Metric; return { k, label: m.label, note: m.note, v: m.fmt(m.value(net)) }; });
  });
  const famArea = $derived.by(() => {
    const out = new Map<string, { n: number; a: number }>();
    for (const s of sh?.spaces ?? []) { const o = out.get(s.family) ?? { n: 0, a: 0 }; o.n++; o.a += s.area; out.set(s.family, o); }
    return out;
  });
  const sh = $derived(shown?.d.plan?.shared ?? null);
  const ty = $derived(shown?.d.plan?.types ? E.typeSummary(shown.d.plan.types) : null);
  const pg = $derived(shown?.d.plan?.programme ?? null);
  const nat = $derived(shown?.d.plan?.types ? E.natureSummary(shown.d.plan.types) : null);

  // the selected design in 3D (three.js, loaded the first time it's asked for)
  let solid = $state<HTMLCanvasElement | null>(null);
  let view: DesignView | null = null, viewOf: E.Design | null = null;
  $effect(() => {
    const c = solid, d = selected, G = bench.runGround();
    if (!bench.exSolid || !c || !d || !G) return;
    void (async () => {
      const { DesignView: View } = await import("../scene/design3d");
      if (!view || view.canvas !== c) { view?.dispose(); view = new View(c); viewOf = null; }
      if (viewOf === d) return;
      viewOf = d;
      view.show({ site, G, d, roads: null });
      view.setSun({ month: 3, day: 15, clock: 16 }, site);
      view.frameSite();
    })();
  });
  // the storm's water in 3D, without rebuilding the scene
  $effect(() => {
    const st = selected?.plan && bench.exStorm > 0 ? E.stormOn(selected.plan, bench.exStorm, bigMm) : null;
    if (!bench.exSolid) return;
    void (async () => { for (let k = 0; k < 40 && (!view || viewOf !== selected); k++) await new Promise((r) => setTimeout(r, 100)); view?.setStorm(st); })();
  });
  onDestroy(() => { view?.dispose(); view = null; });
  /** Facilities by programme: how many the homes' people need, and how many the plan placed. */
  const pgCount = (prog: string, of: "needed" | "got") =>
    E.FACILITIES.reduce((a, f, i) => a + (f.programme === prog ? pg![of][i] : 0), 0);
  const pgLand = $derived(pg ? pg.land.reduce((a, v) => a + v, 0) : 0);

  // compare: one camera for both plans
  let cam = $state({ k: 1, tx: 0, ty: 0 });
  const A = $derived(bench.designOf(bench.pair[0])), B = $derived(bench.designOf(bench.pair[1]));
  const span = $derived(Object.fromEntries(E.SCORE_KEYS.map((k) => { const v = kept.map((d) => d.scores[k]); return [k, [Math.min(...v), Math.max(...v)]]; })));
  const place = (k: E.ScoreKey, v: number) => {
    const [lo, hi] = span[k], t = hi > lo ? (v - lo) / (hi - lo) : 1;
    return Math.round((E.SCORES[k][2] ? t : 1 - t) * 100);
  };
  const keptOf = (name: string | null): Kept | undefined => kept.find((k) => k.name === name);

  // the archive
  const rows = $derived(r.archive ? X.archiveRows(kept, r.archive.bins) : []);
  const axes = $derived(r.archive ? r.archive.axes.map((k) => E.DESCRIPTORS[k]) : []);
  const aspect = $derived(Math.min(1.25, Draw.aspectOf(site.design.x, site.design.y)));
  $effect(() => { if (bench.exView === "archive") bench.growMany(kept.map((k) => k.name)); });
  const fmt = (v: number) => String(+v.toFixed(2));
  const pctOf = (v: number) => `${Math.round(v * 100)}%`;

  // the family tree: the kept designs and their ancestors (or every design), by generation
  let treeAll = $state(false);
  let treeCanvas = $state<HTMLCanvasElement>();
  let treeHover = $state(-1);
  let treeHit: ((x: number, y: number) => number) | null = null;
  const layout = $derived.by(() => {
    if (bench.exView !== "tree") return null;
    const front = new Set(kept.filter((k) => r.archive || k.rank === 1).map((k) => k.name));
    return Tree.layoutTree(r.lineage, new Set(kept.map((k) => k.name)), front, treeAll);
  });
  const placedOf = (name: string | null) => (layout && name ? layout.placed.findIndex((p) => r.lineage[p.k].name === name) : -1);
  $effect(() => {
    if (!layout || !treeCanvas || !width) return;
    treeHit = Tree.drawTree(treeCanvas, layout, r.lineage, P, { selected: placedOf(bench.exSel), hover: treeHover, shock: null });
  });
  const nameAt = (e: PointerEvent) => {
    const i = treeHit?.(e.offsetX, e.offsetY) ?? -1;
    return i >= 0 && layout ? r.lineage[layout.placed[i].k].name : null;
  };
</script>

{#if bench.exView === "compare"}
  <div class="wb-ex-compare">
    <div class="wb-ex-pair">
      {#each [[bench.pair[0], A], [bench.pair[1], B]] as [name, d], s}
        <div class="wb-ex-map">
          {#if d}
            <MapCanvas {site} paint={paintOf(d)} version={name} label="Plan of {bench.titleOf(name)}" bind:k={cam.k} bind:tx={cam.tx} bind:ty={cam.ty} />
          {/if}
          <div class="wb-over tr"><span class="wb-pill" class:is-b={s === 1}>{name ? bench.titleOf(name) : "Pick a design on the left"}{name && !d ? " · growing" : ""}</span></div>
        </div>
      {/each}
    </div>
    {#if keptOf(bench.pair[0]) && keptOf(bench.pair[1])}
      {@const a = keptOf(bench.pair[0])!}
      {@const b = keptOf(bench.pair[1])!}
      <div class="wb-ex-diff">
        <div class="wb-scores">
          {#each E.SCORE_KEYS as k}
            <div class="wb-score is-compare"><span>{E.SCORES[k][0]}</span>
              <span class="wb-track"><i style="left: {place(k, a.scores[k])}%"></i><i style="left: {place(k, b.scores[k])}%"></i></span>
              <span class="wb-v">{E.SCORES[k][1](b.scores[k])}</span></div>
          {/each}
          <!-- COPY: compare axis -->
          <div class="wb-axis"><span>run's worst</span><span>best</span></div>
        </div>
        <p class="wb-hint">Black marks the left design, colour the right; figures are the right design's. Zoom or pan either plan and the other follows.</p>
      </div>
    {/if}
  </div>
{:else}
  <div class="wb-ex">
    <div class="wb-ex-side">
      {#if bench.exView === "tree"}
        <div class="wb-row wb-between">
          <!-- COPY: tree summary -->
          <span class="wb-quiet wb-num">{r.lineage.length.toLocaleString("en-IN")} designs; {layout?.placed.length.toLocaleString("en-IN")} shown</span>
          <label class="wb-row wb-colour-by"><input type="checkbox" bind:checked={treeAll} /> every design</label>
        </div>
        <div class="wb-plot wb-tree" bind:this={plotBox}>
          <canvas bind:this={treeCanvas} aria-label="The family tree of the run, Generation 0 at the top"
            onpointermove={(e) => { const n = nameAt(e); treeHover = n ? placedOf(n) : -1; bench.exHover = n; }}
            onpointerleave={() => { treeHover = -1; bench.exHover = null; }}
            onclick={(e) => { const n = nameAt(e); if (n) choose(n); }}></canvas>
        </div>
        <!-- COPY: tree legend -->
        <p class="wb-hint">Each row is a generation. Lines run from parents to children, heavier from the parent that gave more. Orange: on the front; dark: kept. A ring: changed by mutation; a square: a newcomer. Click any design to open it.</p>
      {:else if bench.exView === "archive" && r.archive}
        <!-- COPY: archive note -->
        <p class="wb-hint">Each square holds the best design of its kind. An empty one is a kind the run never found.</p>
        <div class="wb-archive" style="grid-template-columns: 1.4em repeat({r.archive.bins}, 1fr)">
          <span class="wb-ylab" style="grid-row: span {r.archive.bins}">{axes[1].label}: {fmt(axes[1].range[0])} to {fmt(axes[1].range[1])} →</span>
          {#each rows.flat() as k, i (i)}
            {#if k < 0}<span class="wb-cell is-empty" style="aspect-ratio: {1 / aspect}"></span>
            {:else}
              {@const name = kept[k].name}
              {@const d = bench.grown.get(name)}
              <button class="wb-cell" type="button" aria-pressed={name === bench.exSel} title="{name}: quality {kept[k].quality?.toFixed(2)}"
                onclick={() => (bench.exSel = name)} onpointerenter={() => (bench.exHover = name)} onpointerleave={() => (bench.exHover = null)}>
                {#if d}<canvas {@attach (c: HTMLCanvasElement) => { Draw.plan(c, site, d, P, { aspect }); }}></canvas>{:else}<span class="wb-cell-wait" style="aspect-ratio: {1 / aspect}"></span>{/if}
              </button>
            {/if}
          {/each}
          <span></span><span class="wb-xlab" style="grid-column: span {r.archive.bins}">{axes[0].label}: {fmt(axes[0].range[0])} to {fmt(axes[0].range[1])} →</span>
        </div>
      {:else}
        <div class="wb-row wb-between">
          <div class="wb-seg" role="group" aria-label="Plot">
            <button type="button" aria-pressed={bench.exPlot === "matrix"} onclick={() => (bench.exPlot = "matrix")}>Every pair</button>
            <button type="button" aria-pressed={bench.exPlot === "parallel"} onclick={() => (bench.exPlot = "parallel")}>Every measure</button>
          </div>
          <label class="wb-row wb-colour-by"><span class="wb-quiet">Colour by</span>
            <select class="wb-input" bind:value={bench.exColour}>{#each COLOURS as [k, label]}<option value={k}>{label}</option>{/each}</select></label>
        </div>
        <div class="wb-plot" bind:this={plotBox}>
          <canvas bind:this={plot} aria-label="The designs the run kept, plotted by their scores"
            onpointerdown={down} onpointermove={move} onpointerup={up} onpointerleave={() => { if (!brushing) bench.exHover = null; }}></canvas>
        </div>
        <div class="wb-ex-key wb-row">
          {#if colour}<span class="wb-ex-ramp"></span><span class="wb-quiet">worse to better {X.AXES.find((a) => a.key === bench.exColour)?.label}</span>
          {:else}<span class="wb-dot-key"></span><span class="wb-quiet">on the front</span><span class="wb-dot-key is-off"></span><span class="wb-quiet">beaten</span><span class="wb-dot-key is-ring"></span><span class="wb-quiet">off the brief</span>{/if}
        </div>
        <!-- COPY: plot hints -->
        <p class="wb-hint">{bench.exPlot === "matrix"
          ? "Each square plots one score against another, better towards the top and right. Point at a design to see it; click to open it."
          : "Each line is a design, better towards the top. Drag along an axis to keep only the designs in that band; click the axis to clear it."}</p>
      {/if}
    </div>
    <div class="wb-ex-map">
      {#if bench.exSolid}
        <div class="wb-mass-3d"><canvas bind:this={solid} aria-label="The selected design in 3D: drag to turn, scroll to zoom"></canvas></div>
      {:else if shown}
        <MapCanvas {site} paint={paintOf(shown.d, bench.exLayer)} version={`${shown.name}|${bench.exLayer}|${bench.exLayer === "public" ? bench.exStorm : 0}`} label="Plan of {bench.titleOf(shown.name)}" />
      {/if}
      {#if bench.exSolid}
        <!-- COPY: what the 3D view shows -->
        <div class="wb-over bl"><p class="wb-legend wb-hint" style="margin: 0; max-width: 420px">{selected?.plan?.types ? "Every lot built as its precedent, with its ponds and trees, and the public spaces in their shapes. Drag to turn, scroll to zoom; heights ×1.5. Sun: 15 March, 16:00." : selected ? "This design was bred before building types (genome version 3): its plots are drawn as boxes." : ""}</p>{#if selected?.plan?.shared?.spaces}{@render stormCtl()}{/if}</div>
      {:else}
      <!-- COPY: what the plan shows -->
      <div class="wb-over bl wb-ex-layer">
        <div class="wb-seg" role="group" aria-label="The plan shows">
          {#each [["plan", "Plan"], ["shared", "Shared ground"], ["public", "Public ground"], ["streets", "Streets"], ["frontage", "Frontage"], ["types", "Building types"], ["programme", "Programme"], ["nature", "Nature"]] as [k, label]}
            <button type="button" aria-pressed={bench.exLayer === k} onclick={() => (bench.exLayer = k as typeof bench.exLayer)}>{label}</button>
          {/each}
        </div>
        {#if bench.exLayer === "shared" && sh}
          <div class="wb-legend">
            <div><i style="--c: {P.t.green.proposed}"></i><span>shared ground, {Math.round(sh.share * 100)}% of the land</span></div>
            <div><i style="--c: transparent; box-shadow: inset 0 0 0 2px {P.t.green.existing}"></i><span>{sh.parks.length} parks reserved</span></div>
            <div><i style="--c: transparent; border: 1px dashed {P.t.green.existing}"></i><span>{sh.squares.length} squares at junctions</span></div>
            <span class="wb-quiet" title="Share of the design's floor area within a walk of each size of open space (sizes from URDPFI 2015 as NIUA gives them; walks assumed)">within a walk: doorstep green {Math.round(sh.access.doorstep * 100)}%, park {Math.round(sh.access.housing * 100)}%, neighbourhood park {Math.round(sh.access.neighbourhood * 100)}%</span>
          </div>
        {:else if bench.exLayer === "public" && sh?.spaces}
          <!-- COPY: public ground legend -->
          <div class="wb-legend">
            {#each Object.entries(E.OPEN_FAMILIES) as [f, label]}
              {@const fa = famArea.get(f)}
              {#if fa}<div><i style="--c: {P.t.publicFamily[f as keyof typeof P.t.publicFamily]}"></i><span>{label}: {fa.n}, {(fa.a / 1e4).toFixed(1)} ha</span></div>{/if}
            {/each}
            <div><i class="is-line" style="--c: {P.t.water.storage}; border-top-style: dashed"></i><span>streets that carry the big storm</span></div>
            {#if pubScores}<span class="wb-quiet">{#each pubScores as sc, i}{#if i} · {/if}<span title={sc.note}>{sc.label} {sc.v}</span>{/each}</span>{/if}
          </div>
          {@render stormCtl()}
        {:else if bench.exLayer === "streets" && selected?.plan?.streets?.[0]?.role}
          {@const st = selected.plan.streets}
          {@const len = (l: [number, number][]) => l.slice(1).reduce((a, q, i) => a + Math.hypot(q[0] - l[i][0], q[1] - l[i][1]), 0)}
          {@const total = st.reduce((a, s) => a + len(s.pts), 0)}
          <div class="wb-legend">
            {#each E.STREET_ROLES as r}
              {@const L = st.filter((s) => s.role === r).reduce((a, s) => a + len(s.pts), 0)}
              {#if L > 0}<div><i class="is-line" style="--c: {P.t.streetRole[r]}"></i><span title={E.ROLES[r].gsdg}>{E.ROLES[r].label}: {Math.round((L / total) * 100)}%, {E.ROLES[r].speed} km/h</span></div>{/if}
            {/each}
            <div><i class="is-line" style="--c: {P.t.water.storage}; border-top-style: dashed"></i><span>carries the big storm: {st.filter((s) => s.overflow).length} streets</span></div>
            <span class="wb-quiet" title="Street types and speeds after the Global Street Design Guide (GDCI and NACTO, 2016); a street's role from its class and how much of a place it is">A street's role: how much it carries and how much of a place it is</span>
          </div>
        {:else if bench.exLayer === "frontage"}
          <div class="wb-legend">
            <div><i class="is-line" style="--c: {P.t.frontage.active}"></i><span>active: shops at ground</span></div>
            <div><i class="is-line" style="--c: {P.t.frontage.residential}"></i><span>residential</span></div>
            <div><i class="is-line" style="--c: {P.t.frontage.green}"></i><span>green edge</span></div>
            <div><i class="is-line" style="--c: {P.t.frontage.lake}"></i><span>lake edge</span></div>
          </div>
        {:else if bench.exLayer === "programme"}
          <div class="wb-legend">
            {#if pg}
              {#each E.PLOT_PROGRAMMES as k, i}
                {#if pg.land[i] > 0}
                  {@const n = pgCount(k, "got")}
                  {@const need = pgCount(k, "needed")}
                  <div><i style="--c: {P.t.programme[k]}"></i><span>{E.PROGRAMME_LABELS[k]}: {pg.land[i] / pgLand < 0.01 ? "under 1" : Math.round((pg.land[i] / pgLand) * 100)}% of building land{need || n ? `, ${n} of ${need} needed` : ""}</span></div>
                {/if}
              {/each}
              <div><i style="--c: {P.t.paper}; border-radius: 50%; box-shadow: inset 0 0 0 2px {P.t.ink}"></i><span>{pg.stops.length} bus stops: {Math.round(pg.stopAccess * 100)}% of homes within 400 m</span></div>
              <span class="wb-quiet" title="People: the homes' floor area at 20 m² a person (assumed). Facilities and their land from the URDPFI Guidelines 2014, Vol I, Tables 8.48-8.61; water at 150 litres a person a day (Table 8.26); waste at 0.45 kg (Table 8.44); industry 7% of the land (Table 5.2)">{Math.round(pg.people).toLocaleString()} people; water {pg.water.mld.toFixed(1)} million litres a day, waste {pg.waste_tpd.toFixed(0)} tonnes a day</span>
            {:else}
              <span class="wb-quiet">This design was grown before programmes were placed.</span>
            {/if}
          </div>
        {:else if bench.exLayer === "types"}
          <div class="wb-legend">
            {#if ty}
              {#each E.FAMILIES as t, k}
                <div><i style="--c: {P.t.blockType[t.key]}"></i><span>{t.name}: {ty.blocks[k]} lot{ty.blocks[k] === 1 ? "" : "s"}{t.key === "tall" && ty.towers ? `, ${ty.towers} tower${ty.towers === 1 ? "" : "s"}` : ""}</span></div>
              {/each}
              {#if ty.none}<div><i style="--c: {P.t.blockType.none}"></i><span>no precedent fits: {ty.none}</span></div>{/if}
              <span class="wb-quiet" title="Floor area over building land (FSI): what the genes asked of the typed lots, and what their precedents give within the plot rules (Spacematrix)">density asked {ty.asked.toFixed(2)}, given {ty.given.toFixed(2)}</span>
              {#each ty.precedents.slice(0, 5) as u}
                {@const p = E.PRECEDENT.get(u.id)}
                <span class="wb-quiet" title="{p?.place ?? ''}: {p?.lesson ?? ''}">{p?.name ?? u.id}: {u.lots} lot{u.lots === 1 ? "" : "s"}, {Math.round(u.storeys) === u.own ? `${u.own} storey${u.own === 1 ? "" : "s"} as built` : `${u.storeys.toFixed(1)} storeys (built ${u.own})`}</span>
              {/each}
            {:else}
              <span class="wb-quiet">This design was bred before building types (genome version 3).</span>
            {/if}
          </div>
        {:else if bench.exLayer === "nature"}
          <div class="wb-legend">
            {#if nat}
              <div><i style="--c: {P.t.existingRamp[3]}"></i><span>buildings, as their precedents</span></div>
              <div><i style="--c: {P.t.green.light}"></i><span>open ground the programme needs</span></div>
              <div><i style="--c: {P.t.water.storage}"></i><span>ponds, {pctOf(nat.pond)} of the lots' land</span></div>
              <div><i style="--c: {P.t.green.proposed}"></i><span>under trees, {pctOf(nat.trees)}</span></div>
              <span class="wb-quiet">Pond sizes start from an assumption: 5 to 10% of the ground whose rain reaches the lot, or of the lot if that is larger. Not checked against local runoff or storage needs.</span>
              <span class="wb-quiet" title="The share of the open ground each programme needs that it has. Gardens and playgrounds: Mumbai DCPR 2034 Reg. 27, in pieces at least 7.5 m across and 125 m². Playfields: URDPFI Table 8.48, at least 18 x 36 m. Smaller pieces don't count.">open ground needed, share had: {nat.programmes.filter((p) => p.need > 0).map((p) => `${E.PROGRAMME_LABELS[p.programme].toLowerCase()} ${pctOf(p.met)}`).join(", ")}</span>
              <span class="wb-quiet" title="Rain a 75 mm storm leaves on the lots (ponds, planted roofs, ground under trees) and the share of their open ground under trees or water, averaged">roofs planted {pctOf(nat.green)}; climate work {pctOf(nat.climate)}</span>
            {:else}
              <span class="wb-quiet">This design was bred before building types (genome version 3).</span>
            {/if}
          </div>
        {/if}
      </div>
      {/if}
      <div class="wb-over tr wb-mass-tools">
        <div class="wb-seg" role="group" aria-label="View">
          <button type="button" aria-pressed={!bench.exSolid} onclick={() => (bench.exSolid = false)}>Plan</button>
          <button type="button" aria-pressed={bench.exSolid} onclick={() => (bench.exSolid = true)}>3D</button>
        </div>
        <span class="wb-pill">{bench.exSel ? bench.titleOf(bench.exSolid ? bench.exSel : shown?.name ?? bench.exSel) : "Click a design"}{bench.exSel && !shown ? " · growing" : ""}</span>
      </div>
    </div>
  </div>
{/if}

{#snippet stormCtl()}
  <!-- COPY: the storm slider -->
  <label class="wb-storm">
    <span class="wb-label">A day's rain: <b class="wb-num">{bench.exStorm} mm</b></span>
    <input type="range" min="0" max={Math.round((bigMm * 1.25) / 5) * 5} step="5" bind:value={bench.exStorm} aria-label="A day's rain, in millimetres" />
    <span class="wb-hint">{bench.exStorm === 0 ? "A dry day: every public space is in use."
      : bench.exStorm <= E.STORM_MM.lots ? `The lots' ponds are filling (${Math.round((bench.exStorm / E.STORM_MM.lots) * 100)}%); the public ground is dry.`
      : bench.exStorm <= bigMm ? `The lots are full at ${E.STORM_MM.lots} mm; streets carry the rest to the water spaces, which fill toward the site's design storm of ${bigMm} mm.`
      : `Past the design storm of ${bigMm} mm: what the public ground can't hold runs on unheld.`}{storm?.spill && bench.exStorm <= bigMm ? " Some spaces are already full and spill on." : ""}</span>
  </label>
{/snippet}
