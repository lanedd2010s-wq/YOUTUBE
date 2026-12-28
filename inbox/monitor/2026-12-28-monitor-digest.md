---
source: cloud
agent: daily-monitor-digest
created: 2026-12-28T13:40:00Z
---
# Monitor digest, 2026-12-28

**The state snapshot is stale and unchanged for 8 days** (section 2). Every figure below comes from `context/jios-summary.md` ("Local state generated: 2026-12-20T19:57:41 (schema 3). Snapshot, may be stale"). `queue/` holds only `.gitkeep`, so it is empty. No web research done. Labels: verified = read directly in a repo file; uncertain = my inference. Items a to j repeat the 12-27 digest because `context/` has no newer export (file dates in `context/` are all Dec 27 checkout dates).

## 1. Needs a decision or fix
a. **F-014 still open**, `context/failure-registry.md`: "F-014 Technical Infrastructure / JIOS server not answering on 8765 after restart", "Status: Open". `context/jios-summary.md`: "F-014 ... [Open] 2026-12-19 18:42". About 9 days open. Current state unknown (uncertain).
b. **Integrity warnings, 6**, `context/jios-summary.md`: "integrity_errors: 6"; "VP-0021 / VP-0023 / VP-0024 / VP-0025 / VP-0028 / VP-0029: records gap: preview marked sent/approved but preview_file is missing".
c. **Health warning**: "health_warn: 1". No text given (not found).
d. **Open or blocked research**: "R-20261218-01 [open] Pipeline visual defect fixes, character construction, lighting"; "R-20261219-05 [open] What topics do the top animation channels cover that we do not?"; "R-20261218-20 [blocked] Niche topic scan #2 (refill idea pool)".
e. **Running tasks that look stale**: "R-20261219-03 [running] ... finish the VP-0024 scenes" and "R-20261219-04 [running] ... finish the VP-0025 and VP-0026 scenes", while the summary says "jobs_running: 0" and "active: 0". VP-0024 and VP-0025 are already in `context/published-videos.md`. Uncertain whether anything runs.
f. **Stopped tasks (10)**: seven Break Cars items (Roblox is retired per `context/youtube-hq.md`: "Roblox work is retired"), plus R-20261218-05, -07 and -08.
g. **Foreman stoppage**, `context/failure-registry.md`: "every `vibe-production-foreman` run since 2026-12-19 02:14 UTC started in ask-first permission mode ... Seven runs affected." "Fix (owner only): set the task's permission mode to Auto". Not recorded as done.
h. **Published count mismatch**: summary "published: 25"; `context/published-videos.md` lists 22 rows (VP-0016, -0019, -0022 absent).
i. **Improvement backlog** (`context/improvement-backlog.md`): 13 items, all Result "not measured"; "IMP-013 ... Open (needs owner credentials)". No analytics, so no fix can be verified.
j. **Registry gap**: F-009 to F-013 are absent from `context/failure-registry.md` (may exist only locally; uncertain).

## 2. Staleness
Generated 2026-12-20T19:57:41 (timezone not stated). This run is 2026-12-28T13:40Z, about 186 h (7.7 days) later, far over the 36-hour limit. **The local PC may be off or not syncing**, and all figures are a snapshot. This is the 9th daily digest flagging it.

## 3. Cloud results waiting (last 3 days)
- `inbox/research/2026-12-28-research-sweep.md`: four topics: Tay Bridge (28 Dec 1879), Messina earthquake (28 Dec 1908), Endurance wreck found 2022, SS Baychimo. Platform notes marked uncertain (YouTube Partner Program changes from Feb 2027, not confirmed on an official page). Tay Bridge overlaps the Ashtabula idea (pick one).
- `inbox/research/2026-12-27-research-sweep.md`, `2026-12-26-research-sweep.md`, `2026-12-25-research-sweep.md`.
- `inbox/monitor/2026-12-27-monitor-digest.md`, `2026-12-26-monitor-digest.md`, `2026-12-25-monitor-digest.md`.
- Outside the window: `inbox/improvement/2026-12-21-weekly-improver.md`; no newer improver report found. `inbox/reports/` is empty; newest public channel check is `inbox/monitor/2026-12-19-public-channel-check.md`.
Whether the local side reviewed any of these is not recorded.

## 4. Suggested next actions for Jarvis
1. Check the local PC is on and syncing `context/`; snapshot is about 186 h old. Evidence: section 2.
2. Choose from date-bound topics before they pass: Tay Bridge and Messina (28 Dec, today), Feynman and Ashtabula (29 Dec), Edison (31 Dec), or evergreen Endurance. Evidence: section 3.
3. Run the F-014 repair and record the root cause. Evidence: 1a.
4. Reconcile records: the preview_file gaps, published count (22 listed vs 25), and close or relabel R-20261219-03/-04. Evidence: 1b, 1e, 1h.
5. Confirm the foreman task is in Auto mode, name the health warning, and decide on IMP-013 (owner credentials). Evidence: 1g, 1c, 1i.
