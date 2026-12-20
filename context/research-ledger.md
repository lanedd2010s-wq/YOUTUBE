# Research Ledger

Single shared queue for all research agents (registry: [[JARVIS_ALL_AGENTS_MASTER]]). Jarvis (or jr-research-coordinator) adds a task record **before** research starts. One lead per question. Max 3 research agents active at once, enforced by the `research-guard.ps1` hook (it also refuses agents without a task id, a 'prior research checked' line, or a duplicate assignment). Token use per run: [[Usage Log]].
Sources: [[Source Index]] Â· Findings: `Findings/<research_id> <agent>.md`

## Legacy source documents (ingested, not separate agents)
- [[Research - Creature Movement]] Â· [[Research - Genre and Core Loops]] Â· [[Research - Rarity Mutations Eggs Events]] Â· [[Research - UI Feel Audio Monetization]] (Fish Game/Intel, research_id FH-LEGACY)

## Task records
<!-- template:
### R-YYYYMMDD-NN: <short title>
- question / decision it feeds:
- lead: <agent> Â· supporting: <agent: distinct subquestion>
- scope owned: Â· excluded:
- prior research checked: (run research-search.ps1; name the notes that already cover this, or 'none found')
- sources already claimed: (check Source Index)
- deliverable Â· priority:
- dependencies / handoff targets:
- status: open | in progress | done (findings link)
-->
### R-20261216-01: Odds disclosure rules + presenting ultra-rare odds (handoff test)
- question / decision it feeds: future 1-in-100,000 egg reveal concept (registry Part I Â§8) must be policy-safe; research only.
- lead: jr-roblox-platform-intel: What do Roblox's official rules currently require for paid random items (odds disclosure, age/region limits)? Â· supporting: jr-rarity-collection: Given those rules, how do successful games communicate very low odds (1-in-10k+) to players in index/reveal UI? (must not repeat policy)
- scope owned: platform = official policy text only; rarity = player-facing presentation patterns only. excluded: pricing, monetization design, building anything.
- sources already claimed: check Source Index (FH-LEGACY covers some rarity/egg pages).
- deliverable Â· priority: two short handoffs in Findings/, max 4 sources each Â· test priority.
- dependencies / handoff targets: rarity depends on platform finding.
- status: done 2026-12-16 Â· [[R-20261216-01 jr-roblox-platform-intel]] Â· [[R-20261216-01 jr-rarity-collection]] Â· result: second agent added presentation patterns only, no policy repeat (handoff test PASSED). Follow-ups noted, not scheduled.

### R-20261216-02: Model eval: Opus rerun of the R-20261216-01 platform question
- question / decision it feeds: owner asked whether Opus research quality justifies its cost over Sonnet. Controlled A/B: same prompt as the Sonnet lead run, different model.
- lead: jr-roblox-platform-intel (inherits Opus 5.5) Â· supporting: none
- scope owned: same as R-20261216-01 lead. excluded: presentation/UI, pricing.
- prior research checked: R-20261216-01 jr-roblox-platform-intel (Sonnet answer to the same question; deliberately not shown to the eval agent), FH-LEGACY Rarity Mutations Eggs Events
- sources already claimed: R-20261216-01 sources; eval agent checks but does not -Add.
- deliverable Â· priority: Findings/R-20261216-02 jr-roblox-platform-intel (Opus eval).md Â· eval, one run only.
- dependencies / handoff targets: Jarvis compares against the Sonnet file.
- status: done 2026-12-16 Â· [[R-20261216-02 jr-roblox-platform-intel (Opus eval)]] Â· verdict in [[Model Eval 2026-12-16]]

### R-20261216-03: Break Cars for Strength: strength-sim worlds, pacing, server size, first 60 seconds, phone Punch HUD
- question / decision it feeds: Break Cars island count/themes, gate ratio, minutes per island, server size, first-60-seconds script, Punch button layout (planning thread updates the game notes from the summary).
- lead: jr-roblox-market-intel: Q1 worlds at launch vs now, themes/order, gate ratios; Q3 server sizes; Q4 first 10/30/60 seconds in top strength/punch sims. Â· supporting: jr-game-systems-progression: Q2 time per world for a free player and what keeps later worlds rewarding (milestones, pets, upgrades, bosses, dailies); Q5 phone HUD rules for a big action button (safe areas, thumb zones, jump/thumbstick collision). Must not repeat Q1/Q3/Q4 data.
- scope owned: market = observed facts from named games; progression = pacing/retention structure + mobile HUD rules. excluded: monetization pricing, Robux products, building anything.
- prior research checked: research-search.ps1 'strength simulator', 'Muscle Legends' (none found); 'first 60 seconds', 'thumb zone', 'server size' hit Fish Game/Intel Research - Genre and Core Loops, Research - UI Feel Audio Monetization (steal/egg genre, not strength sims; reuse only general mobile-UI points).
- sources already claimed: check Source Index before fetching; -Add new sources with this id.
- deliverable Â· priority: Findings/R-20261216-03 <agent>.md each, then Jarvis summary Findings/R-20261216-03 Break Cars research summary.md Â· high (active build).
- dependencies / handoff targets: planning thread for Break Cars notes.
- status: done 2026-12-16 Â· [[R-20261216-03 jr-roblox-market-intel]] Â· [[R-20261216-03 jr-game-systems-progression]] Â· summary [[R-20261216-03 Break Cars research summary]]. Gaps: launch world counts and minutes-per-world unpublished; optional timed first-play follow-up not scheduled.

<!-- R-20261216-04..08: Break Cars deep research round (Lane 2026-12-16: "use every agent", research before building). Shared context for all: one long shared island 1 with 8-9 car levels (stacked cars where it fits, every destroyed car explodes), up to 8 players sharing the same lane flow with per-player progress, rebirths IN (higher rebirths unlock better punching bags in a dedicated bag area), dedicated upgrades area (physical + UI) and eggs area, 10 islands planned but only island 1 built, polish bar = top Roblox studio quality. Current grey box: Documents\BreakCars\BreakCars_Dev.rbxlx; notes in Break Cars for Strength\. -->
### R-20261216-04: Break Cars: what makes top simulators studio-grade + rebirth/bag/upgrade loops
- question / decision it feeds: Break Cars island 1 rebuild: polish/juice/retention patterns, rebirth costs and pacing tied to punching-bag tiers, upgrade design, layout of bag/upgrade/egg areas on one island.
- lead: jr-roblox-market-intel: observed facts from named top simulators (strength/punch/clicker/progression sims, 2024-2026): what polish they ship (feedback, onboarding, HUD, area layout, social proof), how rebirths and training-equipment tiers are structured and gated, where bag/upgrade/egg areas sit relative to spawn. Â· supporting: jr-game-systems-progression: turn that into systems: rebirth cost curve and reward (multiplier vs unlocks), bag tier rewards vs car rewards so cars stay the main loop, upgrade tree (what to buy with Coins), pacing targets for first rebirth; must not repeat market data.
- scope owned: market = observed facts; progression = system design + pacing math. excluded: Robux pricing (R-06), engineering, art, audio.
- prior research checked: research-search 'rebirth' -> Fish Game/Intel Research - Genre and Core Loops, Dev - Phase 4B Economy, R-20261216-03 findings + summary (server size, worlds, first 60 s already covered: do not repeat); 'punching bag' -> only Break Cars design notes; 'upgrade' -> same notes.
- sources already claimed: check Source Index; -Add new sources with this id.
- deliverable Â· priority: Findings/R-20261216-04 <agent>.md each Â· high (active build).
- dependencies / handoff targets: Jarvis summary R-20261216-09.
- status: stopped 2026-12-17 Â· owner order "STOP RUNNING NOW"; Break Cars / Roblox mission retired 2026-12-16; no process was running

### R-20261216-05: Break Cars: Luau architecture, shared-lane multiplayer, destruction tech, phone budgets
- question / decision it feeds: rebuild architecture for island 1.
- lead: jr-roblox-engineering: current best practice for Luau project structure, server-authoritative progression and anti-exploit for a punch sim, DataStore/session-locking patterns, how 8 players can share one lane while each sees their own car/wall state (client-side per-player cars with server-authoritative HP vs server-owned cars vs other patterns), stacked-car destruction (physics vs scripted/fake debris, pooling, network ownership), Input Action System and Server Authority features. Â· supporting: jr-performance-qa-reliability: phone budgets (parts, particles, debris, draw calls, memory) for 8 players breaking cars at once, and a test plan (multi-client Studio tests, exploit tests, timing tests); must not repeat architecture.
- scope owned: engineering + performance/testing. excluded: art direction, VFX look, economy.
- prior research checked: research-search 'server authoritative' -> Fish Game/Intel Research - Creature Movement, CreatureVerse Ability Framework v1 (creature-specific, reuse only general points); 'datastore' -> CreatureVerse Master Plan, cv-data agent; 'explosion' none.
- sources already claimed: check Source Index; -Add new sources with this id.
- deliverable Â· priority: Findings/R-20261216-05 <agent>.md each Â· high.
- dependencies / handoff targets: Jarvis summary R-20261216-09; cv-dev/fh-developer for the build.
- status: stopped 2026-12-17 Â· owner order "STOP RUNNING NOW"; Break Cars / Roblox mission retired 2026-12-16; no process was running

### R-20261216-06: Break Cars: egg area, pets, odds, upgrades and fair monetization
- question / decision it feeds: egg area design and pet system for island 1; future Robux offers.
- lead: jr-rarity-collection: egg area layout and flow, egg tiers/pet rarities for island 1, hatch reveal polish, pet roles in a punch sim (damage helpers vs multipliers), index/collection hooks. Reuse R-20261216-01 for odds presentation. Â· supporting: jr-economy-monetization-research: fair, kid-safe monetization fit for this loop (passes/products common in strength sims, auto-punch, x2 strength, extra pet slots, egg luck), which to defer; coin sinks for upgrades; must not repeat rarity design.
- scope owned: rarity = eggs/pets/reveal; economy = monetization + coin sinks. excluded: policy text (already in R-20261216-01/02), engineering.
- prior research checked: research-search 'egg hatch' -> Fish Game/Intel Research - Rarity Mutations Eggs Events, Research - UI Feel Audio Monetization, R-20261216-01 jr-rarity-collection; 'odds disclosure' -> R-20261216-01/02 (policy settled: reuse, do not redo).
- sources already claimed: check Source Index; -Add new sources with this id.
- deliverable Â· priority: Findings/R-20261216-06 <agent>.md each Â· high.
- dependencies / handoff targets: Jarvis summary R-20261216-09.
- status: stopped 2026-12-17 Â· owner order "STOP RUNNING NOW"; Break Cars / Roblox mission retired 2026-12-16; no process was running

### R-20261216-07: Break Cars: car designs, stacking/destruction look, environment, lighting, VFX, UI polish
- question / decision it feeds: art direction for the island 1 rebuild (Lane dislikes the current look).
- lead: jr-vehicle-art-direction: stylized car designs per level/tier, stacked arrangements, break-apart damage states, long-island layout with 8-9 levels + bag/upgrade/egg areas, environment composition and lighting for an outdoor island, phone mesh budgets. Â· supporting: jr-vfx-visual-presentation: hit impacts, sparks, shockwaves, car explosions, rebirth/egg bursts that read on phones (particle budgets, Roblox ParticleEmitter/Beam/flipbook techniques). Â· supporting: jr-ui-ux-research: studio-grade HUD, world UI (level signs, gate panels, area signage), button feel, upgrade/egg/rebirth screens. Â· supporting: jr-blender-pipeline: building those cars (modular parts, break pieces, LOD, export to Roblox, texture approach).
- scope owned: art / VFX / UI / Blender pipeline as named. excluded: sound, economy, engineering.
- prior research checked: research-search 'lighting' -> Truck Game References/Dev Log (truck art notes, reuse only general points); 'camera shake' -> Fish Game/Intel Research - Creature Movement, Research - UI Feel Audio Monetization, R-20261216-03 summary; 'explosion' none.
- sources already claimed: check Source Index; -Add new sources with this id.
- deliverable Â· priority: Findings/R-20261216-07 <agent>.md each Â· high.
- dependencies / handoff targets: Jarvis summary R-20261216-09.
- status: stopped 2026-12-17 Â· owner order "STOP RUNNING NOW"; Break Cars / Roblox mission retired 2026-12-16; no process was running

### R-20261216-08: Break Cars: SFX for punches, metal hits, car explosions, rebirth/egg chimes
- question / decision it feeds: sound design for island 1.
- lead: jr-audio-identity: what makes impact/explosion/reward SFX crisp and satisfying (layering, pitch variation, ducking, spatial vs 2D), music for a punch sim, how to source original-safe sounds from the free Creator Store and wire them with Roblox's Audio API; a sound list for island 1.
- scope owned: audio only. excluded: VFX, UI.
- prior research checked: research-search 'sound effects' -> Fish Game/Intel Research - UI Feel Audio Monetization, Research - Creature Movement, fh-sound agent (steal/egg genre; reuse general points only).
- sources already claimed: check Source Index; -Add new sources with this id.
- deliverable Â· priority: Findings/R-20261216-08 jr-audio-identity.md Â· high.
- dependencies / handoff targets: Jarvis summary R-20261216-09.
- status: stopped 2026-12-17 Â· owner order "STOP RUNNING NOW"; Break Cars / Roblox mission retired 2026-12-16; no process was running

### R-20261216-11: Break Cars: hands-on play capture of top strength sims (Lane YES 2026-12-16 19:48)
- question / decision it feeds: first 10/30/60 s timings, hit-feel (hit-stop, shake, sound/VFX timing, damage numbers), own vs shared targets on shared maps.
- lead: Jarvis (hands-on, computer-use): play/watch only, no chat, purchases, Robux or credentials. Games: Muscle Legends, Strongman Simulator, Arm Wrestle Simulator (+ Gym League / Ninja Legends if time).
- scope owned: observed timings + feel. excluded: copying any names, art, sounds.
- prior research checked: R-20261216-03 market findings (first 60 s from guides only, no timings); R-20261216-04 market findings (gaps: hit-feel, per-player targets).
- sources already claimed: n/a (first-hand play).
- deliverable Â· priority: Findings/R-20261216-11 Jarvis play capture.md + screenshots in Documents\BreakCars\screens\research\ Â· high.
- dependencies / handoff targets: R-09 summary.
- status: stopped 2026-12-17 Â· owner order "STOP RUNNING NOW"; Break Cars / Roblox mission retired 2026-12-16; no process was running

### R-20261216-10: Break Cars: Blender car set build (Lane 2026-12-16 19:35 "use blender... GET ON IT")
- question / decision it feeds: real modeled cars instead of grey-box parts; early look check by Lane.
- lead: fh-blender (build task, not research): model island 1 car set in Documents\BreakCars\blender\BreakCars_Cars.blend, render each to screens\blender\, export FBX to export\. No uploads.
- scope owned: car meshes, break pieces, materials, renders, FBX. excluded: Roblox import/upload, scripting.
- prior research checked: Truck Game References (truck modeling notes) and Claude Agents\jr-vehicle-art-direction; full art research R-20261216-07 runs in parallel and may revise the look.
- sources already claimed: none needed.
- deliverable Â· priority: .blend + renders + FBX Â· high.
- dependencies / handoff targets: Jarvis review against polish bar; R-20261216-07 findings.
- status: stopped 2026-12-17 Â· owner order "STOP RUNNING NOW"; Break Cars / Roblox mission retired 2026-12-16; no process was running

### R-20261216-12: YouTube production toolchain (editor, voice, free media sources)
- question / decision it feeds: Operating Roadmap Phase 1: which free tools the pipeline uses for editing, narration/TTS, licensed media and subtitles on this Windows PC.
- lead: jr-roblox-engineering (Tooling Research) Â· supporting: none
- scope owned: capability, cost, licence terms (commercial YouTube use), Windows support, automation hooks (CLI/scripting), security. excluded: channel strategy, YouTube policy (R-20261216-14), buying anything.
- prior research checked: research-search for editor/TTS/stock: none found (all earlier research is Roblox).
- sources already claimed: none.
- deliverable Â· priority: Findings/R-20261216-12 jr-roblox-engineering.md, ranked recommendation per category, max ~12 sources Â· high.
- dependencies / handoff targets: cv-dev (pipeline scripts), jr-audio-identity (voice), cv-data (asset register).
- status: done 2026-12-16 Â· [[R-20261216-12 jr-roblox-engineering]]

### R-20261216-13: Channel teardown: successful history / facts / records channels
- question / decision it feeds: Phase 2 launch niche and format; what makes top channels in our pillars work.
- lead: fh-researcher (YouTube Intelligence) Â· supporting: none
- scope owned: public channel/video observations: formats, length, structure, pacing, visual style, packaging, upload cadence, public view counts with dates. excluded: policy rules, tooling, private analytics.
- prior research checked: none found (no earlier YouTube research).
- sources already claimed: none.
- deliverable Â· priority: Findings/R-20261216-13 fh-researcher.md, 6-8 channels, patterns + original opportunities Â· high.
- dependencies / handoff targets: jr-game-systems-progression (launch niche + 12-video list).
- status: done 2026-12-16 Â· [[R-20261216-13 fh-researcher]]

### R-20261216-14: YouTube rules for an AI-assisted educational channel
- question / decision it feeds: Phase 2 policy guardrails for the pipeline and owner decisions (voice, monetization).
- lead: jr-roblox-platform-intel (YouTube Platform and Policy Watch) Â· supporting: none
- scope owned: official YouTube/Google text only: altered or synthetic content disclosure, AI voice, inauthentic / reused / mass-produced content under YPP, YPP eligibility thresholds, copyright and fair use basics, Content ID, made-for-kids setting, misleading metadata. excluded: tools, strategy.
- prior research checked: none found (earlier platform research is Roblox-only).
- sources already claimed: none.
- deliverable Â· priority: Findings/R-20261216-14 jr-roblox-platform-intel.md, each rule with official URL and date checked, plus a pipeline checklist Â· high.
- dependencies / handoff targets: cv-qa (QA Checklist), jr-audio-identity (voice disclosure).
- status: done 2026-12-16 Â· [[R-20261216-14 jr-roblox-platform-intel]]

### R-20261216-15: Launch niche + first 12 video ideas
- question / decision it feeds: Phase 2 launch decision for the owner: which niche/format the channel opens with, and the first 12 videos.
- lead: jr-game-systems-progression (Content Strategy and Calendar) Â· supporting: none
- scope owned: niche choice, series formats, 12 idea cards, cadence proposal. excluded: new channel teardowns, policy research, scripting.
- prior research checked: R-20261216-13 fh-researcher (channel teardown, gaps), R-20261216-14 jr-roblox-platform-intel (policy limits), R-20261216-12 jr-roblox-engineering (tool limits).
- sources already claimed: R-12/13/14 sources; new sources only for per-idea evidence availability.
- deliverable Â· priority: Findings/R-20261216-15 jr-game-systems-progression.md + 12 idea notes in YouTube Media/03 Video Ideas Â· high.
- dependencies / handoff targets: owner picks; then Research desks + fh-eggs fact-check the pick.
- status: done 2026-12-16 Â· [[R-20261216-15 jr-game-systems-progression]] Â· owner approved format + Deepest Hole pilot 2026-12-16

### R-20261216-16: Pilot fact sheet: Kola Superdeep Borehole
- question / decision it feeds: every factual claim in the pilot script must trace to a primary or authoritative source ([[PILOT Deepest Hole Ever Dug]]).
- lead: fh-eggs (Fact Verification) Â· supporting: none
- scope owned: Kola SG-3 facts (dates, depths, temperatures, core findings, why it stopped, current status of the site), deepest-vs-longest borehole records, the 'well to hell' hoax origin, record status. excluded: script writing, visuals, other ideas.
- prior research checked: R-20261216-15 jr-game-systems-progression (idea note sources: USGS OF 86-517, Kozlovsky/Springer 1987).
- sources already claimed: USGS OF 86-517, Springer DOI 10.1007/978-3-642-71137-4.
- deliverable Â· priority: Findings/R-20261216-16 fh-eggs.md fact sheet with source IDs S-01.. Â· high (pilot).
- dependencies / handoff targets: cv-design writes the script only from this sheet.
- status: done 2026-12-16 Â· [[R-20261216-16 fh-eggs]] Â· 30 claims + 5 scale comparisons; disputed: max-depth year, bottom temp, diameter, hoax audio source

### R-20261216-17: Jarvis voice: TTS provider evaluation
- question / decision it feeds: owner directive 2026-12-16 (Presentation, Visuals & Voice Overhaul) - replace or keep Kokoro; candidates for the owner's blind listening test.
- lead: jr-audio-identity (Narration and Voiceover) Â· supporting: none
- scope owned: local open-weight TTS that fits a GTX 1660 SUPER 6 GB, cloud TTS providers (price, rights, latency), narration best practices. excluded: installing, accounts, keys.
- prior research checked: none on TTS (Kokoro chosen by owner 2026-12-16 as stopgap).
- sources already claimed: none.
- deliverable Â· priority: YouTube Media/02 Research/Voice TTS Evaluation 2026-12.md Â· high.
- dependencies / handoff targets: Jarvis builds the voice bake-off from the shortlist.
- status: done 2026-12-16 Â· Local pick Chatterbox Turbo (MIT, ~2.3 GB) then Orpheus GGUF/Zonos; cloud ElevenLabs/Gemini-Chirp3HD/OpenAI/Cartesia; Hume Octave retired; edge-tts not for monetised use.

### R-20261216-18: Motion design, rendering stack and sound design upgrade
- question / decision it feeds: owner directive 2026-12-16 - videos must be cinematic and enjoyable; choose renderer techniques and sound recipe.
- lead: jr-vfx-visual-presentation (Storyboard and Motion Design research) Â· supporting: none
- scope owned: rendering stacks (Python, Blender, JS), motion techniques, Shorts pacing, sound design layering and free licensed sources. excluded: voice, dashboard UI.
- prior research checked: pilot Short build (render_short.py) as baseline.
- sources already claimed: none.
- deliverable Â· priority: YouTube Media/02 Research/Motion Design and Sound Upgrade 2026-12.md Â· high.
- dependencies / handoff targets: cv-vfx / fh-sound implement in render_short.py and sfx_mix.py.
- status: done 2026-12-16 Â· Python stack kept: skia-python draw + NumPy->moderngl post/camera pass, Blender for hero 3D, PIL+NumPy fallback; 10 techniques ranked; SFX recipe = procedural numpy SFX + CC0 (Kenney/Freesound) + ffmpeg sidechain ducking + loudnorm -14 LUFS/-1 dBTP; 24 sources.

### R-20261216-19: JIOS dashboard interface upgrade
- question / decision it feeds: owner directive 2026-12-16 - make JIOS feel like an advanced intelligence interface without losing identity.
- lead: jr-creature-art-direction (Art Director) Â· supporting: none
- scope owned: audit of JIOS Dashboard.html, modern no-build UI motion, data viz, HUD styling, UI sound, accessibility. excluded: editing the dashboard or engine.
- prior research checked: none.
- sources already claimed: none.
- deliverable Â· priority: YouTube Media/02 Research/JIOS Interface Upgrade 2026-12.md Â· medium.
- dependencies / handoff targets: cv-dev implements.
- status: done 2026-12-16 Â· 8 weaknesses + 10 prioritised upgrades (stable render, HUD tokens, briefing band, OFL fonts, native motion, SVG viz, org graph, Jarvis speaks); no-CDN, mostly zero-lib; see 02 Research/JIOS Interface Upgrade 2026-12.md

### R-20261218-01: Pipeline visual defect fixes, character construction, lighting
- question / decision it feeds: owner directive 2026-12-18 - fix audit defects, cohesive rigged character, brighter lighting.
- lead: fh-blender Â· supporting: none
- scope owned: Visual Defect Audit 2026-12-18 fixes, new shared toolchain _pipeline, prototype character, lighting defaults, test render + visual-qc. excluded: publishing, editing VP-00xx originals.
- prior research checked: Visual Defect Audit 2026-12-18; Improvement Brief s7-8; Failure Registry.
- sources already claimed: none.
- deliverable Â· priority: 07 Quality Assurance/Pipeline Fixes 2026-12-18.md Â· high.
- dependencies / handoff targets: Jarvis review; next video build.
- status: partial 2026-12-18 Â· skinned single-armature scientist prototype + shared lighting + gates built in _pipeline; 4 s test passes visual-qc, eyes 100 %, coat, jitter, brightness; not yet wired into a full video build; see 07 Quality Assurance/Pipeline Fixes 2026-12-18.md

### R-20261218-02: Daily expert Shorts study (frame by frame), day 1
- question / decision it feeds: owner directive 2026-12-18 - daily YouTube expert study, permanent.
- lead: fh-researcher Â· supporting: none
- scope owned: 4-6 top animated educational Shorts, 15-point frame review, daily note, template, Technique Library additions. excluded: reference-channel visual bible (R-20261218-03).
- prior research checked: 02 Research Shorts Watch notes (B-001..B-004); Technique Library.
- sources already claimed: none.
- deliverable Â· priority: 02 Research/Daily Study/Daily Study 2026-12-18.md Â· high.
- dependencies / handoff targets: yt-improver, Editorial.
- status: done 2026-12-18 Â· 5 Shorts frame-reviewed (real frame access), 6 new techniques T-0023..T-0028 + evidence log, template made; audio/smoothness not measured
- gap closed 2026-12-18 (fps + loudness measured; layer balance and stutter not measurable without playback): see Daily Study 2026-12-18 section 'Gaps closed' (R-20261218-09)

### R-20261218-03: Reference channel visual analysis and VIBEANIMATIONS visual bible
- question / decision it feeds: owner directive 2026-12-18 - visual research and animation reference library; mascot originality check vs Banana Explains.
- lead: jr-creature-art-direction Â· supporting: none
- scope owned: Banana Explains, Kurzgesagt, Infographics Show, Life Noggin, RealLifeLore, CGP Grey, TED-Ed, Simply Sticks; 10 reference documents. excluded: daily Shorts study (R-20261218-02).
- prior research checked: 12 Visual Intelligence; 14 Creative Intelligence; Mascot Samples.
- sources already claimed: none.
- deliverable Â· priority: 15 Reference Library/Visual Reference/ (10 notes) Â· high.
- dependencies / handoff targets: fh-blender character prototype; QA checklist.
- status: done 2026-12-18 Â· 10 notes written in 15 Reference Library/Visual Reference; Banana Explains feed+thumbnails checked (no video playback, no browser pane); locked scientist not a copy, boy-mascot as briefed is too close unless redesigned per note 01; Simply Sticks and Life Noggin feed not verified
- gap closed 2026-12-18 (Life Noggin verified, Simply Sticks located but ambiguous/tiny): see 02 Animation Reference Channel Database section 'Gaps closed' (R-20261218-09)

### R-20261218-04: Analytics collection and proactive monitoring
- question / decision it feeds: owner directive 2026-12-18 - real performance data, monitoring with severity levels.
- lead: general-purpose (dev) Â· supporting: none
- scope owned: YouTube/Instagram/TikTok API requirements, public-data collector, jarvis-monitor.ps1. excluded: entering credentials.
- prior research checked: jarvis-health.ps1; 08 Analytics notes.
- sources already claimed: none.
- deliverable Â· priority: 08 Analytics/Analytics Infrastructure.md Â· high.
- dependencies / handoff targets: owner provides API access.
- status: done 2026-12-18 Â· collector + monitor built and tested (22 links verified live, counts missing until owner adds YouTube API key); see Analytics Infrastructure.md

### R-20261218-05: Scientist polish and full-build wiring
- question / decision it feeds: owner decision 2026-12-18 - the scientist stays lead mascot; make the rigged asset look at least as good as the old one and use it in a full build.
- lead: fh-blender Â· supporting: none
- scope owned: _pipeline scientist_proto look (outlines, skin, brows), wire new rig into the _pipeline toolchain, colour rebalance day/night, full-length test render + gates. excluded: editing VP-00xx originals, publishing.
- prior research checked: 07 Quality Assurance/Pipeline Fixes 2026-12-18; Mascot Identity System; Visual Defect Audit 2026-12-18.
- sources already claimed: none.
- deliverable Â· priority: 07 Quality Assurance/Pipeline Fixes 2026-12-18.md (round 2 section) Â· high.
- dependencies / handoff targets: yt-mascot-qa review; next video build.
- status: cancelled 2026-12-18 by owner ("Don't continue building the scientist anymore") Â· look done (scientist_v3_contact.png, Jarvis 6/6 pass, Round 3 (Opus) in Pipeline Fixes); remaining: full-build wiring + full-length test render + gates

### R-20261218-06: Best times to post on YouTube Shorts, Instagram Reels, TikTok
- question / decision it feeds: owner directive 2026-12-18 - posting schedule per platform, stored in the vault database.
- lead: jr-game-systems-progression (Content Strategy and Calendar) Â· supporting: none
- scope owned: published posting-time studies (platform docs, Sprout Social / Hootsuite / Buffer / Later style datasets), audience time zone, how to replace general data with our own analytics. excluded: entering credentials, changing any account setting.
- prior research checked: vault grep "best time to post" / "posting time": none found; 08 Analytics/Analytics Infrastructure.md (own data not yet available).
- sources already claimed: none.
- deliverable Â· priority: 08 Analytics/Posting Times.md + `posting_times` rows (frontmatter) Â· high.
- dependencies / handoff targets: yt-publish-prep, Content Strategy calendar.
- status: done 2026-12-18 Â· [[Posting Times]] Â· result: sources disagree (low confidence); starting schedules set per platform, own analytics to replace

### R-20261218-07: VP-0017 fact sheet: How deep is the ocean really (Challenger Deep)
- question / decision it feeds: next video VP-0017 (owner 2026-12-18 "start running new YouTube videos").
- lead: fh-plants (Geography, Incredible Places) Â· supporting: none
- scope owned: every measurement of Challenger Deep (method, year, value, error bar), sources read in full, disputes labelled, 3-5 scale comparisons. excluded: script, visuals.
- prior research checked: idea note "How Deep Is the Ocean Really"; R-20261216-13 teardown; PILOT Deepest Hole script (different topic, no overlap).
- sources already claimed: NOAA repository noaa/33477, NOAA PMEL mooring page (listed in idea note, not yet read in full).
- deliverable Â· priority: 02 Research/Findings/R-20261218-07 fh-plants.md Â· high.
- dependencies / handoff targets: cv-design script, fh-eggs final re-check.
- status: stopped 2026-12-18 Â· owner pivot to niche topics (heavily covered: 50M-view competitors); idea kept as proposed

### R-20261218-08: VP-0018 fact sheet: every building that was ever the tallest in the world
- question / decision it feeds: second new video VP-0018.
- lead: jr-rarity-collection (Records desk) Â· supporting: none
- scope owned: the chain of tallest-building record holders, heights, years, definitions (architectural top vs tip vs structure), disputes. excluded: script, visuals.
- prior research checked: idea note "Every Building That Was Ever the Tallest in the World"; vault grep "tallest building": none beyond the idea note.
- sources already claimed: none.
- deliverable Â· priority: 02 Research/Findings/R-20261218-08 jr-rarity-collection.md Â· high.
- dependencies / handoff targets: cv-design script.
- status: cancelled 2026-12-18 Â· owner pivot to niche topics (tallest-building chain is heavily covered)

### R-20261218-10: Niche topic discovery (under-covered stories, same format)
- question / decision it feeds: owner directive 2026-12-18 - "use niche topics ... find things that some people haven't made a video on"; picks VP-0017 and VP-0018.
- lead: jr-roblox-market-intel (Niche and Competitor Mapping) Â· supporting: none
- scope owned: 25+ candidate topics in channel categories (history, facts, records, science, places, grounded hypotheticals), each checked for existing YouTube coverage, source reliability, visual feasibility; top 8 written as idea notes. excluded: scripts, fact sheets.
- prior research checked: 03 Video Ideas (all), R-20261216-13 teardown, R-20261216-15 launch ideas, VP-0002..VP-0016 topics (avoid repeats).
- sources already claimed: none.
- deliverable Â· priority: 02 Research/Niche Topic Scan 2026-12-18.md + idea notes in 03 Video Ideas Â· high.
- dependencies / handoff targets: Jarvis picks VP-0017/18; desk fact sheets.
- status: done 2026-12-18 Â· 35 candidates scanned, top 8 idea notes written; recommend VP-0017 Mauna Loa 1935 bombing (history) and VP-0018 Inchindown longest echo (records); view counts not visible to search tool

### R-20261218-09: Close research gaps from R-20261218-02 and -03
- question / decision it feeds: finish packages marked with gaps.
- lead: fh-researcher Â· supporting: none
- scope owned: verify Simply Sticks and Life Noggin feeds (R-03 gap); measure audio and motion smoothness for the 5 Shorts in Daily Study 2026-12-18 (R-02 gap). excluded: new channels.
- prior research checked: Daily Study 2026-12-18; 15 Reference Library/Visual Reference notes.
- sources already claimed: the 5 Shorts already in Daily Study 2026-12-18.
- deliverable Â· priority: append "Gaps closed" sections to those notes Â· medium.
- dependencies / handoff targets: yt-improver.
- status: done 2026-12-18 Â· Life Noggin verified (blocky Blocko, not white figure), 4 small Simply Sticks channels found, fps+loudness measured for 5 Shorts; music/voice balance and stutter still need live listen

### R-20261218-11: VP-0017 fact sheet: Mauna Loa 1935 lava bombing
- question / decision it feeds: VP-0017 script (niche pick from R-20261218-10).
- lead: fh-events (Unusual Events desk) Â· supporting: none
- scope owned: what happened Dec 1935 (Patton-era Army Air Corps bombing, Jaggar's request), dates, aircraft, bombs, outcome and the dispute over whether it worked, 1942 repeat; archival photo licences (USGS/NPS public domain). excluded: script.
- prior research checked: Niche Topic Scan 2026-12-18; idea note Mauna Loa 1935 - The Army Bombed a Lava Flow.
- sources already claimed: those listed in the idea note.
- deliverable Â· priority: 02 Research/Findings/R-20261218-11 fh-events.md Â· high.
- dependencies / handoff targets: cv-design script; fh-eggs re-check.
- status: done 2026-12-18 Â· fact sheet complete: 27 Dec 1935, 10 Keystone biplanes, 20 demolition + 20 pointer bombs, effect disputed, 1942 repeat (16 bombs, no effect); one PD photo (USGS 70023)

### R-20261218-12: VP-0018 fact sheet: Inchindown longest echo
- question / decision it feeds: VP-0018 script (niche pick from R-20261218-10).
- lead: jr-rarity-collection (Records desk) Â· supporting: none
- scope owned: Inchindown tanks (size, history, WWII fuel depot), the 2014 Trevor Cox measurement, Guinness 75 s vs Physics Today 112 s explained, why the echo lasts so long (physics). excluded: script.
- prior research checked: Niche Topic Scan 2026-12-18; idea note The Longest Echo in the World - Inchindown.
- sources already claimed: Guinness record page, Physics Today article (read by R-20261218-10).
- deliverable Â· priority: 02 Research/Findings/R-20261218-12 jr-rarity-collection.md Â· high.
- dependencies / handoff targets: cv-design script; fh-eggs re-check.
- status: done 2026-12-18 Â· GWR 75 s is broadband; 112 s is the 125 Hz band only; JASA letter read via summary only

### R-20261218-13: VP-0017 + VP-0018 narration (Kokoro VO)
- question / decision it feeds: pipeline step 12 for VP-0017 and VP-0018.
- lead: jr-audio-identity Â· supporting: none
- scope owned: render both narrations with the house Kokoro voice, measure length and loudness. excluded: music, SFX, mix.
- prior research checked: VP-0015 VO settings and the existing Kokoro pipeline in _pipeline (no new research needed).
- sources already claimed: none.
- deliverable Â· priority: WAV per VP in Videos\YouTube Media\VP-0017 / VP-0018 folders + length noted in each VP note Â· high.
- dependencies / handoff targets: fh-sound mix, fh-fsx edit.
- status: done 2026-12-18 Â· VP-0017 45.38 s (-23.1 LUFS), VP-0018 44.63 s (-21.9 LUFS)

### R-20261218-14: VP-0017 + VP-0018 sound (music bed, SFX, mix preview)
- question / decision it feeds: pipeline step 13 for VP-0017 and VP-0018.
- lead: fh-sound Â· supporting: none
- scope owned: fit storyboard timings to VO timing.json, license-safe music bed + SFX, mixed preview at -14 LUFS. excluded: video render.
- prior research checked: VP-0015 sound/mix settings, asset and license registry, R-20261218-13 VO outputs.
- sources already claimed: none.
- deliverable Â· priority: stems + mix per VP in Videos\YouTube Media\VP-00xx\audio\, Step 13 section in each VP note Â· high.
- dependencies / handoff targets: fh-fsx edit, qa-sync-delivery.
- status: done 2026-12-18 Â· VP-0017 -14.0 LUFS / -1.6 dBTP, VP-0018 -14.0 LUFS / -1.7 dBTP (ebur128)

### R-20261218-15: VP-0019 + VP-0022 fact sheets: oldest recorded voice (1860 phonautograph) and the elephant on the frozen Thames
- question / decision it feeds: pipeline steps 4-5 for VP-0019 (Thu 2026-12-24 slot) and VP-0022 (Fri 2026-12-25 slot).
- lead: fh-events Â· supporting: none
- scope owned: high-confidence fact sheet per topic (primary/institutional sources, dates, disputed points labelled), plus a YouTube coverage re-check. excluded: script, visuals.
- prior research checked: Niche Topic Scan 2026-12-18 (R-20261218-10) and the two idea notes in 03 Video Ideas; Source Index has no prior sheet on either.
- sources already claimed: whatever the scan lists in the idea notes (re-verify, don't copy).
- deliverable Â· priority: 02 Research/Findings/R-20261218-15 fh-events.md Â· high.
- dependencies / handoff targets: cv-design (steps 6-9).
- status: done 2026-12-18 Â· [[R-20261218-15 fh-events]] Â· result: VP-0019 GO with title change ("oldest voice ever recorded" disputed by 1857 trace; use "oldest you can play back"); VP-0022 DROP recommended (elephant has no primary source; Andrews 1887 full text has none; fair itself verified)

### R-20261218-16: VP-0020 fact sheet: longest lightning bolt ever recorded (WMO megaflash records)
- question / decision it feeds: pipeline steps 4-5 for VP-0020 (Thu 2026-12-24 slot).
- lead: jr-rarity-collection Â· supporting: none
- scope owned: record values, dates, places, measuring method, WMO certification wording; official vs unofficial labelled. excluded: script, visuals.
- prior research checked: Niche Topic Scan 2026-12-18 (R-20261218-10), idea note "The Longest Lightning Bolt Ever Recorded"; Source Index entry from the scan.
- sources already claimed: scan's WMO links (re-verify).
- deliverable Â· priority: 02 Research/Findings/R-20261218-16 jr-rarity-collection.md Â· high.
- dependencies / handoff targets: cv-design.
- status: done 2026-12-18 (jr-rarity-collection; 14 claims, see Findings file)

### R-20261218-18: VP-0020 narration (Kokoro VO)
- question / decision it feeds: pipeline step 12 for VP-0020.
- lead: jr-audio-identity Â· supporting: none
- scope owned: Kokoro am_michael VO + timing.json from the VP-0020 script, VP-0015/VP-0017 voice chain. excluded: music, mix.
- prior research checked: R-20261218-13 (VP-0017/0018 VO settings, vo_gen_vp1718.py).
- sources already claimed: none.
- deliverable Â· priority: Videos\YouTube Media\VP-0020\audio\ + Step 12 section in the VP note Â· high.
- dependencies / handoff targets: fh-sound.
- status: done 2026-12-18 (jr-audio-identity; 41.21 s, -21.6 LUFS, peak -1.9 dBFS; see VP-0020 Step 12 VO)

### R-20261218-19: VP-0023 fact sheet: Einstein's tea leaf paradox
- question / decision it feeds: pipeline steps 4-5 for VP-0023 (Fri 2026-12-25 6 PM ET, replaces dropped VP-0022).
- lead: jr-creature-motion-ai (science desk) Â· supporting: none
- scope owned: Einstein 1926 paper, secondary flow explanation, river meanders link, real-world uses; disputed points labelled. excluded: script.
- prior research checked: Niche Topic Scan 2026-12-18 (R-20261218-10), idea note "Einsteins Tea Leaf Paradox".
- sources already claimed: scan's links (re-verify).
- deliverable Â· priority: 02 Research/Findings/R-20261218-19 jr-creature-motion-ai.md Â· high.
- dependencies / handoff targets: cv-design.
- status: done 2026-12-18 (jr-creature-motion-ai): 14 claims, see Findings/R-20261218-19 jr-creature-motion-ai.md

### R-20261218-20: Niche topic scan #2 (refill idea pool)
- question / decision it feeds: topic pool for slots after 2026-12-25 (only 2 unused niche ideas left after VP-0019..0023).
- lead: jr-roblox-market-intel Â· supporting: none
- scope owned: 25+ candidates, coverage check, 6-8 new idea notes with niche evidence; same format as Niche Topic Scan 2026-12-18. excluded: fact sheets.
- prior research checked: Niche Topic Scan 2026-12-18 (R-20261218-10), all 03 Video Ideas notes, published VP list (avoid repeats).
- sources already claimed: none.
- deliverable Â· priority: 02 Research/Niche Topic Scan 2026-12-18 b.md + idea notes Â· medium.
- status: BLOCKED 2026-12-18 ~17:20 ET. The agent stalled on a PowerShell permission prompt during the unattended foreman run and was stopped with nothing saved. Re-run next shift (top priority: only 1 unused niche idea left).
- dependencies / handoff targets: Jarvis (topic picks).

### R-20261218-21: VP-0020 sound (storyboard retime, music bed, SFX, mix preview)
- question / decision it feeds: pipeline step 13 for VP-0020.
- lead: fh-sound Â· supporting: none
- scope owned: retime storyboard to VO timing.json (cuts removed lines), license-safe procedural music + physical SFX, mix at -14 LUFS. excluded: render.
- prior research checked: R-20261218-14 (VP-0017/0018 sound, sound_gen_vp1718.py), R-20261218-18 VO outputs.
- sources already claimed: none.
- deliverable Â· priority: Videos\YouTube Media\VP-0020\audio\ stems + mix, Step 13 section in VP note Â· high.
- dependencies / handoff targets: cv-anim build, qa-sync-delivery.
- status: done 2026-12-18 Â· VP-0020 -14.0 LUFS / -1.6 dBTP (ebur128), voice margin 21.4 dB worst (23.0 over bed), closest SFX to cut 0.15 s, 41.21 s; sound_gen_vp20.py

### R-20261218-17: VP-0021 fact sheet: the clock nobody has wound since 1864
- question / decision it feeds: pipeline steps 4-5 for VP-0021 (Fri 2026-12-25 slot).
- lead: jr-creature-motion-ai (science desk) Â· supporting: none
- scope owned: what the clock is, how it runs, dates, stops/interruptions, institutional sources; disputed points labelled. excluded: script, visuals.
- prior research checked: Niche Topic Scan 2026-12-18 (R-20261218-10), idea note "The Clock Nobody Has Wound Since 1864".
- sources already claimed: scan's links (re-verify).
- deliverable Â· priority: 02 Research/Findings/R-20261218-17 jr-creature-motion-ai.md Â· high.
- dependencies / handoff targets: cv-design.
- status: done 2026-12-18 (jr-creature-motion-ai; 14 claims, see Findings file; Otago/Te Ara pages 403 to fetch, snippet-only)




### R-20261218-22: VO + sound for VP-0019, VP-0021, VP-0023
- question / decision it feeds: pipeline steps 12-13 for the next three videos.
- lead: fh-sound Â· supporting: none
- scope owned: Kokoro am_michael narration (same chain as vo_gen_vp20.py), fit storyboard to timing.json, procedural bed + SFX (sound_gen_vp20.py chain), mix -14 LUFS / TP <= -1.5. excluded: video render.
- prior research checked: R-20261218-13, R-20261218-14 outputs; VP-0020 audio pass.
- sources already claimed: none.
- deliverable Â· priority: VP-00xx\audio\ mix + timing per VP; Step 12/13 sections Â· high.
- dependencies / handoff targets: video builders.
- status: done 2026-12-18

### R-20261218-23: Cover frames + platform thumbnails for VP-0017, VP-0018, VP-0020
- question / decision it feeds: packaging (pipeline thumbnail step) for the next uploads on YouTube, Instagram, TikTok.
- lead: fh-ui Â· supporting: none
- scope owned: 1080x1920 cover frame per VP from the title/thumbnail concept in each note, mobile-legible text, Reels 4:5 grid-safe crop check. excluded: editing the videos.
- prior research checked: each VP note's thumbnail concept; latest Improvement Brief; VP-0015 cover.
- sources already claimed: none.
- deliverable Â· priority: VP-00xx\cover\ PNGs + note section Â· high.
- dependencies / handoff targets: yt-publish-prep.
- status: done 2026-12-18

### R-20261218-24: Niche topic scan round 2
- question / decision it feeds: idea buffer (only 1 unused niche idea left; R-20 stopped with nothing saved).
- lead: jr-roblox-market-intel Â· supporting: none
- scope owned: 20+ new niche candidates in channel lanes (history, facts, records, science, places, grounded hypotheticals) with low top-10 coverage, primary-source availability check, 6 best as idea notes. excluded: topics already in 03 Video Ideas or 06 Video Projects.
- prior research checked: 02 Research/Niche Topic Scan 2026-12-18.md; R-20261218-10, R-20261218-20.
- sources already claimed: none.
- deliverable Â· priority: 02 Research/Niche Topic Scan 2026-12-18 round 2.md + idea notes Â· medium.
- dependencies / handoff targets: foreman / cv-design.
- status: done 2026-12-18

### R-20261218-25: Pre-publish fact re-check VP-0017, VP-0018, VP-0020
- question / decision it feeds: pipeline fact gate before publishing (scripts, on-screen text, publish packages).
- lead: fh-eggs Â· supporting: none
- scope owned: every claim in script, storyboard on-screen text, publish package copy and cover text of the 3 VPs; specifically confirm the 321 km (2007) superseded record against a WMO primary page. excluded: new research.
- prior research checked: R-20261218-11, R-20261218-12, R-20261218-16 fact sheets.
- sources already claimed: those fact sheets' sources.
- deliverable Â· priority: "Fact re-check" section per VP note with PASS/FIX per claim Â· high.
- dependencies / handoff targets: Jarvis publish decision.
- status: done 2026-12-18

### R-20261218-26: VO v2 re-record for R-25 fact fixes (VP-0017, VP-0018)
- question / decision it feeds: fact gate GATE FIX items that change narration.
- lead: fh-sound Â· supporting: none
- scope owned: apply R-25 FIX wording to scripts (VP-0017 L9; VP-0018 L4, L6 cut, L8, L9), re-generate VO with vo_gen_vp1718.py chain, re-mix with sound_gen_vp1718.py chain, write *_v2 files without overwriting v1. excluded: video render.
- prior research checked: R-20261218-25 fact re-check sections; R-20261218-13/14 outputs.
- sources already claimed: R-25 sources.
- deliverable Â· priority: VP-00xx_mix_v2.wav + timing_v2.json + fitted storyboard v2 Â· urgent.
- dependencies / handoff targets: VP-0017 and VP-0018 builders.
- status: done 2026-12-18

### R-20261218-27: Pre-publish fact re-check VP-0019, VP-0021, VP-0023
- status: done
- desk: fh-eggs
- question: is every spoken line, on-screen card and comp.json card in VP-0019, VP-0021 and VP-0023 supported by a page read today?
- prior research checked: R-20261218-17 and R-20261218-19 fact sheets plus the VP-0019 source sheet linked in its note; R-20261218-25 is the same check done for VP-0017, VP-0018 and VP-0020, so those are not repeated.
- output: a "Fact re-check (R-27)" section in each of the three VP notes

### R-20261218-28: Covers for VP-0019, VP-0021, VP-0023
- status: done
- desk: fh-ui
- question: finished 9:16 and 16:9 covers for the three videos, in the same method as VP-0020's
- prior research checked: R-20261218-23 (cover method, done for VP-0017, VP-0018 and VP-0020); no covers exist yet for these three.
- output: cover folders plus a "Cover" section in each VP note

### R-20261218-29: Fact sheets for the next four Shorts (Loma, longest rainbow, Project Mohole, Kilauea footprints)
- status: done
- desk: jr-creature-motion-ai
- question: which claims about each topic are supported by a primary page opened and read, with every data conflict from the scan settled or labelled disputed?
- prior research checked: R-20261218-24 (scan round 2, search summaries only, conflicts listed at its end); idea notes in 03 Video Ideas; no fact sheet exists for these four.
- output: YouTube Media/02 Research/R-20261218-29 Fact Sheets.md

### R-20261218-30: Hashtags and search words per platform
- status: done
- desk: fh-researcher
- question: which hashtags, how many, and which search phrases give a small science/history account views on YouTube Shorts, TikTok and Instagram Reels in late 2026
- prior research checked: R-20261218-10, Posting Times, 02 Research index
- output: YouTube Media/02 Research/Findings/R-20261218-30 fh-researcher.md
- finding: [[R-20261218-30 fh-researcher]]

### R-20261218-31: How small accounts reach 10,000 views
- status: done
- desk: jr-roblox-platform-intel
- question: what decides the first push on each platform, what small faceless science channels did to pass 10,000 views, and what our posts are missing
- prior research checked: R-20261218-30 sibling, Improvement Brief
- output: YouTube Media/02 Research/Findings/R-20261218-31 jr-roblox-platform-intel.md
- finding: [[R-20261218-31 jr-roblox-platform-intel]]

### R-20261218-32: Niche topics with demand but little coverage
- status: done
- desk: jr-roblox-market-intel
- question: 20 topics with proven curiosity and few existing short videos, each with a primary source and a coverage count
- prior research checked: R-20261218-10, R-20261218-24, Fact Sheets R-29, published and planned VP list
- output: YouTube Media/02 Research/Findings/R-20261218-32 jr-roblox-market-intel.md
- finding: [[R-20261218-32 jr-roblox-market-intel]]


### R-20261218-33: Long video A, the Thames Tunnel (1825 to 1843)
- status: done
- desk: jr-creature-anatomy
- question: verified story beats, numbers, conflicts and reference pictures for a 9 to 11 minute video
- prior research checked: R-20261218-32 shortlist item 5 (dinner under the river, 1827); VP-0022 covers the frozen Thames only
- output: YouTube Media/02 Research/Long Videos/LV-01 Thames Tunnel Fact Sheet.md

### R-20261218-34: Long video B, Project Mohole (1957 to 1966)
- status: done
- desk: jr-creature-motion-ai
- question: verified story beats, numbers, conflicts and reference pictures for a 9 to 11 minute video
- prior research checked: R-20261218-29 Fact Sheets (VP-0027 section)
- output: YouTube Media/02 Research/Long Videos/LV-02 Project Mohole Fact Sheet.md

### R-20261218-39: Independent fact check of the LV-01 Thames Tunnel script
- status: done
- desk: fh-eggs
- question: does every line of the narration and cards hold up
- prior research checked: R-20261218-33 fact sheet
- output: YouTube Media/_pipeline/long/LV-01/FACTCHECK2.md

### R-20261218-40: Independent fact check of the LV-02 Project Mohole script
- status: done
- desk: fh-eggs
- question: does every line of the narration and cards hold up
- prior research checked: R-20261218-34 fact sheet
- output: YouTube Media/_pipeline/long/LV-02/FACTCHECK2.md

### R-20261218-38: Independent fact check of the LV-03 script
- status: done
- desk: fh-eggs
- question: does every line of the LV-03 narration and cards hold up
- prior research checked: R-20261218-35 fact sheet
- output: YouTube Media/_pipeline/long/LV-03/FACTCHECK.md

### R-20261218-37: Long-video sound and mix tool (production task, not research)
- status: done
- desk: fh-sound
- question: build long_mix.py (voice chain, music, sound effects, -14 LUFS) for LV-01 to LV-03
- prior research checked: none needed
- output: YouTube Media/_pipeline/long_mix.py + mix.wav per video

### R-20261218-36: LV-03 hotel sets (production task, not research)
- status: done
- desk: fh-blender (3D Props and Scenes)
- question: build and test the Blender set module lv03_a.py for the long video LV-03
- prior research checked: R-20261218-35 (LV-03 fact sheet)
- output: YouTube Media/_pipeline/lv03_a.py + contact sheet in test/lv03_a


### R-20261218-35: Long video C, whole buildings moved in one piece (Brighton Beach Hotel 1888, Chicago raising 1850s and 1860s, Indiana Bell 1930)
- status: done 2026-12-18 · fact sheet 35 facts (12 confirmed, 10 single, 13 disputed) with conflicts, must-not-say lines, beats and clips · 5 public-domain reference photos saved (Wikimedia 429 limit blocked 2 more, no PD Indiana picture found) · three risks listed in the sheet
- desk: fh-events
- question: verified story beats, numbers, conflicts and reference pictures for a 9 to 11 minute video
- prior research checked: R-20261218-32 shortlist item 1 (hotel numbers conflict)
- output: YouTube Media/02 Research/Long Videos/LV-03 Moved Buildings Fact Sheet.md

### R-20261218-41: Next ten niche long-video topics, scored
- status: done 2026-12-19
- desk: Historical Research
- question: which ten niche true stories would carry a 9 to 11 minute animated video, and what do existing YouTube videos on each look like?
- prior research checked: R-32 shortlist (Video Ideas.md), LV-01 to LV-03 fact sheets
- output: V\02 Research\Long Videos\Next Long Topics 2026-12-19.md

### R-20261218-42: Fact sheets for four shortlisted Shorts
- status: done 2026-12-19
- desk: Science, Discoveries and Inventions
- question: verified facts, risks and picture references for Pele's hair, glacier mice (moss balls), the man in Daguerre's empty Paris street (1838), and dunes that push each other
- prior research checked: R-32 shortlist (Video Ideas.md)
- output: V\02 Research\Shorts Fact Sheets\ (one note per topic)

### R-20261218-43: First long videos on a small Shorts channel
- status: done 2026-12-19
- desk: YouTube Platform and Policy Watch
- question: what official YouTube settings and proven habits help a small Shorts channel's first 10-minute videos (related video link, end screens, chapters, verification-gated features, upload limits, first 30 seconds)?
- prior research checked: R-30 hashtags, R-31 10K views
- output: V\02 Research\Findings\R-43 First Long Videos.md

### R-20261218-44: Why a new TikTok account suddenly gets zero views
- status: done 2026-12-19
- desk: jr-roblox-platform-intel
- question: what official TikTok rules and checks explain posts going from about 110 views each to 0, and what to do
- prior research checked: R-30, R-31
- output: YouTube Media/02 Research/Findings/R-44 TikTok Zero Views.md

### R-20261218-45: Long video fact sheet, Mount Washington 231 mph wind 1934
- status: done 2026-12-19
- desk: fh-plants
- question: full sourced fact sheet for a 10-minute video
- prior research checked: Next Long Topics 2026-12-19 (R-41)
- output: YouTube Media/02 Research/Long Videos/LV-04 Mount Washington Fact Sheet.md

### R-20261218-46: Long video fact sheet, Lawrence Hargrave lifted by box kites 1894
- status: done 2026-12-19
- desk: jr-creature-anatomy
- question: full sourced fact sheet for a 10-minute video, settling the height (5 m or 15 m)
- prior research checked: Next Long Topics 2026-12-19 (R-41)
- output: YouTube Media/02 Research/Long Videos/LV-05 Hargrave Kites Fact Sheet.md

### R-20261218-47: Long video fact sheet, the pitch drop experiment
- status: done 2026-12-19
- desk: jr-creature-motion-ai
- question: full sourced fact sheet for a 10-minute video, settling drop dates, viscosity and record status
- prior research checked: Next Long Topics 2026-12-19 (R-41)
- output: YouTube Media/02 Research/Long Videos/LV-06 Pitch Drop Fact Sheet.md

### R-20261218-48: Lake Peigneur 1980 long-video fact sheet (LV-07)
- status: done 2026-12-19 (partial: MSHA report not opened)
- desk: jr-creature-anatomy
- question: What is verified about the 20 November 1980 Lake Peigneur drilling accident, and can it carry a 10-minute video?
- prior research checked: Next Long Topics 2026-12-19.md (R-41)
- output: YouTube Media/02 Research/Long Videos/LV-07 Lake Peigneur Fact Sheet.md

### R-20261218-49: Holmdel horn antenna and pigeons long-video fact sheet (LV-08)
- status: done 2026-12-19 (partial pass)
- desk: fh-eggs
- question: What is verified about Penzias, Wilson, the pigeons and the 1964-65 discovery of the cosmic microwave background?
- prior research checked: Next Long Topics 2026-12-19.md (R-41)
- output: YouTube Media/02 Research/Long Videos/LV-08 Holmdel Horn Fact Sheet.md

### R-20261218-50: LV-09 Weighing the Earth, Cavendish 1798
- status: done 2026-12-19 (partial)
- desk: science, discoveries and inventions
- question: Verified fact sheet for a 9 to 11 minute video on Cavendish's 1797-98 experiment.
- prior research checked: Next Long Topics 2026-12-19; Video Ideas shortlist (R-32). No fact sheet yet.
- output: YouTube Media/02 Research/Long Videos/LV-09 Weighing the Earth Fact Sheet.md

### R-20261218-51: LV-10 Kilauea 1924 explosions
- status: done 2026-12-19 (partial)
- desk: geography, world facts and incredible places
- question: Verified fact sheet for a 9 to 11 minute video on the May 1924 explosions at Halemaumau.
- prior research checked: Next Long Topics 2026-12-19; Video Ideas shortlist (R-32). No fact sheet yet.
- output: YouTube Media/02 Research/Long Videos/LV-10 Kilauea 1924 Fact Sheet.md

### R-20261218-52: LV-02 Mohole, independent check of unverified dates
- status: done 2026-12-19
- desk: fh-eggs
- question: Are the AMSOC founding, March 1957 origin and AMSOC ending dates in the LV-02 script right?
- prior research checked: R-34, long/LV-02/FACTCHECK.md and FACTCHECK2.md
- output: YouTube Media/02 Research/Long Videos/LV-02 Date Check.md

### R-20261218-53: LV-11 How the Leaning Tower of Pisa was straightened, 1990-2001
- status: done 2026-12-19
- desk: fh-plants
- question: What was done, what nearly went wrong, and which numbers are safe?
- prior research checked: R-41 topic list
- output: YouTube Media/02 Research/Long Videos/LV-11 Pisa Tower Rescue Fact Sheet.md

### R-20261218-54: LV-12 The man in the empty Paris street (Daguerre, 1838)
- status: done 2026-12-19
- desk: jr-creature-anatomy
- question: Is there a sourced 9-11 minute story in Daguerre's Boulevard du Temple picture, and which claims are safe?
- prior research checked: R-42 short fact sheet (Daguerre Boulevard du Temple 1838)
- output: YouTube Media/02 Research/Long Videos/LV-12 Daguerre Street Fact Sheet.md

### R-20261218-55: Glacier mice long-video fact sheet
- status: done 2026-12-19
- desk: jr-creature-motion-ai (Science)
- question: Is there enough verified material for a 10-minute video on glacier mice (moss balls that move as a herd), and what is still unknown?
- prior research checked: V\02 Research\Shorts Fact Sheets\ (Glacier Mice, R-42); Next Long Topics 2026-12-19 (R-41)
- output: V\02 Research\Long Videos\LV-13 Glacier Mice Fact Sheet.md

### R-20261218-56: The town that put up mirrors to get winter sun (Rjukan, Norway)
- status: done 2026-12-19
- desk: fh-plants (Places)
- question: Is there enough verified material for a 10-minute video on Rjukan's 2013 sun mirrors, the 1913 idea, the 1928 cable car and Viganella's 2006 mirror?
- prior research checked: Next Long Topics 2026-12-19 (R-41); Video Ideas.md
- output: V\02 Research\Long Videos\LV-14 Rjukan Sun Mirrors Fact Sheet.md

### R-20261218-57: Brunel's atmospheric railway (trains pulled by air, 1847-1848)
- status: done 2026-12-19
- desk: jr-creature-anatomy (Historical)
- question: Is there enough verified material for a 10-minute video on the South Devon atmospheric railway, its leather flap, and why it failed?
- prior research checked: vault search for "atmospheric railway" (none); Video Ideas.md
- output: V\02 Research\Long Videos\LV-15 Atmospheric Railway Fact Sheet.md

### R-20261218-58: The Stockholm telephone tower (thousands of wires over one city, 1887 onward)
- status: done 2026-12-19
- desk: fh-plants (Places)
- question: Is there enough verified material for a 10-minute video on Telefontornet, why it was built, how it emptied and how it ended?
- prior research checked: vault search for "Telefontornet" and "telephone tower"
- output: V\02 Research\Long Videos\LV-16 Stockholm Telephone Tower Fact Sheet.md

### R-20261218-59: The clocks of Paris that ran on compressed air (1880 to the 1920s)
- status: done 2026-12-19
- desk: jr-creature-anatomy (Historical)
- question: Is there enough verified material for a 10-minute video on Paris's pneumatic clock network (Popp, Resch), how it worked, the 1910 flood and its end?
- prior research checked: vault search for "pneumatic clock" and "Popp"
- output: V\02 Research\Long Videos\LV-17 Paris Air Clocks Fact Sheet.md

### R-20261218-60: The 1858 Atlantic cable that worked for about three weeks
- status: done 2026-12-19
- desk: jr-creature-motion-ai (Science and Inventions)
- question: Is there enough verified material for a 10-minute video on the 1858 cable, its slow signals, and whether Whitehouse's high voltage killed it?
- prior research checked: vault search for "Atlantic cable" and "Whitehouse"
- output: V\02 Research\Long Videos\LV-18 1858 Atlantic Cable Fact Sheet.md

### R-20261218-61: Britain's concrete sound mirrors (1915 to 1930s)
- status: done 2026-12-19
- desk: jr-creature-anatomy (Historical Research)
- question: Is there enough verified material for a 10-minute video on the concrete "listening ears" at Denge and along the coast, how they worked, and why radar replaced them?
- prior research checked: vault search for "sound mirror", "acoustic mirror", "Denge"
- output: V\02 Research\Long Videos\LV-19 Sound Mirrors Fact Sheet.md

### R-20261218-62: The ice trade, New England ice shipped to India (1806 to 1880s)
- status: done 2026-12-19
- desk: jr-creature-anatomy (Historical Research)
- question: Is there enough verified material for a 10-minute video on Frederic Tudor, the 1833 voyage of ice to Calcutta, and how the ice survived?
- prior research checked: vault search for "ice trade", "Frederic Tudor"
- output: V\02 Research\Long Videos\LV-20 Ice to India Fact Sheet.md

### R-20261218-63: Turning off the American Falls at Niagara (1969)
- status: done 2026-12-19
- desk: fh-plants (Geography and Incredible Places)
- question: Is there enough verified material for a 10-minute video on the 1969 dewatering, what was found, and why the rocks were left in place?
- prior research checked: vault search for "American Falls", "dewater"
- output: V\02 Research\Long Videos\LV-21 Niagara Turned Off Fact Sheet.md

### R-20261218-64: The Great Epizootic, the 1872 horse flu that stopped American cities
- status: done 2026-12-19
- desk: jr-creature-anatomy
- question: What verifiably happened when horse influenza crossed North America in 1872 to 1873, and is it enough for a 10-minute video?
- prior research checked: vault search for "epizootic" on 2026-12-19: no earlier notes
- output: YouTube Media/02 Research/Long Videos/LV-22 Horse Flu 1872 Fact Sheet.md

### R-20261218-65: The Belville family, who sold Greenwich time in London (1836 to about 1940)
- status: done 2026-12-19
- desk: fh-events
- question: What is verifiably known about the Belvilles' time service, and is it enough for a 10-minute video?
- prior research checked: vault search for "Belville" on 2026-12-19: no earlier notes
- output: YouTube Media/02 Research/Long Videos/LV-23 The Time Sellers Fact Sheet.md

### R-20261218-66: The 1834-1836 Bordeaux telegraph fraud on France's Chappe semaphore line
- status: done 2026-12-19
- desk: fh-events
- question: What is verifiably known about the Blanc brothers' use of the optical telegraph, and is it enough for a 10-minute video?
- prior research checked: vault search for "Chappe", "semaphore", "Blanc brothers" on 2026-12-19: no earlier notes
- output: YouTube Media/02 Research/Long Videos/LV-24 The Telegraph Fraud of 1834 Fact Sheet.md

### R-20261218-67: The Lord Howe Island stick insect, found alive on Ball's Pyramid in 2001
- status: done 2026-12-19
- desk: jr-creature-motion-ai
- question: What is verifiably known about the loss, rediscovery and return of the insect, and is it enough for a 10-minute video?
- prior research checked: vault search for "Ball's Pyramid", "stick insect", "Dryococelus" on 2026-12-19: no earlier notes
- output: YouTube Media/02 Research/Long Videos/LV-25 The Insect on the Rock Fact Sheet.md

### R-20261218-68: Louis Brennan's gyroscope monorail, 1907 to 1910
- status: done 2026-12-19
- desk: science
- question: What did Brennan's self-balancing one-rail train do, who rode it, how did it balance, and why was it dropped?
- prior research checked: vault searched 2026-12-19, see night log
- output: YouTube Media/02 Research/Long Videos/LV-26 The Train That Balanced on One Rail Fact Sheet.md

### R-20261218-69: Watkin's Tower, London's unfinished rival to the Eiffel Tower, 1889 to 1907
- status: done 2026-12-19
- desk: history
- question: How was the Wembley tower planned, how far did it get, why did it stop, and what happened to it?
- prior research checked: vault searched 2026-12-19, see night log
- output: YouTube Media/02 Research/Long Videos/LV-27 Londons Unfinished Eiffel Tower Fact Sheet.md

### R-20261218-70: The Phillips Machine (MONIAC), the computer that ran on water, 1949
- status: done 2026-12-19
- desk: science
- question: Can the Phillips Machine carry a 9 to 11 minute video, with every key fact sourced?
- prior research checked: vault search for MONIAC and Phillips machine, 2026-12-19: none
- output: YouTube Media/02 Research/Long Videos/LV-28 The Computer That Ran on Water Fact Sheet.md

### R-20261218-71: The moving pavement of the 1900 Paris Exposition
- status: done 2026-12-19
- desk: history
- question: Can the 1900 moving pavement carry a 9 to 11 minute video, with every key fact sourced?
- prior research checked: vault search for moving sidewalk, moving pavement, trottoir, Rue de l'Avenir, 2026-12-19: none
- output: YouTube Media/02 Research/Long Videos/LV-29 The Moving Street of Paris 1900 Fact Sheet.md

### R-20261218-72: The Telharmonium, music streamed by telephone, New York 1906
- status: done 2026-12-19
- desk: jr-creature-motion-ai
- question: Is there a checkable 10-minute story in Thaddeus Cahill's Telharmonium (giant electric organ, music sold over telephone wires, 1897 to about 1914)?
- prior research checked: vault searched 2026-12-19, no earlier mention
- output: YouTube Media/02 Research/Long Videos/LV-30 The Music Machine That Filled a Building Fact Sheet.md

### R-20261218-73: The Aerotrain, France's hover train
- status: done 2026-12-19
- desk: jr-creature-motion-ai
- question: What is firmly documented about Jean Bertin's Aerotrain (1965 to 1977), and can it carry a 10-minute video?
- prior research checked: no vault mention of Aerotrain
- output: YouTube Media/02 Research/Long Videos/LV-31 The Train That Floated on Air Fact Sheet.md

### R-20261218-74: The Mundaneum, a paper search engine
- status: done 2026-12-19
- desk: jr-creature-anatomy (Historical Research)
- question: Can the story of Otlet and La Fontaine's Mundaneum (card index, paid queries by post, 1934 removal) carry a 10-minute video on solid sources?
- prior research checked: vault search 2026-12-19 05:13, no mention
- output: YouTube Media/02 Research/Long Videos/LV-32 The Search Engine Made of Paper Fact Sheet.md

### R-20261218-75: Cragside, the house run by water
- status: done 2026-12-19
- desk: jr-creature-motion-ai (Science, Discoveries and Inventions)
- question: Can the story of William Armstrong's Cragside (hydraulic machines, early hydroelectric light) carry a 10-minute video on solid sources?
- prior research checked: vault search 2026-12-19 05:13, no mention
- output: YouTube Media/02 Research/Long Videos/LV-33 The House That Ran on Water Fact Sheet.md

### R-20261218-76: The Steel Ball That Hung in the Deep (Beebe and Barton's Bathysphere, 1930 to 1934)
- status: done 2026-12-19
- desk: jr-creature-motion-ai
- question: Is there a fully sourced 10-minute story in the Bathysphere dives off Bermuda, and what must not be said?
- prior research checked: vault search for Bathysphere 2026-12-19, 0 mentions
- output: YouTube Media/02 Research/Long Videos/LV-34 The Steel Ball in the Deep Fact Sheet.md

### R-20261218-77: The Subway Pushed by a Giant Fan (Alfred Ely Beach, New York, 1870)
- status: done 2026-12-19
- desk: jr-creature-anatomy
- question: Is there a fully sourced 10-minute story in Beach's pneumatic railway under Broadway, and which popular claims are myths?
- prior research checked: vault search for Beach Pneumatic, Ely Beach, pneumatic subway 2026-12-19, 0 mentions
- output: YouTube Media/02 Research/Long Videos/LV-35 The Subway Pushed by a Fan Fact Sheet.md


### R-20261219-01: Daily expert Shorts study (frame by frame), day 2
- question / decision it feeds: owner directive 2026-12-18 - daily YouTube expert study, permanent.
- lead: Jarvis · supporting: none
- scope owned: 4 Shorts (RealLifeLore, MinuteEarth, Zack D. Films, TED-Ed), 15-point frame review, daily note, Technique Library additions.
- prior research checked: Daily Study 2026-12-18; Technique Library; none of the 4 video IDs were in the vault.
- deliverable · priority: 02 Research/Daily Study/Daily Study 2026-12-19.md · high.
- status: done 2026-12-19 · 5 new techniques T-0029..T-0033 + evidence log; audio and smoothness not measured

### R-20261219-02: Fact re-check of the final scripts for VP-0024, VP-0025 and VP-0026
- question / decision it feeds: does every narrated and on-screen claim match its source? Publish gate for all three videos.
- lead: fh-eggs · supporting: none
- scope owned: the claims in the final scripts and publish packages only · excluded: new topics, rewriting style
- prior research checked: R-20261218-29 Fact Sheets (sections 1, 2, 4), R-20261218-24 niche scan round 2; they collected the facts, the final wording has not been re-checked
- sources already claimed: those listed in the fact sheets and in each VP note
- deliverable · priority: Findings/R-20261219-02 fh-eggs.md with PASS / FIX per claim · high
- dependencies / handoff targets: Jarvis (publish gate)
- status: done 2026-12-19 · [[R-20261219-02 fh-eggs]] · VP-0024 FIX (2 voice lines), VP-0025 FIX (1 soft voice line), VP-0026 FIX (1 voice line + text); Guinness currency and USGS toll-range pages (403) unverified

### R-20261219-03: Production build task (not research): finish the VP-0024 scenes
- question / decision it feeds: is VP-0024 ready for the render queue?
- lead: fh-blender · supporting: none
- scope owned: VP-0024 templates and props, stills, pace check · excluded: research, full render, publishing
- prior research checked: R-20261218-29 Fact Sheets section 1 (source of the script); no new research needed
- deliverable · priority: scene files ready to queue, defect list · high
- status: in progress 2026-12-19

### R-20261219-04: Production build task (not research): finish the VP-0025 and VP-0026 scenes
- question / decision it feeds: are VP-0025 and VP-0026 ready for the render queue?
- lead: fh-blender · supporting: none
- scope owned: VP-0025 and VP-0026 templates and props, stills, pace check · excluded: research, full render, publishing
- prior research checked: R-20261218-29 Fact Sheets sections 2 and 4 (source of the scripts); no new research needed
- deliverable · priority: scene files ready to queue, defect list · high
- status: in progress 2026-12-19

### R-20261219-05: What topics do the top animation channels cover that we do not?
- question / decision it feeds: which new topics and story formats to add to Winning Topics and Video Ideas
- lead: yt-winning-topics · supporting: jr-channel-benchmarks
- scope owned: top animation channels (storytelling and explainer), their best topics against their own median, which fit us, "In this town, everyone..." style videos · excluded: changing our animation style, copying scripts or art
- prior research checked: YouTube Trends 2026-12-19 (science explainers only), R-20261216-13 (8-channel teardown), REF-0001 (owner's reference)
- deliverable · priority: ranked topic list with links and measured views, 3 or more ideas for us · high (owner asked 2026-12-19)
- status: part 1 and part 2 delivered 2026-12-20 (part 2 below); part 1 gaps listed in [[Top Animators and Shorts Plan 2026-12-20]] (started 2026-12-19 late evening). Owner widened it: animator styles, community habits, comments, hashtags, titles, top Shorts, and topics beyond science. Run by three general-purpose agents because the named desks cannot use TubeAlfred. First pass: [[Top Shorts Seed List 2026-12-19]]
- **part 2 (owner, 2026-12-20) · priority: high · status: delivered 2026-12-20:**
  - result: [[Story Formats Plan 2026-12-20]] (12 formats ranked, one idea each), from [[Hypothetical Formats 2026-12-20]] and [[Niche Story Formats 2026-12-20]]. Gaps: only 3 Shorts channels measured for hypotheticals, some formats have no channel median
  - follow-up 2026-12-20 (Jarvis): 17 Shorts watched, [[Watched Shorts 2026-12-20]]; six videos scripted, [[Wave Plan 2026-12-20]]; three new fact sheets (shower curtain, snow rollers, Moon gravity house)
  - question: which hypothetical and niche story formats beyond "In this town, everyone..." should we make?
  - start from the owner's examples: "What would happen if this happened in your life", "What would happen if X came", "What would happen if X happened"; then find more formats and niche topics like these
  - prior research to check first: [[Top Animators and Shorts Plan 2026-12-20]], so nothing is researched twice
  - deliverable: ranked list of formats and niche topics with links and measured views against each channel's own median, and at least one idea of ours per format
  - build into the system: add the chosen formats to [[Creative Formats and Categories]], and the topics to [[Winning Topics]] (outside the AUTO block) and [[Video Ideas]]
  - invented stories are allowed under the creative license in [[Standing Orders]]; real-world topics stay factual


### R-20261220-01: Daily expert Shorts study (frame by frame), day 3
- question / decision it feeds: owner directive 2026-12-18 - daily YouTube expert study, permanent.
- lead: Jarvis · supporting: none
- scope owned: 4 Shorts (Primate Economics, SyncNexis Anatomy, The Hidden Comet, Branch Education), 15-point frame review, daily note, Technique Library additions.
- prior research checked: Daily Study 2026-12-18 and 2026-12-19; Technique Library; Watched Shorts 2026-12-20; none of the 4 video IDs were in the vault.
- deliverable · priority: 02 Research/Daily Study/Daily Study 2026-12-20.md · high.
- status: done 2026-12-20 · 4 new techniques T-0034..T-0037 + evidence log; audio and smoothness not measured

### R-20261220-02: Accounts and videos on TikTok, Instagram and YouTube, with sound
- question / decision it feeds: owner directive 2026-12-20 - which accounts, topics and sound pull in views across platforms.
- lead: Jarvis · supporting: none
- scope owned: 17 videos listened to (5 TikTok, 8 Instagram, 4 YouTube), 5 Instagram accounts ranked by real plays, our 3 latest videos compared.
- prior research checked: Watched Shorts 2026-12-20; Top Animators and Styles 2026-12-19; Story Formats Plan 2026-12-20.
- deliverable · priority: YouTube Media/02 Research/Findings/Cross-Platform Accounts With Sound 2026-12-20.md · high.
- status: done 2026-12-20 · ideas checked for crowding on YouTube only; patterns, not proof
