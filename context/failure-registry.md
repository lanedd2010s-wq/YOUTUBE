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
- Status: Verified
- Incident ID: F-008
- Department: not recorded
- Agent/Service: not recorded
- Description: not recorded
- Severity: not recorded
- Repair assignment: not recorded

## 2026-12-19: production foreman stopped for about a day
- **Cause:** every `vibe-production-foreman` run since 2026-12-19 02:14 UTC started in ask-first permission mode. Its first PowerShell command waited about 49 minutes for an approval nobody gave, then the run was cut off. Seven runs affected. The two daily tasks run in auto mode and work.
- **Fix (owner only):** set the task's permission mode to Auto in the app and stop the waiting run. Agents must not change permission modes or approve prompts.
- **Prevent:** when a scheduled task shows "stopped" or "needs input" twice, check its permission mode first.

### F-014 Technical Infrastructure / JIOS server not answering on 8765 after restart
- Incident ID: F-014
- Timestamp: 2026-12-19 18:42
- Date: 2026-12-19 18:42
- Department: Technical Infrastructure
- Agent/Service: jios-server
- Description: JIOS server not answering on 8765 after restart
- Severity: High
- Root cause: not yet determined (keepalive could not bring it back within 30 s)
- Repair assignment: cv-dev
- Repair procedure: run jios-keepalive.ps1 in a console and read the error; check the "Jarvis Command Centre" scheduled task
- Verification result: not recorded
- Prevention: not recorded
- Status: Open
- Signature: service-down:jios-server

- Date: 2026-12-19 20:32
- Department: Visual Production
- Agent/Service: shortbuild.py templates
- Description: VP-0028 and VP-0029 failed the JITTER gate after a full render
- Severity: Medium
- Root cause: gestures stretch to the shot length, so "point" in a 1.1 s shot and "wave" in a 1.5 s shot move the arm faster than 12 deg per frame
- Repair assignment: Jarvis
- Repair procedure: change the gesture in the template (talk or shrug), move only that shot's frames away, queue the job again
- Verification result: arm speed calculated at 6.6 and 4.3 deg per frame; both Shorts re-rendered and READY, 20 of 20 checks, at 20:49
- Prevention: before queueing any Short or long video run `_pipeline\gesture_speed.py <template or shots.json>` (1 s, no cost). Shortest safe shots at 30 fps: wave 2.05 s, point and think 1.2 s, talk 0.65 s, shrug 0.55 s
- Status: Repaired
- Signature: jitter-gate:short-shot-gesture

### F-015 Long-form Studio / LV-06a clip failed pace gate; host face hidden in tall clips
- Incident ID: F-015
- Timestamp: 2026-12-19 21:07
- Date: 2026-12-19 21:07
- Department: Long-form Studio
- Agent/Service: long clip pipeline
- Description: LV-06a clip failed pace gate; host face hidden in tall clips
- Severity: Medium
- Root cause: Neighbouring shots shared one green wall, so only 3 cuts counted. In 9:16 the host stands behind his table model and its back wall hides his face.
- Repair assignment: not recorded
- Repair procedure: Clip-only shot lists from _pipeline\clip_shots.py; 503 frames rendered again
- Verification result: LV-06a 12 of 12 checks, 12.4 cuts a minute, frames viewed
- Prevention: Run _pipeline\clip_cut_check.py before rendering a clip; host alone (set None) in clips
- Status: Verified
- Signature: long-clip:pace-and-hidden-host
