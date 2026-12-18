# Failure Registry
Searchable record of root causes and prevention. Add entries with `~/.claude/scripts/jarvis-report.ps1 -Failure ...`. Project bug logs (e.g. [[Truck Game/Bug Log]]) keep game bugs; this registry keeps Jarvis/process failures and anything cross-project.

### F-001 Jarvis / Agent swarm hit usage limit
- Date: 2026-12-14
- Root cause: 13 agents launched in parallel; 5-hour usage limit reached before any wrote output.
- Fix: rule to run at most 2–3 agents at once, most important first.
- Prevention: rule in [[Standing Orders]]; agents told to write partial results early.
- Verification / regression test: health check flags agents without a model/effort setting.
- Status: Verified
- Incident ID: F-001
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded


### F-002 Jarvis / Memory split across sessions
- Date: 2026-12-16 08:37
- Root cause: Auto-memory is saved per scratch session and deleted with it; new sessions never see it. Jarvis set fh-* agents to sonnet against the owner's 2026-12-15 'Opus at medium effort' preference, which was only in an old session's memory.
- Fix: Reverted from backup the same turn; set effort: medium on fh-* agents instead.
- Prevention: Durable facts moved to vault Jarvis/Standing Orders.md; global CLAUDE.md tells Jarvis to read it first; health check counts leftover session-memory files.
- Verification / regression test: Diffed fh-* agents against backup; jarvis-health.ps1 run
- Status: Verified
- Incident ID: F-002
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

### F-003 YouTube / VP-0007 comp captions + 3D title
- Date: 2026-12-17 20:25
- Root cause: Timeline '|' phrase breaks rendered as a middle dot (touch·turns); a 3D 'TICKLE ROBOT' title reused in the MORE shot crossed x 900 into the Shorts UI. Stills checks were 70%-of-shot, captions were not composited on them.
- Fix: comp7 SEP map turns '|' into ', ' or ' = '; ttl removed from MORE and its 58 frames re-rendered.
- Prevention: Before the full comp, composite one still per caption line (comp7.py <b> out.png <t>) and check the contact sheet for text and x 60-900.
- Verification / regression test: Final contact sheet clean; yt-qa and render-check PASS. Jarvis re-checked the 12-frame contact sheet at publish (2026-12-17): no stray dots, title inside x 60-900. VP-0007 is live on YouTube, Instagram and TikTok.
- Status: Verified
- Incident ID: F-003
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

### F-004 YouTube / VP-0008 loudnorm went dynamic on TTS voice
- Date: 2026-12-17 21:50
- Root cause: ffmpeg loudnorm switched to dynamic mode (high peak-to-loudness ratio of the Kokoro voice), pumping the mix.
- Fix: Linear gain to -14 LUFS plus an oversampled (192 kHz) -2.3 dB limiter in mix8.py.
- Prevention: Use linear gain + oversampled limiter for TTS mixes; check LRA is not crushed.
- Verification / regression test: Final -14.0 LUFS, TP -2.2 dBTP, LRA 1.1
- Status: Verified
- Incident ID: F-004
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

### F-005 YouTube / VP-0008 voice-over-music margin failed at -11 dB duck
- Date: 2026-12-17 21:50
- Root cause: Duck of -11 dB without lookahead and full-range music left only 12.9 dB per phrase / 5.5 dB momentary margin.
- Fix: Duck -18 dB (gap -7 dB), 120 ms lookahead, 120 Hz high-pass on music.
- Prevention: qa_audio8.py measures margin on stems; gate >= 15 dB before comp.
- Verification / regression test: Min phrase 23.7 dB, momentary 17.2 dB
- Status: Verified
- Incident ID: F-005
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

### F-006 YouTube / VP-0008 stale captions after script cut + ENERGY hold
- Date: 2026-12-17 21:50
- Root cause: timeline.json kept captions from the pre-cut script (L2 showed Lets RACE while voice said Fastest humans ever); ENERGY shot settled on a pose and render-check found a 0.6-0.8 s freeze.
- Fix: Captions regenerated to match spoken phrases (L2, L9); compositor push raised (0.14, 0.26 on ENERGY).
- Prevention: After any script cut, diff caption parts against spoken phrases; run render-check before the upload encode.
- Verification / regression test: Caption stills match audio; render-check 12/12, 0 freezes
- Status: Verified
- Incident ID: F-006
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

### F-007 YouTube / VP-0009 upload copy over 10 MB at 1800k + 3-line captions at 70 px
- Date: 2026-12-17 22:10
- Root cause: (a) 2-pass x264 at 1800k plus 192k AAC is about 10.1 MiB for a 42.5 s Short, so the 1800k recipe only fits videos of about 40 s or less. (b) At the bigger 70 px caption font, long proper names ("GREAT BASIN NATIONAL PARK", 1091 px against a 760 px box) wrap to 3 lines and leave single words alone on a line.
- Fix: (a) Upload copy re-encoded at 1650k (9.36 MiB). (b) comp9 supports a '|' manual line break, an assert stops the build on any 3-line caption, and long lines are split at the spoken phrase start.
- Prevention: (a) Choose the bitrate from the duration: kbps <= (10 MB x 8 / duration) - 200. (b) Run the cards check (`comp9.py <build> <dir> cards`) and view the probe sheet before the full render.
- Verification / regression test: Upload copy yt-qa PASS, 9.4 MB; cards check 0 safe-zone violations, every caption 2 lines or fewer
- Status: Verified
- Incident ID: F-007
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

### F-008 YouTube / VP-0009 comp crop
- Date: 2026-12-17 23:04
- Root cause: larger float drift pushed PIL crop box outside the source image (ValueError box can't exceed original image size)
- Fix: clamp px/py to [0, src-size] before resize
- Prevention: always clamp drift offsets against zoom margin; caption-over-body checks need a Blender bbox pass, not eyeballing
- Verification / regression test: full comp ran 1276 frames
- Status: Completed
- Incident ID: F-008
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

### F-009 Technical Infrastructure / Task T-20261218-002 dead-lettered: TEST failing task (backbone v3)
- Incident ID: F-009
- Timestamp: 2026-12-18 15:03
- Date: 2026-12-18 15:03
- Department: Technical Infrastructure
- Agent/Service: cv-dev
- Description: Task T-20261218-002 (script) failed 3 of 3 attempts and was moved to the dead-letter queue. Last result: exit : test-fail: deliberate failure
- Severity: Medium
- Root cause: not yet determined (last result: exit : test-fail: deliberate failure)
- Repair assignment: cv-dev
- Repair procedure: Read the output in queue\T-20261218-002.json, fix the script/cause, then run: jios.ps1 task retry -Id T-20261218-002
- Verification result: not recorded
- Prevention: not recorded
- Status: Archived
- Signature: task-dead:test-fail.ps1
- Note: test incident

### F-010 Technical Infrastructure / Task T-20261218-001 dead-lettered: TEST ok task (backbone v3)
- Incident ID: F-010
- Timestamp: 2026-12-18 15:03
- Date: 2026-12-18 15:03
- Department: Technical Infrastructure
- Agent/Service: cv-dev
- Description: Task T-20261218-001 (script) failed 3 of 3 attempts and was moved to the dead-letter queue. Last result: exit : test-ok ran at 2026-12-18T15:03:20
- Severity: Medium
- Root cause: not yet determined (last result: exit : test-ok ran at 2026-12-18T15:03:20)
- Repair assignment: cv-dev
- Repair procedure: Read the output in queue\T-20261218-001.json, fix the script/cause, then run: jios.ps1 task retry -Id T-20261218-001
- Verification result: not recorded
- Prevention: not recorded
- Status: Open
- Signature: task-dead:test-ok.ps1
- Note: queue task T-20261218-001

### F-011 Technical Infrastructure / TEST recurring probe
- Incident ID: F-011
- Timestamp: 2026-12-18 15:03
- Date: 2026-12-18 15:03
- Department: Technical Infrastructure
- Agent/Service: test-agent
- Description: test incident
- Severity: Low
- Root cause: test
- Repair assignment: not recorded
- Repair procedure: not recorded
- Verification result: not recorded
- Prevention: not recorded
- Status: Open
- Signature: test-sig

### F-012 Technical Infrastructure / TEST recurring probe
- Incident ID: F-012
- Timestamp: 2026-12-18 15:03
- Date: 2026-12-18 15:03
- Department: Technical Infrastructure
- Agent/Service: test-agent
- Description: test incident
- Severity: Low
- Root cause: test
- Repair assignment: not recorded
- Repair procedure: not recorded
- Verification result: not recorded
- Prevention: not recorded
- Status: Open
- Signature: test-sig
- Recurring: yes (also F-011, 2026-12-18 15:03)
- Why the previous repair was insufficient: REQUIRED - not yet recorded

### F-013 TestProj / legacy call probe
- Incident ID: F-013
- Timestamp: 2026-12-18 15:03
- Date: 2026-12-18 15:03
- Department: TestProj
- Agent/Service: legacy call probe
- Description: legacy call probe
- Severity: Medium
- Root cause: c
- Repair assignment: not recorded
- Repair procedure: f
- Verification result: t
- Prevention: p
- Status: Completed
- Signature: legacy-call-probe
