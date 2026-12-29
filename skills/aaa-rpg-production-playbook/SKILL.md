---
name: aaa-rpg-production-playbook
description: >-
  Living, field-proven stage-by-stage playbook for directing AI specialist
  teams (Neon + Astra / multi-subagent pipelines) to plan and build AAA-quality
  open-world RPG zones in Unreal Engine 5.x. Covers regional world design,
  quest and travel pacing, production benchmarks and zone-expansion reviews.
---

# AAA RPG Production Playbook (Living Field Guide)

A cumulative record of **what actually worked** to hit unmistakable AAA quality
in Unreal Engine 5.x (validated on RTX 4090 + Ryzen 7 7800X3D in *Ascendant —
First Snow*), how long each stage took, and how to expand from a flagship
opening scene to a full starting zone without a quality drop-off.

Update this skill incrementally as each new stage is proven in live engine runs.

> **Model testing, portability & example-filenames note:**
> - **Models:** Testing so far has only been done with **Astra 6.3** (builder) and **Neon** (creative director). Expectation is that output would likely be worse without using Astra as the builder, though other combinations have not been tested yet. The playbook is portable enough to test with any combination of models (map Neon to your reviewer/orchestrator agent and Astra to your coding/builder agent, or run a single builder agent with a human acting as Creative Director).
> - **Scripts & modules:** Named project scripts/modules referenced below (`bake.py`, `user_edits.py`, `surface_library.py`, `playtest.py`, `atlas.py`, `local_ssd.py`, `HarbourProbe`, `HarbourReel`, `Specs/FirstSnow.json`, etc.) are architectural patterns and example filenames generated inside the reference build—they are not pre-bundled in this repository. Build equivalent scripts for your own project.

---

## Regional World Design

Use this phase before Stage 1 for new regions and expansions within an existing
biome. For planning-only requests, present the brief in chat and stop. Keep design
targets distinct from measurements collected during production.

**Start at the player's arrival.** Use the current world map, lore and art
direction to place the approach, the first reveal and the onward route.
Describe what the player hears before the view opens, which landmark draws
them forward and what catches their eye off the main path. Choose a hero
reference for that view and plan the reverse view from the destination.

**Sketch a playable regional map.** Mark a scale, elevation changes, waterways,
shelter, biome transitions, sightlines, entrances and exits. Show how
weather, vegetation, traffic and sound change along the route. Give each
settlement a livelihood, a reason for its location and a need that connects it
to another place. Trace a direct route, an optional loop and a way home.

**Place quests and encounters on those routes.** Show where the player learns
about each problem, makes a choice, acts and sees the consequence. Map enemy
territories, warning signs, patrols and ways around danger. Give detours a
discoverable clue and a payoff the player can use. Preserve stretches of quiet
where the landscape, sound or anticipation carries the journey.

**Budget the player's time.** Compare walkable area, route length and crossing
time separately. Estimate travel from route distance and the project's measured
movement speeds. Budget exploration, dialogue, combat and hands-on activities
separately. Estimate a main quest route and a longer visit with optional content.
Count shared travel once when several quests use the same trip. Flag repeated
errands and empty distance used to inflate playtime.

**Hand off one map and a short route table.** Use one row per leg. The mill
below illustrates the format. Replace it with the region's own routes.

| From → to | Landmark or cue | Distance and travel time | Quest, threat or discovery | Reward or lasting change |
| --- | --- | --- | --- | --- |
| Pass → mill | A stopped wheel above the river | 240 m at 3 m/s ≈ 80 s | Follow the dry channel upstream and free the sluice | The wheel turns again, visible from the pass |

**Check the route.** Trace the main route and a detour in both
directions. Can a player choose a destination from the reveal, reach it,
recognize the way home and see what changed? During production, walk those
routes in Unreal with markers hidden, time a first visit, check the return
after reloading and revise the map and pacing against the results.

### Reference Concept Art & Illustrated Map Workflow (Zero Style Drift)

When generating concept paintings or regional maps during pre-production (kept
strictly outside the shipping game), use the exact workflow and terminology
that prevented style drift and first-pass softness on *Ascendant*:

1. **Single-Anchor Independent Generation (Concept Views):**
   - Attach the project's **one canonical style anchor painting** directly as
     the sole visual input on every generation (e.g., `00-Rainforest-Quay.png`
     + the project's master style prompt if one exists) — never chain-generate
     new views from earlier drafts, which causes cumulative style drift.
   - Explicitly exclude the anchor's literal subjects and framing (*"REDESIGN
     the composition and subjects entirely; NO trace of the original dock,
     characters, or framing"*) so only rendering, lighting, and material
     maturity carry over.
   - Use concrete art-direction craft terms: **grounded painterly realism**,
     **physically plausible global illumination**, **readable shadow detail**
     (no crushed blacks), **restrained highlights**, **cool dark values beside
     purposeful warm practical light**, **clear foreground / midground /
     background separation**, **human-height 28–40mm cinematic lens**,
     **implied history/patina/wear**, and hard exclusions (**no cartoon/anime,
     no plastic surfaces, no bloom blowout, no AI ornamental noise, no text,
     HUD, borders, or collage**).
   - Compare every generated view visually against the canonical anchor and fix
     landmark continuity mismatches (e.g., bridge arch count) before locking.
2. **Two-Layer Illustrated Regional Atlas (Unlettered Plate + Vector Overlay):**
   - Generate the base terrain as a **strictly unlettered, full-bleed 3:2
     planimetric top-down topographic plate** (no sky, no horizon, no
     perspective vanishing point) using percentage coordinates for landmark
     placement and cartographic terms (**opaque gouache and watercolor on
     grained vellum, fine iron-gall contours and hachures, miniature raised
     landmark relief, broad negative space**), with hard exclusions for all
     text, labels, numbers, icons, compasses, dotted trails, borders, and UI.
   - Apply all place names, route lines, numbered viewpoints, scale bars, and
     compass roses in a **separate vector/HTML/PDF overlay layer** so every
     label stays crisp and routes can be verified mathematically against the
     route table.

---

## Stage 1: Flagship AAA Starting Scene (PROVEN — ~1h 25m wall-clock)

**Measured Benchmark (*Ascendant — First Snow*, 01:08 AM → 02:30 AM):**
Delivered a live UE 5.9 dusk harbor street matching the reference painting’s mood
and framing, plus an enterable candlelit inn hearth, a harbor fish market stall,
a 601k-tri hero NPC with live animated prop interaction and dialogue close-up,
6 smoking chimneys, sprint-reactive cold breath, snowfall, and 50 spatialized
audio cues (including 32 surface-aware distance-driven footsteps).

### Exact Recipe That Made It Succeed

1. **Break Material & Engine Ceilings in the First 10 Minutes (Before First Export)**
   - **Ban premature hedging:** Shut down *"I can't promise a 1:1 match"* language
     immediately so the implementer targets the real AAA bar from line 1.
   - **Upgrade the art contract up front:** Never allow an albedo-tint + scalar-roughness
     v1 pipeline. Wire `normal`, `orm`, `opacity`, `emissive`, and `sss`/`sss_color`
     channels into the shared pack/importer contract immediately.
   - **Lock UE 5.9 lighting/geometry defaults early:** Enable Lumen GI & Reflections,
     Nanite, Virtual Shadow Maps, Volumetric Fog, and set `r.Streaming.PoolSize=8000`
     (on 24 GB VRAM GPUs) before the first bake.

2. **Pull Real 2K CC0 PBR Scans Early — Then Visually Audit the Scan Sheet**
   - Pull real 2K CC0 photogrammetry scan families (e.g., Poly Haven stone, dark
     weathered timber, hammered iron/copper, wool, leather, snow) at the start so
     every specialist inherits grounded micro-detail instead of plastic procedurals.
   - **Mandatory scan contact-sheet check (`scancheck.jpg`):** Inspect the downloaded
     scans visually before baking. Catch 404s, unwanted painted wood flaking, overly
     bright orange rust, or undersized 1K hero textures in minute 15 rather than after
     baking 400 actors.

3. **Run 1 Sole Unreal Integrator + 3 Strictly Disjoint Art Specialists (Zero GPU Contention)**
   - **Integrator** owns C++, `Config/`, Unreal level & lighting, bakes, weather,
     audio, street/pier integration, and standalone playtests.
   - **3 Disjoint Specialists** (e.g., `Architecture`, `Cast`, `Fjord`) own separate
     script and `SourceArt/` folders and inspect their own work via **CPU preview
     renderers** so they never collide with UE builds or GPU captures.
   - **Explicit Subagent Relay Rule:** Updating a shared `CONTRACT.md` silently is
     not enough — explicitly relay new PBR/hero-detail mandates (volumetric fur
     tufts, 3D embroidery, dedicated PBR wood/emissive maps, dense snow-laden
     branch cards) to every active subagent before they export v1.

4. **Do 2–3 Surgical Visual Audits on Specialist Previews *Before* First UE Bake (~Min 15–35)**
   - Catch structural ceilings while geometry is still fast to regenerate:
     - **Hero Characters:** Inspect head/hair/hand close-ups for crown bald strips,
       floating hair strands, scalp seams, and sub-millimetre prop grip contact
       (`0` clipping > 1 mm).
     - **Foreground Architecture:** Refuse flat dark backdrop panels where an open
       glowing interior (e.g., blacksmith forge) belongs; demand carved silhouettes
       (scroll brackets, eaves) and grounded foreground storytelling props (firewood
       alcoves, baskets, banners, stone lanterns).
     - **Foliage & Distant Landmarks:** Replace spindly cone-trees early with dense
       snow-bearing branch cards and verify skyline/landmark pixel alignment against
       the reference camera.

5. **Live UE 5.9 First-Light + 1 Macro Atmosphere Pass (~Min 45–80)**
   - Assemble the full multi-pack scene in Unreal, verify collision/thresholds on
     foot, then run **one decisive lighting & surface pass**:
     - Deepen dusk chiaroscuro (avoid 1-stop washed ambient), preserve rich hero
       accents (crimson banners, deep charcoal-indigo cloth), and add distinct
       mirror-wet puddle masks (`roughness ~0.03–0.06`) + scattered ground debris
       (fallen leaves, winter berries) + overhanging framing foliage that keeps
       distant landmark sightlines clear.
     - Pair visuals immediately with living systems: live character animation,
       wind-synced chimney smoke + snowfall + shelter-aware cold breath, and
       distance-driven surface-aware footsteps verified via UE’s offline audio mixer.

6. **CRITICAL PACING GATE — Zoom Out & Explicitly Lock the Opening Shot (~1h 20m–1h 30m)**
   - **Avoid the micro-nitpick trap:** Once the opening shot and first interior/stall
     hit the unmistakable AAA tone, **stop iterating on the opening camera** (do not
     burn hours chasing 1% lamp highlights).
   - Explicitly declare the opening shot **LOCKED** (only revisited naturally when
     living actors like caravans or ferries enter it) and pivot full team momentum
     to the surrounding starting zone.

---

## Stage 2: Surrounding Starting Area at Matching AAA Parity (PROVEN — ~50m wall-clock)

**Measured Benchmark (*Ascendant — First Snow*, 02:30 AM → 03:20 AM):**
Immediately after locking Stage 1, expanded across the full surrounding starting
zone in live UE 5.9 at **zero quality drop-off**:
- **Waterfront & Pier (`Landing01`):** Timber quay, snow-dusted barrels/crates,
  engraved bronze shore bell + pulley rope, hammered copper pilot lamp, and
  interactive inbound ferry docking.
- **Enterable Shore Hall (`Arrival01/hall.jpg`):** Weathered timber harbor hall
  with signable parchment ledger, sea chest, wall chart, glowing **3D carved
  wooden topographic relief map table**, and open shutters framing the pier.
- **Living Street Caravan (`Arrival01/A1-small.jpg`):** Animated father, child,
  and volumetric-fur shaggy pack pony (75 moving parts) walking down the wet
  cobblestones.
- **Full Inland Wilderness & Ridge Overlook (`Summit01/watch.jpg`, `harbour.png`):**
  Lantern-lit snowy forest trail with recessed sledge ruts & bootprints, fork
  signpost, timber gorge bridge, stratified waterfall canyon, timber mountain
  camp (woven Nordic rug, kettle fire, hanging lantern), and a high ridge vista
  looking back down over the entire town, pier, ships, and alpine fjord.
- **Minimalist Nordic RPG UI & Voiced Quests (`Page02`):** Spectral-serif dialogue
  & journal with hand-drawn trail switchback map, 5 quests across 25 stages (1–3
  passing live UE input + corrupted-save fallback tests), and 14 voiced lines cut.

### Exact Recipe That Preserved AAA Parity Across the Wider Zone

1. **Lock Stage 1 Explicitly & Save a Local Git Checkpoint First**
   - Freezing the opening shot (~1h 25m) freed the sole UE integrator to stop
     tweaking spawn and immediately build/bake the pier, interiors, caravan,
     wilderness trail, and RPG systems while reusing Stage 1’s proven lighting,
     sky, weather, and 2K PBR surface library.
2. **Reuse the Shared 2K PBR Surface Library Across Every New Sub-Zone**
   - Because Pier, Shore Hall, Fish Market, Mountain Camp, and Ridge Bridge all
     bound to the **same audited 2K scanned wood/stone/metal/snow/cloth families**,
     every newly baked landmark inherited Stage 1’s tactile richness on bake #1.
3. **Preview-Gate Every New Biome *Before* UE Bake (Preventing Quality Drop-Off)**
   - Inspect specialist CPU previews of newly expanded areas before importing
     into Unreal. Example: `/root/fjord`’s first uphill snow trail preview
     (`wood1_*_cpu.png`) showed blocky vertex-color dirt/snow stair-stepping,
     cutout shoe-stamp footprints, and a floating prop. Catching it at preview
     time produced a dramatic fix in 10 minutes (`base5_*_cpu.png`), so the very
     first live UE 5.9 bake (`Summit01/watch.jpg`) looked AAA immediately.
4. **Build Diegetic World-Connectors Early (Sightlines + In-World Maps)**
   - Connect sub-zones visually and mechanically: open Shore Hall shutters frame
     the pier; the physical 3D carved relief table and the 2D journal map both
     trace the exact playable switchbacks; the summit lookout looks straight back
     down onto the smoking harbor rooftops and boats — making the world feel
     enormous and cohesive without fast travel.
5. **Pair Environment Expansion with Vertical-Slice RPG Functionality**
   - Rather than finishing 100% of static geometry before adding gameplay, wire
     interactive mechanisms (pilot lamp -> bell -> mooring ferry -> signable
     ledger -> summit signal hoist), rotating fallback saves, voiced lines, and
     UI live alongside zone expansion so real bugs (e.g., blank UE font glyphs
     in `Page01` -> fixed in 3 min in `Page02`) get caught early.

---

## Stage 3: Playable Combat, Companion Escort, Voiced Cast, Packaged Build & 115 FPS Profiling (PROVEN — ~1h 10m wall-clock)

**Measured Benchmark (*Ascendant — First Snow*, 03:20 AM → 04:30 AM):**
Turned the complete starting zone into a verified, packaged **1.41 GB standalone
Windows executable** running at **~115 FPS median (8.69 ms, p95 9.74 ms) at
native 1080p** on RTX 4090:
- **Uninterrupted 763m Full-Zone Walkthrough (`Journey01`):** 763 metres / 533
  footsteps across all 5 quests + optional sail repair with zero teleports and
  zero fall recoveries.
- **First-Person Kit & Tactical Melee Combat (`Gloves01`/`Gloves02`/`Fern02`):**
  Stitched gauntlets, physics-hinged Watchman’s Lantern, and Watchman’s Crook
  (quick strike, heavy strike, timed guard/block) against 49-bone volumetric-fur
  wolves — verified on keyboard & controller with solid-ground defeat recovery
  and persistent wolf-clear state across reloads.
- **85m Persistent Companion Rescue (`Mica02` — *A Tail for the Road*):** Item
  handoff from pack -> sled dog sniffs/eats -> 85m escorted return across bridge
  to Kes’s camp mat, pausing when the player lags behind and persisting exact
  route state + warm buff + anti-exploit across reloads.
- **Voiced Lip-Synced Cast & 107-Cue Sound Bank (`Voice02`):** Distinct voiced
  NPCs with jaw lip-sync, visible cold breath during speech, eye-contact QA, and
  motion-synced world foley (pony hooves on walk cycle, inn ladle, net mending,
  parry ring, footsteps).
- **Verified Standalone Packaging & Hybrid Backups:** All 25 quest stages + sail
  repair + normal reload + deliberately corrupted save fallback passed inside the
  packaged `.exe`; private zero-LFS GitHub text mirror (274 files) + Google Drive
  binary snapshot (1,931 files checksum-verified) both verified cleanly.

### Exact Recipe That Made Stage 3 Succeed

1. **Test Uninterrupted On-Foot Collisions Before Packaging**
   - Direct viewpoint tests prove quest logic, but only a continuous simulated
     walk (763m across stairs, gangplanks, doorways, bridges, and switchbacks)
     catches snags, blockers, and step-height traps.
2. **Audit Rendered Gameplay Clips, Not Just Logic Logs**
   - Every visual-gameplay defect caught in Stage 3 came from inspecting live
     rendered playtest frames: Tovan staring down at his ledger (`Voice01` ->
     fixed in `Voice02`), close wolf bite dipping below frame (`Fern02`), below-snow
     test camera (`Gloves01` -> `Gloves02`), and offscreen wolf HUD bar while
     greeting the sled dog (`Mica02`).
3. **Package & Profile Standalone Early (Before Final Cast Polish)**
   - Building the standalone `.exe` (~1.41 GB) at Hour 3.5 proved cooker cleanliness,
     packaged save/audio integrity, and massive GPU headroom (115 FPS native 1080p)
     while leaving plenty of runway to finish remaining cast & world polish safely.
4. **Automate Checksum-Verified Hybrid Backups Alongside Milestones**
   - Run the zero-LFS text mirror + Google Drive binary snapshot + local restore
     verification as part of the milestone rhythm so hours of generated art and
     C++ are never at risk.

---

## Stage 4: Deep Living-World RPG Systems, Diegetic Navigation, Night Cycle & Side Quests (PROVEN — ~1h 55m wall-clock)

**Measured Benchmark (*Ascendant — First Snow*, 04:30 AM → 06:24 AM):**
Transformed the playable vertical slice into a deeply alive, replayable open-world
RPG starting zone featuring **5 main quests + 4 optional side errands (9 total)**
and **8 voiced, lip-synced characters** (Ansa, Tovan, Vela, Pell, Iva, Orri, Kes, Runa):
- **Moonlit Night Watch & Inn Sleep Cycle (`Inn01/watch.jpg`):** Sleeping at the
  Spindle Inn (free with Keeper’s Seal) restores health and shifts the entire harbor,
  pier, trail, and fjord into Moonlit Night Watch with crescent moon, starry sky,
  and subtle Aurora Borealis — persisting across reloads.
- **Merchant Economy & Visible Physical Upgrades (`Alloy01`, `Runa01`):** Three
  working merchants (Iva’s warmth broth, Orri’s smoked char, Tovan’s hammered-bronze
  crook upgrade physically mounted on the weapon) plus Runa’s wearable knit scarf
  physically wrapped on the player’s gauntlet (+0.1s parry window).
- **Player-Piloted Nordic Rowing Skiff (`Coast03`, `Wake02_sea`):** Full clinker-built
  skiff with gloved hands gripping oars, swiveling oarlocks, obstacle oar-lift,
  mesh-clearance channel map (`Channel.bin`), bow wave/wake, 3-buoy lighting quest
  playable at both dusk and moonlit night, and mid-sea save/reload recovery.
- **Diegetic Navigation Trifecta (`Dial01`, `Journal01`, `Way01`):** Handheld
  first-person brass Wayfinder compass (magnetic north + turn pointer) + illustrated
  parchment Harbour Chart generated directly from real level geometry with dynamic
  dashed pathfinding routes (`347m` player-guided walk verified) + 3D carved relief
  table in Shore Hall.
- **Tactile World-Feel & Heart (`Prints02`, `Swerve01`, `Chimes01`, `Soot01`):**
  Dynamic snow bootprints & wolf pawprints (clean across timber bridges), dual-attack
  wolf combat with backstep dodge & timed counter-parry, accessible bridge signal-bell
  puzzle (audible + enameled visual cues), flowing snowmelt street drain, and
  first-person petting + purring audio for hearth cat *Soot*.
- **Full Visual Convergence (`Vellum02/A1-small.jpg`):** Warm vellum lantern glass,
  cool indigo-to-peach alpine dusk sky, broken amber wet-cobblestone reflections, and
  upgraded 8-vessel harbor fleet.

### Exact Recipe That Made Stage 4 Succeed

1. **Every Reward Should Be Physical, Functional, or World-Changing**
   - Avoid throwaway stat-text rewards: the Keeper’s Seal pays for an inn bed that
     changes time of day; Tovan’s bronze binding physically bolts onto your weapon;
     Pell’s Wayfinder becomes a real handheld compass; Runa’s scarf wraps onto your
     gauntlet and extends your parry window.
2. **Generate Maps & Clearance Data Directly from Real Level Meshes**
   - Generating the illustrated parchment Harbour Chart (`atlas.py`) and rowing
     channel clearance grid (`Channel.bin`) directly from the actual UE level geometry
     eliminated map-vs-world drift and made live dashed pathfinding 100% truthful.
3. **Design Puzzles & Encounters for Both Audio and Visual Clarity + Mid-State Saves**
   - Give every side quest its own save state (mid-sea skiff save, mid-bell-sequence
     save, mid-escort dog save), pair audio clues with readable physical symbols, and
     test close/relaunch + anti-double-payout on every single quest.

---

## Stage 5: Tactile First-Person Craft, Living Wildlife, 4K Moving-Route Profiling & Release Sign-Off (PROVEN — ~3h 48m wall-clock)

**Measured Benchmark (*Ascendant — First Snow*, 06:24 AM → 10:12 AM; Full Session ~9h 05m total):**
Elevated the complete playable open-world RPG starting zone to retail-grade
tactile interactivity, living environmental reactivity, 4K performance proof, and
synchronized stereo gameplay capture across **12+ standalone MP4 gameplay videos**:
- **Tactile First-Person Hands-On Mechanics Across Every Core Quest:**
  - *Blacksmithing (`The Dark Turn` — `Iron01_curl`, `EmberTake01.mp4`, `HangTake01.mp4`):*
    5-blow hammer-and-tongs shaping minigame with sparks, glowing deformation,
    quench steam, and carrying the forged hook uphill to hang a permanent roadside
    warming lantern.
  - *Shore Hall Ledger & 3D Relief Table (`Quill02.mp4`, `Relief02.mp4`):* Dipping
    a feather quill, stroking a real-time ink signature across legible parchment,
    stamping a crimson wax seal, and planting a brass-ferrule watch flag onto
    the carved 3D fjord relief map.
  - *Pier Beacon, Bell, Ridge Hoist, Stew & Sail Stitching (`ArrivalTake04.mp4`,
    `Wick01.mp4`, `Hoist01.mp4`, `Supper02.mp4`, `Seam02.mp4`):* Physical lamp
    shutter + coal spoon, two-handed bell rope pull, charred-to-linen wick swap,
    two-handed ratchet lever hoist, ladle-to-crock saffron broth pouring, 9-stitch
    sail repair, and dialogue-born linen towel return (`Pair02`).
- **Living World & Wildlife Polish:** 10-joint reactive pier seagulls (`Wing02`
  — watch, scatter on approach/bell, return to posts), RDR2-style snow shedding
  off 14 spruce boughs (`Bough01`), mapped cobblestone meltwater puddle ripples
  + wet-step audio (34.7 m²), rotating coastal crag lighthouse under Aurora
  Borealis (`Gallery01`), ferry double-flash bow reply, 7-ship summit cascade
  (`Tops02`), fine-fur timber wolf + sled dog *Mica* coats (`coat_pair.png`,
  `Mica04_trail`), and copperplate-engraved 4-page Controls Watchbook (`Guide01`).
- **4K Moving-Route Profiling & Standalone Shipping Builds (`Quartz02_70`, `Long04`/`Long05`):**
  - **4K (3840 × 2160 @ 70% TSR)** over a repeatable 52 m walk: **84.32 FPS mean**
    (`p50 11.68 ms`, `p95 13.91 ms`, `max 15.89 ms`, **0.0% frames > 16.7 ms**,
    **0 hitches > 50 ms** across 1,373 frames); Native 4K averaged **53.8 FPS**.
  - **Uninterrupted Packaged Walkthroughs:** `Long04` (763.7 m / 538 footsteps)
    and `Long05` (778 m including towels + sail stitching) passed with zero
    teleports or fall recoveries; radial gamepad dead-zone verified at 30 & 90 Hz.
  - **NVMe SSD Acceleration & Final Builds/Backups:** Mirroring active UE bakes
    to NVMe SSD cut package times to **76 seconds** (`WinFourth` exited cleanly
    with `ExitCode=0`); Google Drive snapshot verified **4,231 files** (`132/132`
    archives) alongside the private zero-LFS GitHub code mirror.

### Exact Recipe That Made Stage 5 Succeed

1. **Move Active Unreal Cooking/Packaging to NVMe SSD (Keep Repo Path Intact)**
   - If the workspace sits on a rotational HDD (`D:`), sync builds to a local NVMe
     checkout (`C:\Unreal\<Project>` with `TestRuns` junctioned) to cut C++ build,
     cook, and packaging loops to ~1 minute without changing the user's repo path.
2. **Give Every Core Quest Verb a Physical, Interrupt-Safe First-Person Interaction**
   - Tie quest state saves to the exact physical commit moment (coal touching wick,
     second ladle pour, wax seal landing, bowl touching bench) and test mid-action
     cancel + quit + relaunch across 3–5 launches so players never soft-lock or
     double-claim rewards.
3. **Profile Moving Routes at Target Display Resolution (4K), Not Idle Spawn**
   - Measure frame-time percentiles (`p50`, `p95`, `p99`, `max`, `fractionOver16ms`)
     while actively walking across streaming/lighting transitions, keep video/audio
     recording separate from timed frames, and add a built-in reproducible benchmark
     flag (`-FirstSnowBenchmark`) that exits cleanly without mutating player saves.
4. **Close World-Scale Narrative Loops Visually Across the Zone**
   - Make major actions visible from afar (ferry bow double-flash replying to the
     pier bell; 7 moored ships lighting masthead lamps in a 5-second cascade seen
     from the summit winch; forged lantern staying permanently lit on the uphill
     trail) and turn memorable NPC dialogue lines into real playable side errands.
5. **Run Full-Session Ambition Control Up Front, Then Trust Autonomy**
   - Across a 9+ hour build (*Ascendant — First Snow*), **all 6 Creative Director
     corrections occurred in the first 90 minutes** (01:14 → 02:34 AM) to break
     material/engine ceilings, enforce subagent relays, audit v1 renders, and lock
     the opening shot for zone expansion. Zero corrections were needed across the
     final **6h 38m** once the AAA floor and pacing rhythm were established.

---

## Cross-Stage Photorealism & Visual QA Craft (Distilled from *Afterlight* + *Ascendant*)

Apply these five proven graphics & verification habits across every stage:

1. **The *"Look Down, Turn Around, and Look Through the Hole"* Parity Rule**
   - Any peripheral area visible as a tiny sliver from spawn (a yard through a
     window, back-lots seen from an overlook, the view looking back into a room)
     becomes *the whole screen* when the player walks there. Audit reverse views,
     open-shutter sightlines, and peripheral skirts at the exact same quality bar
     as the hero vista.
2. **Distance-Culled Underfoot Micro-Clutter (High Density, Near-Zero FPS Cost)**
   - To make *"walking right up and looking down at your feet"* feel genuinely
     photorealistic, populate local ground layers (fallen leaves, pine needles,
     twigs, chipped ice, wood shavings, pebbles, debris) via heavily instanced
     scatter with tight cull distances and shadows enabled only on larger chunks.
3. **Flat-Diffuse Albedo Generation + Shader Roughness/Fresnel & Architectural Wear**
   - When generating or selecting albedo textures for glossy/wet/tiled surfaces,
     demand **flat uniform diffuse light, zero shine, zero shadows, and zero
     baked-in seams**, then drive joints, roughness variation, and Fresnel angle
     response in the shader so specular highlights glide realistically as the
     player walks past.
   - Anchor weathering to **real architectural causes** (rain streaks beneath
     windowsills, rust drips under iron brackets, damp grime at waterlines)
     rather than uniform tiled wear.
4. **Hold Camera Exposure Fixed During Lighting A/B Comparisons**
   - Auto-exposure silently brightens darker frames and masks true GI/bounce
     improvements. Lock exposure manually whenever capturing before/after
     lighting verification pairs.
5. **Surface Native Rendered Pixel Resolution & Steer by Physical Phenomenon**
   - Expose or log the actual rendered pixel resolution during standalone 60 fps
     checks so hidden dynamic-resolution caps never silently soften the frame.
   - Steer visual fixes by naming the **real physical phenomenon** plus a
     screenshot (*"wet stone and dry timber shouldn't catch light the same way"*)
     rather than micromanaging low-level shader knobs.

---

## Core Technical Architecture (Verified from *Ascendant — First Snow*)

This exact 4-layer architecture is why *First Snow* hit millimetre-accurate AAA
craft in ~9 hours without GPU stalls or brittle AI mesh noise:

1. **Deterministic Metric Art Contract (`CONTRACT.md` + `.meshbin` + Blender FBX)**
   - **Static & articulated world/props/humans:** Authored in Python against a
     single shared world coordinate frame (metres, shared `road(x)`/`curbs(x)`
     curves and fixed camera) into a tiny deterministic binary format
     (`<I3*(8f4B)>`: material ID + 3 vertices with local XYZ, normal, UV, sRGB
     vertex color) plus `scene.json` (pivots, instances, lights, collision boxes,
     FX markers, and 5-channel PBR overrides: `texture`, `normal`, `orm`,
     `opacity`, `emissive`, `sss`/`sss_color`).
   - **Skinned skeletal quadrupeds/creatures:** Exported from headless Blender
     as cm-scale `SK_*.fbx` + `AS_*.fbx` clips (standard cm-scale Blender FBX
     skeletal export) and driven in C++ (`UAnimInstance` / socket sampling).
2. **Zero-GPU-Contention Specialist Verification (3 CPU QA Pipelines)**
   - Characters & prop grips: Headless **Blender CPU Cycles + CPU BVH**
     (`blender -b --factory-startup`) measuring signed triangle-face clearances
     (down to ~1 mm).
   - Landscapes, vegetation & ships: Fast **CPU rasterizer** (`*_cpu.png`) for
     instant multi-angle composition checks.
   - Architecture & interiors: Automated **walkway/collision clearance audits**
     plus CPU renders—never competing with UE 5.9 for the RTX GPU.
3. **Human-Safe Headless UE Baker (`bake.py` + `user_edits.py` + `surface_library.py`)**
   - One sole Unreal integrator bakes specialist packs into a live editable UE
     level using audited 2K CC0 Poly Haven scan families.
   - `user_edits.py` snapshots builder-tagged actors and material instances
     (`level_state.json`, `mi_state.json`) before every bake and re-applies any
     human transforms, deletions, or material overrides afterward.
   - Active bakes/packaging mirror to a local **NVMe SSD checkout** (keeping
     the canonical repo path intact and `TestRuns` junctioned), cutting full
     Windows Shipping cooks to ~76 seconds.
4. **Automated Offscreen Playtest, Profiling & Video/Audio Capture (`playtest.py` + `HarbourProbe` + `HarbourReel`)**
   - Launches `UnrealEditor.exe ... -game` or packaged `Ascendant.exe` with
     `-TestDir=... -SimulatedPlayer -Multiprocess -RenderOffscreen -d3d12`
     (or `-nullrhi` for fast pure-logic walkthroughs).
   - Drives a file protocol (`cmd.txt` → `events.log`), injecting real input
     through `FInputKeyEventArgs`, capturing full-res frames, logging
     `frames.csv` / `profile.json`, and recording synchronized stereo MP4s via
     `-AudioMixer -DeterministicAudio -FPS=30 -UseFixedTimeStep`.

---

## First-10-Minute Region Blueprint (`Direction.md` + `CONTRACT.md` + `AGENTS.md`)

When production is authorized, carry the [Regional World Design](#regional-world-design)
brief into the three project documents before generating any meshes. Keep the
map and route table in the region's `Direction.md` and use the same distances,
elevations and landmark positions in `CONTRACT.md`.

1. **Region `Direction.md` (Visual & Experiential Target):**
   - **Reference Anchors:** Pick 1–2 hero paintings (kept strictly outside the
     shipping game), solve the exact spawn camera (`HFOV`, pitch, eye height),
     record **4 measurable pixel anchors** (e.g., distant landmark, foreground
     hero, horizon/sky break, primary light source), and log target luminance
     percentiles (`P10`, `P50`, `P90`).
   - **"Player Feeling → Craft Term → Concrete In-Game Check" Table:** Translate
     plain-English vibe into testable criteria (camera matching, environmental
     response, contact Foley, material response at 30 cm, occupational staging,
     quest progression, regional sightlines).
   - **Lore & Audience Boundaries:** Pin the source lore revision, what is
     canon vs. local adaptation, and what secrets stay hidden from the player.
2. **Region `CONTRACT.md` (Shared Spatial & PBR Truth):**
   - Define the region's shared spline/elevation functions (e.g., `road(x)`,
     `curbs(x)`, waterline/terrain height), metric pivot rules, triangle budgets,
     and all 5 PBR material channels (`normal`, `orm`, `opacity`, `emissive`,
     `sss`).
   - Explicitly relay `CONTRACT.md` to every active subagent whenever updated.
3. **Project `AGENTS.md` (Ownership & Non-Negotiable Refusals):**
   - Enforce **1 sole Unreal integrator** + **3 strictly disjoint art
     specialists** with separate script and `SourceArt/<Region>/<Role>` folders.
   - List explicit refusals (flat facades, fake mountains, generic dummies,
     plastic snow/water, nonfunctional rewards, reproducible soft locks).

---

## Hard-Won UE 5.9 Engineering Traps (Distilled from *Ascendant*'s `LESSONS.md`)

Bake these 12 verified rules into every new zone from Day 0 to avoid hours of
debugging:

1. **Close-up character eyes:** Nanite simplifies small dark irises at dialogue
   distance—use raised separate eye geometry on a non-Nanite static mesh.
2. **Offscreen automated input:** Slate focus ignores held keys offscreen—inject
   dev test input via `FInputKeyEventArgs` on the active `PlayerController` and
   assert real world displacement, not just exit code `0`.
3. **Offscreen audio captures:** Unfocused windows mute audio—use UE's offline
   audio mixer (`-AudioMixer -DeterministicAudio`) and verify non-zero signal
   level and duration on every capture.
4. **World-space vs. render-scaled first-person hands:** Render-scaled FP hands
   avoid wall clipping while carrying weapons, but break alignment with world
   props—switch to true **world-space hands** for physical interactions (forge,
   quill, rowing, cooking, levers, hanging cloth).
5. **Signed triangle-face contact tests:** Vertex-only clearance checks still
   allow tools (quills, handles) to slice through palm triangles—test signed
   penetration against actual triangle faces and sweep the mesh against the
   stage.
6. **Unique transient effect component names:** Never reuse a material name as a
   component name across two emitters (e.g., kettle steam vs. player breath)—UE
   silently overwrites the component in the renderer.
7. **Gamepad radial dead-zone:** UE's default per-axis dead-zone makes shallow
   diagonals sticky—read raw stick axes once, apply unified radial filtering,
   and test diagonal walk & turn speeds at two frame rates (e.g., 30 & 90 Hz).
8. **Actor vs. TargetPoint name priority:** A runtime mesh actor and an editor
   `TargetPoint` can share a tag/name and load in arbitrary order—give mesh
   actors priority when binding interactive/moving objects.
9. **Disable unity builds for C++ game modules:** Clean checkouts vs. dirty
   working trees group translation units differently and trigger hidden
   file-local symbol collisions; disable unity builds and include every needed
   header explicitly.
10. **Asset-registry warm-up before `-Multiprocess`:** Finish
    `search_all_assets(True)` + `wait_for_completion()` during editor bakes so
    isolated `-Multiprocess` playtests don't rescan 10,000+ packages every run.
11. **Protect human material overrides on mesh re-import:** UE can silently
    reassign actor material slots in memory when a mesh updates—diff against
    the last imported snapshot (`user_edits.py`) before rewriting meshes.
12. **Single-revision hybrid backups:** Always cut the zero-LFS GitHub text
    mirror and the Google Drive binary snapshot from the **exact same local
    Git+LFS checkpoint**, verify LFS object hashes locally, and only promote
    remote manifests after read-back verification.

---

## Repeatable Multi-Area / New-Biome Kickoff Guide

### A. Expanding an Existing Project (e.g., Adding Area 2+ to *Ascendant*)

*First Snow*'s quests/NPCs/spots are already JSON-driven (`Specs/FirstSnow.json`),
while C++ actors (`Harbour*`) and `bake.py` are still wired to one map. Before
launching Area 2 inside the same project:

1. **Run a 20–30 min Phase 0 Core-Extraction Pass:** Generalize the shared core
   (traveller movement/input, save/recovery, journal/chart/controls UI, combat,
   audio/weather, `.meshbin` baker, `user_edits.py`, `playtest.py`,
   `local_ssd.py`) so Area 1 (*First Snow*) stays 100% intact and Area 2 plugs
   in as its own map (`/Game/<Region>/Maps/<Region>`), region spec
   (`Specs/<Region>.json`), `SourceArt/<Region>/` packs, and in-world travel
   transition (e.g., boarding a ship or crossing a mountain pass while keeping
   player level, marks, pack, and gear).
2. **Complete [Regional World Design](#regional-world-design).** Reuse any
   planning brief already agreed with the user. Check both sides of the
   crossing against the existing route, sightlines and player progression.
3. **Pull Fresh Biome 2K Poly Haven Scans** matching the new biome's stone,
   wood, foliage, ground, and fabrics—and visually audit `scancheck.jpg` before
   baking.
4. **Author Region `Direction.md` + `CONTRACT.md`**, spin up **3 disjoint art
   specialists** for the new biome, and run **Stages 1 → 5** using the exact
   timings and gates above.

### B. Copy-Paste Kickoff Protocol (New Biome or New Project)

Start with [Regional World Design](#regional-world-design). When production
begins, give both leads the same map, route table and arrival references.
To reliably repeat *First Snow*'s breakthrough quality, use a **2-agent setup
for the first 90 minutes**:

1. **Builder Thread (Astra + 3 Disjoint Specialists):**
   - Load `aaa-rpg-production-playbook` + `ambitious-creative-direction` +
     region lore + hero reference painting(s).
   - Require `Direction.md` (4 pixel anchors, camera math, luma percentiles,
     feeling→check table) and `CONTRACT.md` (shared coordinates + 5-channel PBR
     + audited 2K scans) in the first 10 minutes.
   - Mandate zero hedging, CPU-only specialist previews, and `user_edits.py`
     protection.
2. **Independent Creative Director Thread (Neon — First 90–120 Minutes Critical):**
   - Check that the first playable route delivers the planned reveal, route
     choice and return view. Compare actual travel time with the route table.
   - Monitor the builder's reasoning, subagent relays, and first renders every
     ~10 minutes.
   - Catch early ceilings in Minutes 0–45 (hedging, flat PBR, silent contract
     updates, first hair/face/architecture/foliage previews, first UE lighting
     pass).
   - **Enforce the ~1h 30m Pacing Gate:** Explicitly declare the opening shot
     **LOCKED** once it hits the AAA tone, audit the first surrounding-area
     preview for quality parity, and let the builder run autonomously through
     Stages 2–5.
