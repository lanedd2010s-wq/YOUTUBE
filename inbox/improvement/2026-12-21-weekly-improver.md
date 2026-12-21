---
source: cloud
agent: weekly-improver-report
created: 2026-12-21T14:10:00Z
---
# Weekly improver report, 2026-12-21

Basis: repo files only (`context/improvement-backlog.md`, `context/published-videos.md`, `context/creative-intelligence/*`, monitor files of 12-19 to 12-21). No public page was read: www.youtube.com returned proxy HTTP 403 again today (access 2026-12-21, one attempt). No view counts, titles on pages, or competitor videos were seen, so nothing below is a measured result. Labels: verified = read directly in a repo file; assumption = my reasoning, untested.

## 1. Backlog status (13 items, backlog updated 2026-12-18, all Result "not measured")
| ID | Suggestion | Reason |
|---|---|---|
| IMP-001 brows angry | keep | Status "Needs evidence"; no per-frame note yet. Ask for 3 stills from VP-0013 0:19 (verified in backlog). |
| IMP-002 goggles detach | raise priority | "In progress" but the "missing" report has no frame; a goggles-present gate is cheap and applies to every mascot shot (verified: backlog). |
| IMP-003 skin colour | keep | Open; low cost to add a sheet value. |
| IMP-004 face too small | raise priority | Open; pairs with IMP-006 and is a pure framing rule (waist-up). |
| IMP-005 night brightness | keep | Needs a full render, not a 4 s test. |
| IMP-006 captions over face | keep | In progress, repeated across 5+ videos (verified). |
| IMP-007 stale captions | keep | In progress; failure F-006. |
| IMP-008 source tags | retire once the on-screen check passes | Owner rule already says none by default; remaining work is one QA check. Backlog owner decides. |
| IMP-009 costume drift | keep | Partial; passes on a 4 s test only. |
| IMP-010 pixelated whips | keep | Partial. |
| IMP-011 eyes hidden | keep | Partial (117/117 on a 4 s test only). |
| IMP-012 cut cadence | keep | Open; see idea 3 below. |
| IMP-013 no analytics | raise priority | Every other fix is unverifiable without it. Monitor digests show no readings for 3 days (verified: 12-19 channel check, 12-21 digest). |

## 2. New improvement ideas
1. **First-frame question in text and image.** Put the impossible question as large on-screen text over the very first frame, matching the mascot's spoken line. Basis: CI-H01 (level D, owner verdict on VP-0003) says the hook is the mascot asking the impossible question in the first 2 s. Evidence: `context/creative-intelligence/Creative Intelligence Database.md`. Label: assumption (the text overlay itself is untested).
2. **Numbers in the title and first line.** Prefer a concrete number in the title and hook (e.g. the "12 km", "38 minutes" style already used). Evidence: CI-H03 is only a hypothesis (VP-0003 144 vs VP-0004 3 views, confounded). Label: assumption. Test it deliberately as the one H-level experiment.
3. **One long reveal shot, others short.** Hold the payoff shot about 3 s and keep the rest 1.6-2.4 s, with a tiny audio sting on the reveal. Evidence: IMP-012 proposal in the backlog. Label: assumption.
4. **Loop the ending.** Close with the hook line echoed so the video loops. Evidence: CI-H02 (level C; VP-0001 average view duration 2:04 on a 62 s video, early 11 h read, owner-logged). Label: uncertain, since one video and an early read.
5. **Caption safe-zone preview.** Render one still per shot with the caption and the face box drawn before the full render, so IMP-004 and IMP-006 are caught early. Evidence: IMP-004, IMP-006, F-003 in the backlog and registry. Label: verified problem, assumption on the fix.
6. **Packaging in words.** Thumbnail concept: the scientist's face large, looking at one oddly shaped object tied to the claim, with at most 3 words of text. Title: a plain statement of the surprise, as in "The Army Bombed a Lava Flow in 1935". Evidence: published titles in `context/published-videos.md`. Label: assumption.

## 3. What public numbers suggest
Nothing. The only public-check file (`inbox/monitor/2026-12-19-public-channel-check.md`) says "no readings possible"; no 12-20 or 12-21 file exists. The one logged comparison (VP-0003 144 vs VP-0004 3 views) is one pair, same day, confounded by publish time; the sample is far too small to conclude anything. Not found: any public view count.

## 4. Handoff, in order
1. **Fix measurement first (IMP-013 plus allow www.youtube.com for the cloud check).** Without views, none of the rest can be verified.
2. **Framing and caption rules together (IMP-004, IMP-006, idea 5):** waist-up shots, face box check, caption preview stills.
3. **Hook text on frame one (idea 1) as the single deliberate experiment,** with the CI-H02 loop ending kept as is. Read it back at 48 h and 7 d.

Side note for the local team: integrity warnings rose 2, 4, 6 over three digests and F-014 is still open (verified: 12-21 digest); both affect trust in the data above.
