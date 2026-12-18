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
- status: partial 2026-12-18 · skinned single-armature scientist prototype + shared lighting + gates built in _pipeline; 4 s test passes visual-qc, eyes 100 %, coat, jitter, brightness; not yet wired into a full video build; see 07 Quality Assurance/Pipeline Fixes 2026-12-18.md

### R-20261218-02: Daily expert Shorts study (frame by frame), day 1
- question / decision it feeds: owner directive 2026-12-18 - daily YouTube expert study, permanent.
- lead: fh-researcher Â· supporting: none
- scope owned: 4-6 top animated educational Shorts, 15-point frame review, daily note, template, Technique Library additions. excluded: reference-channel visual bible (R-20261218-03).
- prior research checked: 02 Research Shorts Watch notes (B-001..B-004); Technique Library.
- sources already claimed: none.
- deliverable Â· priority: 02 Research/Daily Study/Daily Study 2026-12-18.md Â· high.
- dependencies / handoff targets: yt-improver, Editorial.
- status: done 2026-12-18 · 5 Shorts frame-reviewed (real frame access), 6 new techniques T-0023..T-0028 + evidence log, template made; audio/smoothness not measured

### R-20261218-03: Reference channel visual analysis and VIBEANIMATIONS visual bible
- question / decision it feeds: owner directive 2026-12-18 - visual research and animation reference library; mascot originality check vs Banana Explains.
- lead: jr-creature-art-direction Â· supporting: none
- scope owned: Banana Explains, Kurzgesagt, Infographics Show, Life Noggin, RealLifeLore, CGP Grey, TED-Ed, Simply Sticks; 10 reference documents. excluded: daily Shorts study (R-20261218-02).
- prior research checked: 12 Visual Intelligence; 14 Creative Intelligence; Mascot Samples.
- sources already claimed: none.
- deliverable Â· priority: 15 Reference Library/Visual Reference/ (10 notes) Â· high.
- dependencies / handoff targets: fh-blender character prototype; QA checklist.
- status: done 2026-12-18 · 10 notes written in 15 Reference Library/Visual Reference; Banana Explains feed+thumbnails checked (no video playback, no browser pane); locked scientist not a copy, boy-mascot as briefed is too close unless redesigned per note 01; Simply Sticks and Life Noggin feed not verified

### R-20261218-04: Analytics collection and proactive monitoring
- question / decision it feeds: owner directive 2026-12-18 - real performance data, monitoring with severity levels.
- lead: general-purpose (dev) Â· supporting: none
- scope owned: YouTube/Instagram/TikTok API requirements, public-data collector, jarvis-monitor.ps1. excluded: entering credentials.
- prior research checked: jarvis-health.ps1; 08 Analytics notes.
- sources already claimed: none.
- deliverable Â· priority: 08 Analytics/Analytics Infrastructure.md Â· high.
- dependencies / handoff targets: owner provides API access.
- status: done 2026-12-18 · collector + monitor built and tested (22 links verified live, counts missing until owner adds YouTube API key); see Analytics Infrastructure.md

### R-20261218-05: Scientist polish and full-build wiring
- question / decision it feeds: owner decision 2026-12-18 - the scientist stays lead mascot; make the rigged asset look at least as good as the old one and use it in a full build.
- lead: fh-blender · supporting: none
- scope owned: _pipeline scientist_proto look (outlines, skin, brows), wire new rig into the _pipeline toolchain, colour rebalance day/night, full-length test render + gates. excluded: editing VP-00xx originals, publishing.
- prior research checked: 07 Quality Assurance/Pipeline Fixes 2026-12-18; Mascot Identity System; Visual Defect Audit 2026-12-18.
- sources already claimed: none.
- deliverable · priority: 07 Quality Assurance/Pipeline Fixes 2026-12-18.md (round 2 section) · high.
- dependencies / handoff targets: yt-mascot-qa review; next video build.
- status: open