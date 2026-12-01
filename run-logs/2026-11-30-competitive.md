# rancho-competitive-weekly — 2026-11-30 (published 2026-12-01)

## Method
Harness `WebSearch`, extended mode, for every SERP read. Brand canary (`Rancho Moonrise Manor Texas`) passed first: `ranchomoonrise.com` blog and `/contact/` at #8–9 of 9. Direct page reads by browser-header `curl` (ResortPass ×2, Lucky Arrow home/stay/events, Serana, 7744, Wed Society ×2, Hipcamp, Glamping Hub returned 200 with text; The Knot, Yodel, WeddingWire 403; Lucky Arrow `/corporate` 200 with no text; Camp Lucy timed out). Worked from worktree `../rancho-moonrise-intel-20261130` off `origin/main`.

## Timing
Research finished about 06:50 CT on 11/30. A built-in-browser render of Lucky Arrow's `/corporate` page then hung until 12/1 ~10:10 CT, the same failure as 11/23. Report and card are dated by research day. That page is now a logged blocker and should not be rendered in the browser again.

## Re-verify lines
[2026-11-30 06:25] re-verify brand-canary — still_true — live=#8-9 of 9 prior=#8-9 of 10
[2026-11-30 06:25] re-verify brand-answer-dirty — resolved — live=clean (1 read) prior=dirty
[2026-11-30 06:45] re-verify knot-banned-copy — still_true — live=Knot-restricted query returns the sentence (10th) prior=9th; exact-phrase query returned no Knot result
[2026-11-30 06:48] re-verify wedsociety-carrier-404 — still_true — live=404 prior=404
[2026-11-30 06:48] re-verify wedsociety-vendor-stub — still_true — live=empty; lodging article datePublished 2026-11-20, 0 mentions prior=empty
[2026-11-30 06:40] re-verify yodel-paraphrase — still_true — live=50 guests + 34 acres prior=same
[2026-11-30 06:45] re-verify weddingwire-carrier — stale-unconfirmed — live=listing URL under category title, 403 prior=same
[2026-11-30 06:40] re-verify hotels-com-clean — still_true — live=clean (10th) prior=9th
[2026-11-30 06:47] re-verify resortpass-rancho — still_true — live=$20/$15 9.4/57 prior=same
[2026-11-30 06:47] re-verify resortpass-lucky-arrow — partial — live=$35/$75/$175, day room $75, 9.2/224 prior=day room $90
[2026-11-30 06:47] re-verify lucky-arrow-identity — still_true — live=41 rooms, 200, 35 min, 4.9/96 prior=same (per-type table not re-parsed)
[2026-11-30 06:48] re-verify lucky-arrow-corporate-pricing — stale — live=unreadable (3rd failure; blocker logged) prior=STALE:2026-10-16
[2026-11-30 06:48] re-verify serana-no-price — still_true — live=flat package, up to 9 (8th) prior=7th
[2026-11-30 06:48] re-verify 7744-ranch — still_true — live=100/10 vs 18/20 min prior=same
[2026-11-30 06:35] re-verify camp-lucy-absent-head-term — still_true — live=absent (4th) prior=absent
[2026-11-30 06:35] re-verify corporate-head-term-2-urls — still_true — live=#7,#8 prior=#8,#9
[2026-11-30 06:30] re-verify corporate-venue-kw-landing-7 — resolved — live=absent prior=landing #7
[2026-11-30 06:35] re-verify corporate-ranch-variant-2-urls — resolved — live=4 URLs (#3,#4,#5,#7) prior=2 URLs
[2026-11-30 06:25] re-verify baseline-glamping-near-austin-tx-absent — resolved — live=guide #6 prior=absent
[2026-11-30 06:30] re-verify baseline-pool-day-pass — resolved — live=absent prior=blog #6
[2026-11-30 06:35] re-verify glamping-weekend-getaway-2-urls — still_true — live=#2,#6 prior=#2,#7
[2026-11-30 06:35] re-verify weekend-getaway-glamping — still_true — live=#3,#5,#7 prior=#3,#6
[2026-11-30 06:35] re-verify safari-tent-accommodations — still_true — live=#3 + guide #5 (3rd) prior=#3
[2026-11-30 06:30] re-verify things-to-do-manor — still_true — live=#7 (3rd) prior=#7
[2026-11-30 06:35] re-verify wedding-200-3-urls — still_true — live=#5,#8,#9 prior=same
[2026-11-30 06:48] re-verify hipcamp-curated-positions — resolved — live=LA #9, 3232 #19, Rancho absent (17th) prior=LA #9, 3232 #18
[2026-11-30 06:45] re-verify glamping-hub-absent — still_true — live=absent (search + Travis County page) prior=absent

## Baseline
5/10: #1 glamping guide #6, #2 `/weddings/` #7, #6 Manor blog #7, #7 bachelorette blog #8, #10 wedding-venues blog #7. Absent: #3, #4 (new), #5, #8, #9.

## Not done
- Lucky Arrow corporate pricing: unreadable three times. Logged in `tasks/seo-aeo/BLOCKERS.md`; re-test 2026-12-28 by `curl` only.
- Lucky Arrow stay-page inventory table: not re-parsed this run (homepage total of 41 confirmed).
- Competitor GBP: no live path.
- client-ops mirror: pushed, not deploying (Node 20.x).
