---
source: cloud
agent: weekly-improver-report
created: 2026-12-28T14:15:00Z
---
# Weekly improver report, 2026-12-28

Basis: repo files only (`context/improvement-backlog.md`, `context/published-videos.md`, `context/creative-intelligence/*`, `context/standing-orders.md`, monitor files 12-19 to 12-28, last report `inbox/improvement/2026-12-21-weekly-improver.md`). No public page was read: www.youtube.com was refused by the proxy (HTTP 403, one attempt, access 2026-12-28). No view counts or competitor videos were seen. Labels: verified = read directly in a repo file; assumption = my reasoning, untested.

## 1. Backlog status (13 items; backlog file still says `updated: 2026-12-18`, all Result "not measured")
| ID | Suggestion | Reason |
|---|---|---|
| IMP-001 brows | keep | "Needs evidence"; still no per-frame note. Request 3 stills from VP-0013 0:19. |
| IMP-002 goggles | raise priority | "In progress"; cheap goggles-present gate covers every mascot shot. |
| IMP-003 skin colour | keep | Open; add a sheet value. |
| IMP-004 small face | raise priority | Open; pure framing rule (waist-up). |
| IMP-005 night brightness | keep | Needs a full render, not a 4 s test. |
| IMP-006 captions over face | keep | In progress; repeated across 5+ videos. |
| IMP-007 stale captions | keep | In progress; F-006. |
| IMP-008 source tags | retire when one QA check passes | Owner rule already says none by default. Backlog owner decides. |
| IMP-009 costume drift | keep | Partial; gates passed on a 4 s test only. |
| IMP-010 pixelated whips | keep | Partial. |
| IMP-011 eyes hidden | keep | Partial (117/117 on a 4 s test only). |
| IMP-012 cut cadence | keep | Open; see idea 3. |
| IMP-013 no analytics | raise priority (unchanged from 12-21) | Still blocks all verification; now 9 days with no public reading (12-28 digest). |

Verified from backlog and monitor files. Staleness note: the local snapshot is about 8 days old (12-28 digest), so statuses may have changed locally.

## 2. New improvement ideas
1. **Text on frame one.** Show the impossible question as large on-screen text on the first frame, matching the spoken line. Basis: CI-H01 (level D, owner verdict on VP-0003). Evidence: `context/creative-intelligence/Creative Intelligence Database.md`. Label: assumption (overlay untested).
2. **One payoff object, held.** Build every beat toward one visible object and hold it about 3 s with a short audio sting. Basis: CI-S03 (H) and CI-P02 (D, owner note "rushed"), IMP-012. Label: assumption.
3. **Shot-length map.** Cut every 1.6-2.4 s, longest shot is the reveal. The CI-P01 note says VP-0004 had 8.9 cuts/min against a 18-35 benchmark (verified in database). Label: verified problem, assumption on the fix.
4. **Loop the ending.** Echo the hook line at the close. CI-H02 (C): VP-0001 average view duration 2:04 on a 62 s video, 11 h read. Label: uncertain (one video, early read).
5. **Caption and face preview stills.** One still per shot with caption box and face box drawn before the full render. Evidence: IMP-004, IMP-006, F-003. Label: verified problem, assumption on the fix.
6. **Packaging in words.** Title as a plain statement of the surprise with a concrete number, as in the published titles "The Deepest Hole Ever Dug and Why It Stopped at 12 km" and "Jump Through the Earth in 38 Minutes" (`context/published-videos.md` / 12-19 channel check). Thumbnail concept: the scientist's face large beside one odd object tied to the claim, at most 3 words. Basis: CI-H03 (H only). Label: assumption.

## 3. What public numbers suggest
Nothing can be concluded. No public view count exists in any monitor file: the only public check (`inbox/monitor/2026-12-19-public-channel-check.md`) says "no readings possible", and no later check exists. The one logged comparison (VP-0003 144 vs VP-0004 3 views, CI-H03) is a single pair, same day, confounded by publish time. Sample far too small. Not found: any other public number.

## 4. Handoff, in order
1. **Fix measurement (IMP-013 plus allow www.youtube.com for the cloud check).** This is the second week it ranks first; without views nothing can be verified.
2. **Framing and caption rules together (IMP-004, IMP-006, idea 5):** waist-up shots, face box check, preview stills.
3. **Frame-one hook text (idea 1) as the single deliberate experiment,** keep the CI-H02 loop ending unchanged, and read it back at 48 h and 7 d.

Side note for the local team: F-014 (JIOS server on 8765) has been open about 9 days and integrity warnings sit at 6 (verified: 12-28 digest); both affect trust in the data above.
