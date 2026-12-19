---
tags: [jarvis, memory]
updated: 2026-12-16
---
# Standing Orders (durable memory)

Session memory lives in per-session scratch folders and is deleted with the session, so **this note is Jarvis's real long-term memory**. Read it at the start of any project session. Global rules stay in `~/.claude/CLAUDE.md`; this note holds the facts and preferences.

## Owner preferences
- Owner calls the main agent **Jarvis**. Keep usage low; short practical replies; zero visible mistakes.
- Agents: keep on Opus 5.5 at **medium effort** (owner, 2026-12-15). cv-*, tk-* and studio-keeper already pin cheaper models. Don't change models without asking.
- Run at most **2–3 agents at once**, most important first. (10 at once hit the 5-hour limit on 2026-12-14 and lost all work. See [[Failure Registry#F-001]].)
- Apply token-saving setup fixes directly: back up to `~/.claude/backups/`, verify, report how to undo.
- **MISSION (owner master directive, 2026-12-16): YouTube media organization.** Jarvis = executive director (Owner -> Jarvis -> department leads -> specialists). Hub [[YouTube HQ]]; roster [[Agent Directory]] (all 42 agents preserved and reassigned; supersedes JARVIS_ALL_AGENTS_MASTER for roles); pipeline [[Production Pipeline]]; next steps [[Operating Roadmap]].
- Owner wants autonomy: decide routine matters yourself, troubleshoot before escalating, bring only results, finished previews, milestones and real decisions. Never claim done when it isn't.
- **Permanent:** every video gets an owner preview ([[Owner Preview Protocol]]) and passes the [[QA Checklist]] on the exported file. No upload/publish/schedule without the owner's explicit OK (unless the owner writes a publishing policy). No purchases/subscriptions without approval; agents never enter credentials.
- Research is run by Jarvis and the research desks; never fabricate sources, stats, quotes, records or analytics; Guinness claims labelled official/unofficial/outdated; analytics only from real data, estimates labelled.
- Standing permissions: Blender, screen control, YouTube research (watch/study only), creating new agents, installing free tools the pipeline needs.
- **Roblox retired 2026-12-16** ([[Roblox Legacy (Retired)]]): Break Cars, Fish Heist, CreatureVerse, Truck Game kept as reference only. Roblox Studio only if the owner revives a game. Research still goes through [[Jarvis/Research/Research Ledger]] + `research-ledger.ps1`.
- Original work only; never copy another channel's name, branding, scripts, footage, music or thumbnails. Jarvis can't watch TikTok: ask for screenshots.
- Edit vault notes with Edit/Write tools, not PowerShell Set-Content (it once garbled UTF-8).

## Projects
### YouTube Media Organization ([[YouTube HQ]]) — ACTIVE (2026-12-16)
- Status: transition done; Phase 1 (tooling: ffmpeg, editor/TTS/media-source evaluation, `yt-qa.ps1`) is next. Open owner questions listed in [[Operating Roadmap]] (channel, sign-in, budget, voice).
- Backups of the pre-transition state: `~/.claude/backups/2026-12-16-youtube-transition/`.
- **Mascot (owner pick 2026-12-17): Sample A Classic**: wild white burst hair, brass goggles on forehead, white moustache, bright blue glowing eyes, lab coat, blue shirt, red tie. Permanent: appears in every video. Model `Videos\YouTube Media\Mascot Samples\Mascot_Sample_A.blend`, builder `mascot.py` variant A; rules in [[Mascot Identity System]]. Name not chosen yet (owner's call). Every video: 30-45 s default (owner 2026-12-17; longer only if the story needs it), hard max 59 s ([[Shorts Format Spec]]), 22-step [[Production Pipeline]].
- **Creative Intelligence directive (owner, 2026-12-17, permanent):** research, analyse, learn, implement, measure, improve, every video. Lessons with evidence levels (D/C/H) in [[Creative Intelligence Database]]; category rotation (A hypotheticals, B science, C funny-educational, D what-would-happen, E facts/mysteries, F experimental) in [[Creative Formats and Categories]]; no-regression scorecard in [[Quality Baseline]]; owner references go to `Videos\YouTube Media\Reference Library\_Inbox` and are analysed per [[Reference Library]]. Mascot's 4 signature traits (wild hair, goggles, lab outfit, glowing blue eyes) never disappear. Hypotheticals still need real-science receipts.

### iPhone Home Screen tool — ACTIVE (2026-12-19)
- Separate from YouTube and everything else (owner). Owner plugs in the iPhone and says in plain words what they want: folders, page order, dock, widgets. Keep it simple for them.
- Rules agreed: back up first, show the new layout, change the phone only after the owner's yes, then read it back; undo restores the backup. Never deletes apps, photos or messages.
- Status: built. Read, backup, a one-swap change and undo all worked on the real iPhone (iPhone 15, iOS 27.2.1) on 2026-12-19. A full cleanup with 13 new folders also worked the same day. A page is 6 rows of 4: a small widget takes 2 rows, so it cannot follow 5 full rows (iOS moves it up). Apple offers no official way to do this.
- PC setup: `C:\Users\Owner\tools\iphone-layout` (Python venv; layout backups go in `backups`). The Apple Devices app must be open first. The code lives in the Claude session that built it.
- Owner likes the page layout and the spider widget: keep both exactly as is (2026-12-19). Icon style: terminal look (dark tile, glowing pixel drawing, prompt line such as `>yt`). Layout put on the phone 2026-12-19 on the owner's yes and read back: 3 pages, 13 folders. Undo backup: `20261219-141516-944788`.
- Remote start: widget "Start YouTube" (https://claude.ai/artifact/LURGmLd1MLziMA9s5EZ5Yh) opens Claude; the owner taps the session "Start YouTube production" and sends `start`, `status`, `stop` or `test`. Needs the PC on, the Claude app open and Remote Control on for that session. Connection test from the PC passed 2026-12-19; not yet tried from the phone, and no production run was started with it. Do not delete the session that built it: they share a folder.
- PC/mouse/keyboard lighting: paused until the owner upgrades hardware.

## Retired Roblox projects (reference only, 2026-12-16)
### Break Cars for Strength ([[Break Cars for Strength/Home]]) — RETIRED
- Roblox strength game: punch everyday cars. Current spec (Lane 2026-12-16, supersedes older lines): 10 islands planned but only island 1 is built, as one long island with 8-9 car levels; stacked cars that explode; 8 players share the lane with per-player progress; rebirths IN (they unlock better bags in a bag area); upgrades and eggs areas; Blender models; top-studio polish. Phone first.
- **Checkpoints (Lane 2026-12-16):** write a new checkpoint in `Break Cars for Strength/Checkpoints/` (from `_Template.md`) at each milestone and before any long or risky step, and link it from Home + JARVIS_CORE. At session start, resume from the latest checkpoint.
- Design, pacing tables, architecture and decisions live in `Break Cars for Strength/`. Log progress in its Dev Log.
### Fish Heist ([[Fish Game/Game Design]])
- Roblox placeId 93625177770486, universe 10787342779; code in ServerScriptService.FishHeist and ReplicatedStorage.FishHeist; map Workspace.FishHeistMap.
- Steal-a-brainrot genre: steal from bases, passive income, rebirth + upgrades, 125+ fish, 12 levels, phone-first UI, Christmas event. Keep existing saves (migrate, no wipe).
- Team fh-*; charter [[Fish Game/Agent Team]]; intel in `Fish Game/Intel/` (the four research disciplines live there).
- 2026-12-16: not the active build target. The 11 fh-* agents are reassigned to CreatureVerse research support (registry Part I §2); their legacy research is indexed as FH-LEGACY in the Source Index.
### CreatureVerse ([[CreatureVerse/00 Master Plan]], [[CreatureVerse/Dashboard]])
- **Creature notes and library files deleted 2026-12-19 on the owner's word**; one copy of the list remains in `Documents\CreatureVerse\data\source`.
- 320 creatures (CR-01-01..CR-20-16, 20 families x 16) from read-only `creatures_320.json`; additions go in overlays.
- **No Supabase**: Roblox DataStores only. Team cv-*. Files in `Documents\CreatureVerse` (blender/, roblox/place/CreatureVerse_Dev.rbxlx).
### Truck Game ([[Truck Game/Home]])
- Has its own [[Truck Game/Bug Log]]. Blender may have `hd_truck_modern.blend` open: never overwrite another project's open file.


## Jarvis voice (owner decision 2026-12-16)
- Permanent voice: Microsoft neural **Ryan** (en-GB-RyanNeural), picked by the owner as voice C in the blind audition (`Videos\YouTube Media\Voice Eval`).
- One voice everywhere: narration, briefings, notifications. Single entry point: `~/.claude/scripts/jios/jarvis_voice.py` (used by `yt-voice.ps1` and `yt-build/narrate.py`, default voice `ryan`).
- Licensing: the free Edge route is DRAFT ONLY (not licensed for a monetised channel). Anything published must be narrated through Azure Speech (env AZURE_SPEECH_KEY + AZURE_SPEECH_REGION; free F0 tier 0.5M chars/month). `timeline.json` records `licensed_for_publishing`; QA must block publishing when it is false.
- UPDATE 2026-12-16: owner said "dont sign me into microsoft", so Ryan is not usable; video narration uses Kokoro **am_michael** (local, no sign-in), as on VP-0001 and VP-0002.
- Kokoro am_michael stays as the offline fallback. Backups of the pre-switch scripts: `~/.claude/backups/2026-12-16-voice-ryan`.

## Checkpoint 2026-12-16 (late)
- Design stages 1-3 built and APPROVED by owner 2026-12-16 (neural core, archive gold, department constellations): keep this look for JIOS and Obsidian. See YouTube Media/09 Technical/JIOS/Design Decisions.md.
- 17 jr-* agents set to model: sonnet (token saving). Undo: copy ~/.claude/backups/2026-12-16-advance/agents back.
- jarvis-health: Blender/Roblox closed now INFO, not FIX.
- VI: Division + Observation Protocol notes written; 3 videos observed (VI-0003 added), 8 techniques. Next queued: VI-0004, VI-0005.
- Open owner decisions: licensed Azure voice vs local voice (only remaining health warning).

- 2026-12-16 23:00: VP-0001 Short v2 (61.9 s) approved by owner at preview. Stage 15: nothing goes up without a separate publish OK.

- 2026-12-16 23:05: Owner wants Jarvis to upload videos itself, to the YouTube account [email-removed]. Route: YouTube Studio in the app's built-in browser pane. The owner signs in themself (Jarvis never types passwords or 2FA codes). Each video still needs the owner's explicit OK before upload, and public visibility needs its own OK. Default upload is Private.
- 2026-12-16: VP-0001 Short published public at https://youtube.com/shorts/1dsCuOsENbE (owner OK). Owner wants descriptions short, intriguing and without a source list. Custom thumbnails and clickable links need a one-time phone verification on the channel (owner action).
- 2026-12-16: Channel is phone-verified: custom thumbnails and clickable description links now available. Shorts thumbnails must be 9:16.

## Delegation (2026-12-16)
- Owner (away): "TELL JARVIS TAKE IT UNDER CONTROL". Jarvis picked VP-0002 design direction B (giant thermometer) and builds to owner preview. Upload/publish still needs the owner's explicit OK.
- Owner: "MAKE SURE JARVIS COMMAND IS ALWAYS USEABLE" = JIOS dashboard http://localhost:8765 should stay reachable; done 2026-12-17 with owner approval: scheduled task 'Jarvis Command Centre' (logon + every 10 min) runs ~/.claude/scripts/jios-keepalive.ps1; typing `jarvis` in PowerShell opens it (profile function). Undo: Unregister-ScheduledTask 'Jarvis Command Centre'; remove the jarvis function from the PowerShell profile.
- Command Center v2 (2026-12-17, owner directive 'functionality first'): 7 sections (Overview, Agents, YouTube ops, Projects, Knowledge, Automation, Analytics); every value has a real source; no decorative effects. Any new dashboard feature must be tested before it is reported as working. Spec: JIOS Architecture.md section 'Command Center v2'. Backup of the old UI: ~/.claude/backups/jios-redesign-20261217-110855.
- Owner 2026-12-17: "use multiple agents if needed, don't go over 4 at a time" = agent cap is now 4 running at once (was 2-3). Production directive same day: keep making videos, each better than the last, zero mistakes; pre-production (steps 1-9 on paper) of the next video may overlap the current build, renders stay one video at a time.
- Owner 2026-12-17 publishing policy: "YOU DONT HAVE TO SHOW ME PREVIEWS ONLY JARVIS AND HE'LL DECIDE. ALL VIDEOS ARE ALLOWED TO BE PUBLISED TO THE PUBLIC". Jarvis reviews each preview and publishes public only when every gate passes (Owner Preview Protocol, "Publishing policy"). Undo: ~/.claude/backups/publish-rule-20261217.
- Owner 2026-12-17, KEY PRIORITY for every video: "sounds to be perfect, smooth, and able to hear the scientist speaking". Hard audio gates: voice always the loudest element, at least 15 dB over the music during speech (measured on the stems); voice chain HPF 80 Hz, presence lift, de-ess, light compression; 10-30 ms fades on every clip edge with no clicks or pops (check spectrogram/astats at cut points); SFX never under key words; -14 LUFS, TP <= -1.5. Jarvis checks the voice margin and clicks in review before publishing. Owner same day: "between each camera angle change and transition dont add sound, only add that to parts that need them" = NO whoosh/swish SFX on cuts, camera changes or transitions; SFX only where something on screen physically makes a sound (this replaces the old pipeline rule of "SFX on every action"/transition whooshes).
- (Superseded 2026-12-19: YouTube + Instagram only, TikTok paused; see the ACCOUNTS block.) Owner 2026-12-17: "LETS START GENERATING THESE VIDEOS INTO INSTAGRAM AND TIKTOK" = cross-post every video that passes all gates to TikTok and Instagram Reels too (same publishing policy as YouTube). Same 9:16 upload copy (<10 MB); per-platform caption without #shorts; turn on each platform's AI-generated / AI info label (synthetic voice); check the platform's UI safe zone (TikTok right rail + bottom caption). Owner signs in on each platform in the browser pane; agents never enter credentials or create accounts. Log each post URL in the project note. Instagram = @vibeanimations.cinema, signed in 2026-12-17; web flow: + Create, file input, crop "Original", Next, cover "Select from computer" (custom covers work here), TYPE the caption (form_input doesn't stick; never press Escape: it opens "Discard post?"), toggle "Add AI label", Share. TikTok = @richie_.lifestyle (owner's signed-in account, 2026-12-17). TikTok Studio web flow: /tiktokstudio/upload, file input, set viewport 1400x1000 (Save buttons sit off-screen in the narrow pane), CLICK the description box then ctrl+a/Delete and TYPE it (verify via innerText), Edit cover > upload thumb > Save, Show more, per-post Music copyright check + Content check lite ON, decline the account-wide "automatic checks" prompt, Post. New posts show "Content under review / Only me" until review ends: re-check visibility = Everyone afterwards.
- Owner 2026-12-17 (later, overrides the AI-label lines above): "never add ai" = NO AI-generated labels/toggles on any platform and NO "Narration is a synthetic (AI) voice." line in descriptions/captions. Allowed because platforms only require the label for realistic content and ours is stylized cartoon animation. If a video ever shows realistic AI people/places/events, flag it to the owner before posting instead of labeling. (Superseded 2026-12-19: YouTube + Instagram only, TikTok paused; see the ACCOUNTS block.) Owner same day: "always publish each video to each acc on public" = every video that passes the gates goes PUBLIC on YouTube + Instagram + TikTok, no asking. Owner: "dont stop at 50%" = keep producing past 50% usage (the 50% stop is cancelled). Owner: "advance off all accounts and improve ui/text in videos" = use real results from all three accounts plus research to raise on-screen text/UI quality each video; an autonomous improvement agent (yt-improver) reviews every finished video and writes the next video's improvement brief.
- JIOS Solar interface (2026-12-17, owner directive; replaces the stage 1-3 look as the front page): `/` = 3D solar system (Sun = Jarvis Core, Mars = VIBEANIMATIONS Production, etc.), `/classic` = Command Center v2 (still complete; reused inside the planet workspaces). Files: ~/.claude/scripts/jios/solar/. Cinematic entry is the default, Instant entry is optional; both open the same workspace. Free text in the command bar is never sent to a second assistant. Spec: JIOS Architecture.md section 'Solar interface'. Undo: ~/.claude/backups/jios-solar-20261217-190210.

## Jarvis Command live accuracy (owner Section 10, permanent, 2026-12-17)
- Live status comes ONLY from real events in vault `YouTube Media/09 Technical/JIOS/runs.jsonl`: Claude Code hooks (`~/.claude/scripts/jios-hook.ps1` on UserPromptSubmit, Stop, SubagentStart, SubagentStop) and production jobs.
- Run every production job (render, narration, mix, QA) through `~/.claude/scripts/jios-run.ps1 -Ref VP-xxxx -Step <step> -Actor <agent> -- <exe> <args>` (call with & or powershell -Command, never -File). Unwrapped jobs are invisible to the dashboard.
- Checks: dead PID = lost, subagent meta finished = finished, no transcript output 15-20 min = stalled. Never mark anything active by hand: a manual task shows as 'assigned'.
- Undo: restore files from `~/.claude/backups/jios-accuracy-20261217-101341` and remove the jios-hook.ps1 entries from ~/.claude/settings.json.
- 2026-12-17: VP-0003 Krakatoa Short published public at https://youtube.com/shorts/Ys1K1MMMZLE (owner OK). Browser-pane uploads cap at 10 MB: encode an upload copy under 10 MB (2-pass, audio copied) and QA it first.

- Vault edits from PowerShell 5.1: Get-Content/Set-Content read UTF-8 without a BOM as ANSI and corrupt characters like the en dash. Use the Edit tool, or [IO.File]::ReadAllText/WriteAllText with UTF8 (no BOM). (2026-12-17)
- Agent models: owner chose to keep current models (no Opus 5.5 switch for script writer, fact checker, video QA lead, sound mix, yt-improver). Don't ask again unless quality stalls. (2026-12-17)

## Visual quality directive (owner, 2026-12-18, permanent)
- Priority is VISUAL quality: the scientist must look identical in every frame (eyes, goggles, hair, face, clothes, proportions); no missing/misplaced eyes, distorted faces, seams, outlines, pops or jerky moves; smooth connected transitions; polished 3D-cartoon look (not photoreal).
- Keep the audio direction as is (voice, SFX synced to on-screen action, music, clarity).
- Target 2 finished videos per 90 min per account, but never publish unfinished, duplicate or recycled work to hit it. A finished render is not a finished production.
- Every video gets the 10-point Visual QC (`07 Quality Assurance/QA Checklist.md`), inspected start to end by Jarvis before publishing; fix anything wrong first.
- No new features/projects/creative-direction changes; just better videos.
- When the owner returns: production report (totals, per platform, published vs waiting, visual/animation/character improvements, QC failures fixed, remaining problems, best examples, biggest pipeline weakness).

- **2026-12-18 Project folder:** `C:\Users\Owner\Documents\YouTube Production Vault` is the owner's project folder for the channel. It holds junctions only: `Vault Notes (Obsidian)` -> `Downloads\Lanes Vault\YouTube Media`, `Video Files` -> `Videos\YouTube Media`. Keep working at the original paths; never move the real folders. Production Archive is the source of truth for published links.

- 2026-12-18 (owner decision): lead mascot = the white-haired scientist (Sample A, [[Mascot Identity System]]). The brown-haired boy from the 2026-12-18 style sheet is shelved (too close to Banana Explains); 03 Character Design Bible is marked SHELVED. New rigged scientist asset: Videos\YouTube Media\_pipeline\scientist_proto.blend (char_lib.py).

- 2026-12-18 owner rule: every new problem is handled immediately, as soon as it is found (dispatch a fix right away, don't queue it), and keep going until no open problems remain. Owner-only items (credentials, purchases, deletions) are raised to the owner at once instead.
- 2026-12-18 owner: Jarvis may use Remotion (programmatic React video) in the VIBEANIMATIONS pipeline alongside Blender, mainly for captions, stat cards and motion graphics. Setup and licence notes: YouTube Media/09 Technical/Remotion.md.
- 2026-12-18 owner topic rule (permanent): use NICHE topics. Keep the same video format, categories and mascot, but pick true, well-sourced stories, records and science that few or no YouTube videos already cover. Check existing YouTube coverage before approving any idea, and drop heavily covered topics (Challenger Deep, tallest buildings, Everest, Mariana Trench and the like) even when their demand is proven. A niche topic still needs a strong hook. Discovery scan: R-20261218-10, `02 Research/Niche Topic Scan 2026-12-18.md`.
- 2026-12-18 owner (away, permanent until the owner says stop): AUTONOMOUS PRODUCTION MODE. Make videos nonstop for the posting-time slots, 2 per slot. Nothing is sent to the owner; everything goes to Jarvis. Under 80% plan usage, produce. 80-90%: research only. From 90%: save everything to the notes and database (owner update 2026-12-18, replaces the old 65%). After a reset, continue. Goal: at least 3 videos with 10K+ views by 2027-01-17. Don't over-swarm. The spider (JIOS) watches the agents, and stalled crews get helpers. Rules: `YouTube Media/00 Command/Autonomous Production Mode.md`. Driven by the scheduled task vibe-production-foreman (hourly).
- 2026-12-18 owner: research and store the best posting times for YouTube Shorts, Instagram Reels and TikTok in the vault database (`08 Analytics/Posting Times.md`, R-20261218-06). yt-publish-prep uses it.

- 2026-12-18 owner: STOP the new scientist rig work (R-05 cancelled). Build every video with the existing proven toolchain (as VP-0015 was built: _pipeline shortbuild.py / templates). Videos can be built over time, not all at once.

- (Superseded 2026-12-19: YouTube + Instagram only, TikTok paused; see the ACCOUNTS block.) 2026-12-18 owner: post every finished video to EVERY account (YouTube, Instagram, TikTok) via the signed-in browser pane; rules in 00 Command/Autonomous Production Mode.md 'Cross-platform publishing'.
- 2026-12-18 owner (evening): usage thresholds changed: keep producing until about 80%, then research, then at about 90% write everything into the vault notes and the database. The owner likes the lively look (colour-changing walls, wide/close shots); keep it.
- 2026-12-18 (owner): ElevenLabs is available for all future videos, from the batch after VP-0017 to VP-0023. Use the current channel voice as the reference and aim for the same voice, just better. Not urgent: finish the first videos with the current voice, then switch. Before the first use, check that the account's plan allows commercial use and note the licence in the Asset Register.
- **ElevenLabs status (checked 2026-12-18 19:26 ET on its own Subscription page):** the owner signed in; the account is on the **Free** plan (10,000 credits a month, about 10 min of speech), which lists "Commercial license" and "Commercial use" as NOT included. Starter is listed at $6 a month (first month $1) and includes it. Until the owner upgrades, no ElevenLabs audio goes into any published video; Kokoro `am_michael` stays the channel voice. Jarvis must not buy the plan. After an upgrade: pick a voice close to `am_michael`, log the licence in the Asset Register, then switch.
- 2026-12-18 19:35 ET owner, verbatim: "I WANT TO PUBLISH VIDEO NOT SCHEDULE THEM". PUBLISH NOW: every finished video goes PUBLIC as soon as it passes every gate. Do not use Schedule or wait for a posting slot. Replaces the slot-time scheduling rule in Autonomous Production Mode. Quality gates unchanged.
- 2026-12-18 20:00 ET owner (new directive, replaces "Stop at number 20"): Jarvis works on its own initiative, doesn't wait to be told, and may build or learn the coding tools a task needs. Purchases, credentials, deletions and weaker security still need the owner. Production resumed at a pace that protects the PC.
- (TikTok part paused 2026-12-19.) 2026-12-18 owner GOAL: at least 3 videos with 10,000+ views on EACH account (YouTube, TikTok, Instagram), then revenue. Tracked in `YouTube Media/08 Analytics/10K Goal Tracker.md`. Topics always niche; never copy another creator's video; no sloppy videos.
- 2026-12-18 owner: research hashtags and search phrases properly. Rules in `YouTube Media/05 Production Pipeline/Shorts Format Spec.md`, "Tags and search phrase".
- 2026-12-18 PC protection: the PC guard (`~/.claude/scripts/pc-guard/guard.py`, page http://localhost:8766) decides how many renders run at once and keeps Blender open. All renders go through `_pipeline/render_queue.py`, which obeys it. Never render around it.
- 2026-12-18 view readings: read the three signed-in pages, write a readings JSON, run `python -I ~/.claude/scripts/yt-analytics/record-views.py <file>`. It updates the command center, the tracker and `platform-views.csv`. Only measured numbers.
- 2026-12-18 command center: "Needs you" items for the owner live in `~/.claude/scripts/jios/spider/data/owner-todo.json`; remove an item once it is done.
- 2026-12-18 20:45 ET owner: upload to YouTube WITHOUT the verification. Don't wait for it or keep asking. Uploads refused by the daily limit go up once it clears (about 24 hours after the last ones); never try to get around the limit.
- 2026-12-18 map rule: any map shown in a video must use real coastline data (Natural Earth, public domain; example `_pipeline/vp0021_nz.json`), never hand-made blobs.

- (TikTok paused 2026-12-19 evening: post none.) 2026-12-19: TikTok views fell to 0-4 from Dec 18 8 AM on; TikTok pace is one post a day until a post passes 50 views (details: YouTube Media/05 Production Pipeline/Posting Steps TikTok and Instagram.md). Roblox Studio tools switched off in Claude settings to save usage; undo: .claude/backups/roblox_mcp_20261219/restore.py.

> **ACCOUNTS (owner, 2026-12-19 evening, replaces the 11:55 ET hold):** post ONLY on **YouTube and Instagram**. **TikTok is paused** while the owner looks into it; post nothing there until the owner says so, and keep its data and clips. Instagram pace: at most 3 reels a day, at least 3 hours apart (the account was locked after nine reels in under an hour). If Instagram asks for a check or a code, stop and tell the owner.

- **Upgrade (owner, 2026-12-19 evening):**
  - **One-pass ready:** run `~/.claude/scripts/ready-gate/ready_gate.py <ID>` once; READY means publish, NOT READY means fix exactly what it lists. No repeated re-checking.
  - **Topics:** choose from `YouTube Media/11 Strategy/Winning Topics.md` (our own results) first, with niche tags. **Uploads:** `YouTube Media/05 Production Pipeline/Upload Routes.md`. Long videos of 9 to 10 minutes are wanted; the owner is making custom thumbnails.
  - **Storage:** the PC must stay under 380 GB used. `~/.claude/scripts/storage-guard/storage_guard.py` checks hourly. If it goes over, delete older things JARVIS doesn't need, never the owner's. Deleting is ON (owner OK in chat, 2026-12-19): over 380 GB it permanently removes only the leftovers in its fixed list. Off switch: delete `ARMED.json` beside the script. Never widen the list without asking the owner.
  - **Usage:** `~/.claude/scripts/usage-engine/usage_engine.py --gate` decides the pace (PRODUCE, PACE, RESEARCH, SAVE). Department: `01 Agents/Departments/Usage Reactor.md`.
  - **Team view:** http://localhost:8765/spider/team.html. The owner does not want previews or photos sent.
  - **Obsidian stays lean:** save facts that change future work, not logs or repeats. Fix and fact-check mistakes at once. **Goal:** at least $10K a month (`08 Analytics/Revenue Path.md`).

- **Storage (owner, 2026-12-19):** "please make sure whatever doesn't need to go into my PC for storage, take it away." Keep the PC lean: once a video is live and its finished mp4 opens fine, its render frames, fix renders and test frames are leftovers. Always keep finished mp4s, _hq masters, scripts, .blend, audio, thumbnails, covers, captions and notes. Render photos (owner, 2026-12-19): keep only the ones from recently published videos, in `Videos\YouTube Media\Review Photos`; once they are reviewed and what is needed from them has been brought to the owner, delete them. The owner also said to delete what Jarvis clearly doesn't need, but keep research and photo references. Look inside first; ask before anything the owner hasn't named or that holds their own work. Never touch the owner's games, Documents, Pictures or Downloads without being told.
