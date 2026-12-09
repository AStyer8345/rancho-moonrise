# Strengthener Queue — rancho-content-weekly

Tracks which pages have been touched and which are queued. One page per run.
Priority: broken/placeholder assets first, then highest-impression landing pages.

---

## Queue (landing pages only — not blog posts)

| Page | Last Touch | Status |
|------|-----------|--------|
| `weddings.html` | 2026-04-22 | BLOCKED — no approved wedding testimonial (author block now unblocked) |
| `accommodations.html` | **2026-07-22** | ✅ **STRENGTHENED** — 3 of 4 elements shipped (photos, author block, local detail). Testimonial still NEEDS ADAM. |
| `host-your-event.html` | **2026-08-19** | ✅ **STRENGTHENED** — 3 of 4 elements shipped (photos, author block, local detail). Testimonial still NEEDS ADAM. |
| `events.html` | **2026-09-04** | ✅ **STRENGTHENED** — 3 of 4 elements shipped (photos, author block, local detail). Testimonial still NEEDS ADAM (T-001 doesn't serve this page type anyway). |
| `pool-day-pass-austin.html` | **2026-09-09** | ✅ **STRENGTHENED** — 3 of 4 elements (existing real photos verified, author block, local detail). Testimonial still NEEDS ADAM (page not in T-001's coverage anyway). |
| `glamping-near-austin-texas.html` | **2026-10-01** | ✅ **STRENGTHENED**: 3 of 4 elements (photos, author block, local detail). Testimonial still NEEDS ADAM (glamping is a listed coverage gap; T-001 doesn't serve it). |
| `bachelorette-party-austin-texas.html` | **2026-10-16** | ✅ **STRENGTHENED**: 3 of 4 elements (photos, author block, local detail). Testimonial still NEEDS ADAM (bachelorette is a listed coverage gap). |
| `ranch-wedding-texas.html` | **2026-11-18** | ✅ **STRENGTHENED**: 3 of 4 elements (photos, author block, local detail). Testimonial still NEEDS ADAM (weddings are the top coverage gap). |
| `wedding-venues-near-austin.html` | **2026-11-25** | ✅ **STRENGTHENED**: 3 of 4 elements (photos, author block, local detail). Testimonial still NEEDS ADAM (weddings are the top coverage gap). |
| `corporate-retreat-near-austin.html` | **2026-12-02** | ✅ **STRENGTHENED**: 3 of 4 elements (photos, author block, local detail). Testimonial still NEEDS ADAM (T-001 is written for this page and is still unapproved). |
| `safari-tents-near-austin.html` | **2026-12-09** | ✅ **STRENGTHENED**: 3 of 4 elements (photos, author block, local detail). Testimonial still NEEDS ADAM (no tent/accommodation quote on file). |
| `things-to-do-near-austin-with-kids.html` | — | Pending |
| `weekend-getaways-near-austin.html` | — | Pending |

---

## Run Log

### 2026-04-22 — weddings.html — BLOCKED (hard stops hit)

**Attempted:** weddings.html (priority 1 — listed as gallery placeholder in task file)

**Finding:** Gallery placeholder is RESOLVED. The 2026-04-21 Galleries admin build seeded 17 real photo tiles into Supabase (`rancho_photos` table, section=`weddings`) and hydrated the lightbox gallery non-blocking. No placeholder state remains.

**Hard stops hit (2 of 2 required items blocked):**

1. **No approved testimonials list exists.** The review report at `brand/review-reports/2026-04-09-review-report.md` contains review snippets from The Knot and other platforms, but they have no verified event dates and are not on an approved testimonials list. Cannot place a real guest testimonial on the wedding page without one. → **NEEDS ADAM**

2. **Author byline decision (Adam vs Ashley) not settled in GOALS.md.** GOALS.md (week of April 20) has no mention of content author byline for website pages. Cannot add a named author block without this decision. → **NEEDS ADAM**

**Result:** No changes to weddings.html. Page is not edited this run.

**Next run:** `accommodations.html` — low-res thumbnail blocker is a data issue (requires Ashley re-upload), but other strengthening items (local detail, copy depth) can proceed if testimonials and author block blockers are resolved.

---

### 2026-04-29 — accommodations.html — BLOCKED (second consecutive blocked run)

**Attempted:** accommodations.html (priority 2 — low-res thumbnails noted but workable).

**Re-verified blockers from 2026-04-22:**

1. **Testimonials list still does not exist.** No `brand/approved-testimonials.md`. `brand/review-aggregate.json` (RUN_012, 2026-04-28) confirms Google count remains stale-snippet-only (175 unverified vs. 127 verified Apr 9 baseline); no curation of individual quotes to event dates has happened. → Still NEEDS ADAM.

2. **Author byline decision still not in GOALS.md.** GOALS.md (week of April 20, last updated 2026-04-20) has no "Settled Decisions" entry and no mention of Adam/Ashley/Team byline. → Still NEEDS ADAM.

**Pattern:** Per the rancho-content-weekly task spec, each pass MUST include at least 3 of (photos, author block, testimonial, local detail). With items 2 and 3 blocked, only 2 are achievable — task spec cannot be satisfied. Two of the four item types are gated entirely on Adam, and they have not moved in 7 days.

**Recommendation to Adam:** Either (a) settle both decisions this week — both are <30 minutes of work — or (b) pause this scheduled task in `GOALS.md` → "Paused Workstreams" until the prerequisites are in place. Running the task weekly while it's structurally blocked produces noise without progress.

**Result:** No changes to accommodations.html or any other landing page. Queue remains as-is.

**Next run:** Same priority order — re-attempt accommodations.html if blockers resolve. Otherwise this entry becomes run 3 of the same NEEDS ADAM.

---

### 2026-05-06 — accommodations.html — BLOCKED (third consecutive blocked run)

**Attempted:** accommodations.html (priority 2, holdover from run 2).

**Re-verified blockers (per `feedback_stale_flags.md` — required before re-surfacing):**

1. **Testimonials list still does not exist.** `find /Users/adamstyer/Documents/rancho-moonrise/brand -name "*testimonial*" -o -name "*approved*"` returns zero results. No `brand/approved-testimonials.md`. Latest `brand/review-aggregate.json` (RUN_020, 2026-05-06) confirms Google snippet is at 126 @ 4.9★ for the fifth consecutive run — still no curation of individual quotes to verified event dates. → Still NEEDS ADAM.

2. **Author byline decision still not in GOALS.md.** GOALS.md (week of April 20, last updated 2026-04-20 — same week as run 2) has no "Settled Decisions" section and no Adam/Ashley/team byline mention. The week marker has not advanced for 16 days. → Still NEEDS ADAM.

**16-day pattern:** Three runs (4/22, 4/29, 5/06), zero website edits produced. Both prereqs are <30 minutes of Adam time. The task is structurally non-productive until one of two things happens:
  - (a) Adam creates `brand/approved-testimonials.md` AND adds a Settled Decisions section to GOALS.md with the byline pick, OR
  - (b) Adam pauses `rancho-content-weekly` in GOALS.md → "Paused Workstreams" so this slot stops firing weekly with no output.

**Recommendation tightened to single ask (not A/B menu):** Adam, pick (a) or (b) by next Monday's GOALS.md update (2026-05-11). If neither is done by 5/11, run 4 will be the same blocked entry.

**Result:** No changes to any landing page. No HTML edits. No commits to site/. Queue unchanged.

**Next run:** 2026-05-13. If still blocked, the next run will recommend pausing the task by default rather than running again.

---

### 2026-05-13 — accommodations.html — BLOCKED (fourth consecutive blocked run — escalating to pause request)

**Attempted:** accommodations.html (priority 2, fourth consecutive holdover).

**Re-verified blockers (per `feedback_stale_flags.md` — required before re-surfacing a flag for the 4th time):**

1. **Testimonials list still does not exist.** `find /Users/adamstyer/Documents/rancho-moonrise/brand -name "*testimonial*" -o -name "*approved*"` returns zero results. No `brand/approved-testimonials.md`. → Still NEEDS ADAM.
2. **Author byline decision still not in GOALS.md.** `grep -i "byline\|author\|adam.*ashley\|settled decision" /Users/adamstyer/Documents/GOALS.md` returns no matches. GOALS.md (week of April 20) still has no Settled Decisions section. The week marker has not advanced for 23 days. → Still NEEDS ADAM.

**21-day pattern:** Four runs (4/22, 4/29, 5/06, 5/13), zero website edits produced. Both prereqs are <30 minutes of Adam time. Per the 5/06 entry's commitment ("If neither is done by 5/11, run 4 will be the same blocked entry") and tightened recommendation ("the next run will recommend pausing the task by default rather than running again"), this run is making that recommendation directly.

**Single ask to Adam (no menu, no negotiation):** Add `rancho-content-weekly` to `GOALS.md` → "Paused Workstreams" until either `brand/approved-testimonials.md` exists or a Settled Decisions section in GOALS.md picks the byline. The scheduled task is firing weekly and producing only this same blocked log entry — that's noise, not progress. Pausing is reversible the moment the prereqs land.

**Result:** No changes to any landing page. No HTML edits. No commits to `site/`. Queue unchanged.

**If Adam wants to unblock instead of pause:** the two artifacts needed are (a) `brand/approved-testimonials.md` with at least one quote per page-type tied to a real event date (wedding, corporate, glamping), and (b) one line in GOALS.md under a `## Settled Decisions` heading: `Author byline: Adam` (or Ashley, or team). Total time: ~25 minutes if testimonials are pulled from existing HoneyBook/Google review exports.

**Next run:** 2026-05-20. If `rancho-content-weekly` is still firing and still blocked, that entry will be a one-liner pointer back to this one rather than a fifth re-litigation.

---

### 2026-06-03 — BLOCKED (run 5; one-liner per 5/13 commitment)

Two hard stops re-verified still true (`find brand -name "*testimonial*" -o -name "*approved*"` = 0 hits; `grep -i "byline\|settled decision\|author.*adam\|author.*ashley" GOALS.md` = 0 hits). Plus GOALS.md week of 5/18 now says "No Rancho Moonrise active work — paused (cruise control only if Ashley moves)" — the broader pause signal is also live alongside the task-specific blockers. Today is the 5th structurally-blocked content-weekly run (4/22, 4/29, 5/06, 5/13, 6/03) and the **10th overall Rancho scheduled-task firing against the cruise-control gate** (this is the 2nd content-weekly firing since the GOALS pause; the 5/27 firing exited via the gate without appending here). 42-day blocker pattern (4/22 → 6/03). No edits to any landing page. See 5/13 entry for the single-ask pause request to Adam — now also surfaced as TODO.md NEEDS ADAM #0 with daily firing-count drift. Next run: 2026-06-10.

---

### 2026-06-10 — BLOCKED (run 6; one-liner per 5/13 commitment)

Both hard stops re-verified live still true (`find brand -iname "*testimonial*" -o -iname "*approved*"` = 0 hits; `grep -i "byline\|author.*adam\|author.*ashley\|settled decision" GOALS.md` = exit 1, 0 matches). GOALS.md (still week of 5/18, last updated 6/6 — the 6/6 freeze-lift was styermortgage.com only) keeps "No Rancho Moonrise active work — paused (cruise control only if Ashley moves)." 6th structurally-blocked content-weekly run (4/22, 4/29, 5/06, 5/13, 6/03, 6/10); 49-day blocker pattern. No landing-page edits. The single-ask pause request lives in the 5/13 entry and TODO.md NEEDS ADAM #0 — not re-litigated here. Next run: 2026-06-17.

---

### 2026-06-17 — BLOCKED (run 7; one-liner per 5/13 commitment)

Both hard stops re-verified live still true (`find brand -iname "*testimonial*" -o -iname "*approved*"` = 0 hits; `grep -in "byline\|settled decision\|author.*adam\|author.*ashley" GOALS.md` = exit 1, 0 matches). GOALS.md still week of 5/18 — "No Rancho Moonrise active work — paused (cruise control only if Ashley moves)." 7th structurally-blocked content-weekly run (4/22, 4/29, 5/06, 5/13, 6/03, 6/10, 6/17); 56-day blocker pattern. No landing-page edits. Single-ask pause request lives in the 5/13 entry and TODO.md NEEDS ADAM #0 — not re-litigated here. Next run: 2026-06-24.

---

### 2026-06-24 — BLOCKED (run 8; one-liner per 5/13 commitment)

Both hard stops re-verified live still true (`find brand -iname "*testimonial*" -o -iname "*approved*"` = 0 hits; `grep -iE "byline|author.*(adam|ashley)|settled decision" GOALS.md` = 0 matches). GOALS.md still week of 5/18 — "No Rancho Moonrise active work — paused (cruise control only if Ashley moves)." 8th structurally-blocked content-weekly run (4/22, 4/29, 5/06, 5/13, 6/03, 6/10, 6/17, 6/24); 63-day blocker pattern. A compliant strengthening pass needs ≥3 of 4 elements; author-block and testimonial are hard-blocked and the photo element is NEEDS ADAM (low-res/placeholder) — only "local detail" remains, which alone fails the ≥3 bar. No landing-page edits. Single-ask pause request lives in the 5/13 entry and TODO.md NEEDS ADAM #0 — not re-litigated here. Next run: 2026-07-01.

---

### 2026-07-15 — BLOCKED (run 9; one-liner per 5/13 commitment)

Both hard stops re-verified live still true (`find brand site -iname "*testimonial*" -o -iname "*approved*"` = 0 hits; `grep -in "byline|settled decision|author.*adam|author.*ashley" GOALS.md` = 0 matches). GOALS.md still week of 5/18 (last updated 7/02 — a LoanOS-only edit; the Rancho line "No Rancho Moonrise active work — paused (cruise control only if Ashley moves)" is unchanged). 9th structurally-blocked content-weekly run (4/22, 4/29, 5/06, 5/13, 6/03, 6/10, 6/17, 6/24, 7/15); 84-day blocker pattern. No landing-page edits. Single-ask pause request lives in the 5/13 entry and TODO.md NEEDS ADAM #0 — not re-litigated here. Committed queue file only by explicit path; pre-existing prior-session changes + concurrent-writer artifacts intentionally NOT staged. Next run: 2026-07-22.

---

### 2026-07-22 — accommodations.html — ✅ SHIPPED (run 10; 10-run block broken, first strengthening pass in 91 days)

**Gate re-checked live, not inherited from CONTEXT.md** (per the standing correction logged by rancho-site-daily this morning — re-read GOALS.md from disk each run):

1. **Author byline — RESOLVED.** GOALS.md now has a `## Settled Decisions` section: *"Rancho Moonrise author byline: Ashley … Byline form: `Ashley · Rancho Moonrise`. Settled 2026-07-15. This clears the `rancho-content-weekly` author-block hard stop."* GOALS.md also moved `rancho-content-weekly` into **Keep running** ("unpaused 2026-07-15 — byline settled, testimonials sourcing underway"). Runs 1–9 read a GOALS.md that predated this.
2. **Testimonial — STILL BLOCKED.** `brand/approved-testimonials.md` now exists (created 2026-07-15) — real progress — but its only candidate, **T-001 Cassie Butterfield (Google 5★)**, is `STATUS: UNAPPROVED — awaiting Adam` with `EVENT DATE: UNKNOWN`. The file's own hard rule allows pulling only `APPROVED` entries. Separately, T-001 is corporate-retreat content and its own note says it "does NOT serve wedding, accommodation, or glamping pages" — so even once approved it will not serve this page. The file's Coverage-gaps table lists Accommodations/glamping as **"No — Hipcamp shows 0 reviews. Nothing on file."**

**Why this run shipped anyway (the ≥3 rule):** the task spec requires *at least 3 of 4* elements. Runs 1–9 correctly refused because author-block AND testimonial AND photos were all blocked, leaving only 1. With the byline settled and real unused photos available, this run had photos + author + local detail = 3. Bar met.

**Page picked:** `accommodations.html` — held the #2 queue slot since 4/29 and was the standing holdover.

**Shipped (1 file):**
- **3 real photos, each verified by opening the file** — no stock, no AI, and no alt text written from a filename. Two replaced *duplicate* images (the page was rendering `accom-safari-tent`, `accom-group-aerial` and `accom-cabin-exterior` twice each): Pet Friendly → `lodge-window-view` (black ranch dog at the Lodge window, straw hat and cowhide stool beside her); WiFi → `lodge-dining-area` (long reclaimed-wood table, leather sling chairs). Third: `accom-outdoor-bath` newly placed in a real content section.
- **Named author block** — `Ashley · Rancho Moonrise` + role line + review date. **First visible author block on the site** (no page had one; no CSS class existed — used the page's inline-style convention). Matching `author` Person added to `WebPage` JSON-LD with `dateModified: 2026-07-22`.
- **Local detail** — killed the generic *"clean, well-maintained bathhouse"* (3 occurrences; copyable by any Texas venue) and replaced it with the real building: corrugated metal walls, cedar plank floor, carved river-rock sink on a cedar vanity, walk-in shower — confirmed by opening `accom-outdoor-bath-1024.webp` directly. Plus Travis County active-burn-ban constraint on fire pits (already published in `faqs.html`) and donkeys at the fence line (VOICE-GUIDE-sanctioned).

**Bug fixed in passing:** `og:image`/`twitter:image` pointed at `accommodation-premium-safari.jpg` — a **342×340** thumbnail — while declaring `width 1200` / `height 630`. Repointed to `accom-safari-tent.jpg` (2049×1536) with true dimensions. **Checked all 29 other public pages — no other page has this defect.**

**Verification:** `npm run validate:site` passes; 3/3 JSON-LD blocks parse with `author.name = Ashley` and `dateModified` asserted; all 4 assets 200 + decode at real dimensions; 0 banned words; 0 emoji; `Manor` only in schema address + footer. No screenshot — preview harness reported `window.innerHeight: 0` (viewport never had height, so IntersectionObserver couldn't fire and lazy images never decoded). Confirmed a harness artifact, not a regression: every pre-existing `.fade-in` on the page behaves identically and the untouched homepage reveals normally.

**Finding for future runs — do not add photos to `[data-gallery]` blocks.** Both galleries here are Supabase-hydrated from `rancho_photos` (`ranch_tour` 12 active, `lodge` 8) and call `el.innerHTML = ''` before appending. Static tiles added there are **wiped client-side in production**. All three photos this run went to non-hydrated slots.

**Left alone deliberately:** `corral-hank-willie` and `corral-waylon-texas` — real photos in the responsive ladder with **zero references anywhere in the repo**. Strong orphaned assets, but VOICE-GUIDE lists the horse corral under "future, not yet public-ready" while it is already live on `index.html`, `weddings.html` and `host-your-event.html`. That contradiction is Adam's call, not an autonomous run's. Logged to TODO.

**Next run:** `host-your-event.html`. Note T-001 (once approved) is corporate-retreat content and suits `host-your-event.html` / `corporate-retreat-near-austin.html` — so that page could reach 4 of 4 if Adam approves it and Ashley supplies the event date.

---

### 2026-08-19 — host-your-event.html — ✅ SHIPPED (run 11; second consecutive productive run)

**Gate re-checked live, not inherited.** GOALS.md read from disk: `## Settled Decisions` still carries the Ashley byline (`Ashley · Rancho Moonrise`, settled 2026-07-15), and `rancho-content-weekly` is still under **Keep running**. Author block remains unblocked.

**Testimonial — STILL BLOCKED, re-verified rather than assumed.** `brand/approved-testimonials.md` read fresh this run: the only candidate, **T-001 Cassie Butterfield (Google 5★)**, is still `STATUS: UNAPPROVED — awaiting Adam` with `EVENT DATE: UNKNOWN`. This is the page the file's own header nominates for it ("Suggested pages: `corporate-retreat-near-austin.html`, `host-your-event.html`") — so `host-your-event.html` is exactly the page that would have hit **4 of 4** had T-001 been approved. It has now been sitting unapproved for **35 days**. Nothing else changed in the file since 2026-07-15. → **NEEDS ADAM** (still the single highest-value 2-minute unblock in this workstream).

**Page picked:** `host-your-event.html` — held the #3 queue slot and was named "next up" by the 7/22 run.

**Shipped (2 files, +49/−1 on the page, +1/−1 on the sitemap):**

- **3 real photos, each verified by opening the file** before alt text was written. All three were **orphaned assets** — present in the responsive ladder, referenced nowhere in the repo:
  - `event-fringe-pergola` → replaced a **duplicate** `venue-event-barn` on the Conferences & Luncheons card (the same image was rendering twice on this page, at the card and again in the Event Barn split). Covered cedar patio, round bistro tables, sage chairs, bench of patterned pillows, fringe garlands and string lights overhead.
  - `event-picnic-thunderbird` → new Courtyard split. Gravel courtyard, wood picnic tables, agave in the gravel, thunderbird mural with *BE HERE NOW* on the barn's black metal wall.
  - `event-outdoor-bar-disco` → new Outdoor Bar split. Corrugated-metal bar with wood counter, prickly pear in terracotta pots, branch pergola with a disco ball.
- **Named author block** — `Ashley · Rancho Moonrise` + role line + review date, matching the inline-style convention established on `accommodations.html` 7/22 (no CSS class exists for this yet; still only 2 pages carry one). Matching `author` Person added to the `WebPage` JSON-LD alongside `dateModified: 2026-08-19` — this page's `WebPage` block previously carried **neither**.
- **Local detail (two, both verifiable)** — (1) the thunderbird mural / *BE HERE NOW* / breeze-block wall / agave courtyard, read straight off the photo, not inferred; (2) **Travis County active burn ban** pausing fire-pit use, plus fires out by midnight — already published on `policies.html`, and county-specific, so a venue in Hays or Bastrop County literally cannot copy the sentence. Bar copy holds the VOICE-GUIDE line: venue-sold, per person per hour, no outside alcohol, never walk-in.

**Rejected during drafting — recorded so a future run doesn't re-reach for it:** the **9:30 PM noise curfew** looked like an ideal uncopyable planning detail (real, published on `policies.html` and `faqs.html`). It was cut because line 288 of this same page already reads "celebrations that go late" — publishing a 9:30 outdoor cutoff here would have contradicted live copy on the same screen. Which of the two is correct for *private events* (as opposed to overnight guests on a shared property) is a real question and is **NOT** resolvable autonomously → logged to TODO as a question for Ashley.

**Verification:** `npm run validate:site` passes. All 4 JSON-LD blocks parse; `WebPage.author.name = Ashley` and `dateModified = 2026-08-19` asserted by parse, not by grep. All 6 image variants (3 × 480w/1024w) exist and decode at their real dimensions. HTML tag balance checked programmatically — 0 unclosed, 0 mismatched. 0 banned filler words, 0 emoji. `Manor` appears 3× and all 3 are pre-existing postal-address contexts (schema `addressLocality`, schema FAQ answer, footer) — no location descriptor in body copy. Sitemap `lastmod` bumped 2026-05-05 → 2026-08-19.

**No screenshot — and the reason is different from 7/22's.** Dev servers cannot be started from an unattended scheduled-task run (the harness refuses: nobody is present to approve). Verification was therefore entirely static. Note for whoever runs this interactively: the three new images are **portrait** sources (1024×1366) landing in `4/3` `aspect-ratio` containers with `object-fit: cover`, so they centre-crop. The crop was reasoned through — mural and picnic tables both survive the centre band — but it has not been seen rendered.

**Left alone deliberately:** the page states **200** capacity in the AEO block and **1,000+** in the FAQ, and the `EventVenue` schema declares `maximumAttendeeCapacity: 200` while VOICE-GUIDE says "Events up to 200". That is a three-way contradiction in published copy and schema, it predates this run, and picking a number is a facts decision, not a content-strengthening one → logged to TODO.

**Next run:** `events.html`. If T-001 lands as APPROVED with an event date before then, **jump the queue back to `host-your-event.html` or `corporate-retreat-near-austin.html`** — either would reach 4 of 4 on a single short pass.

---

### 2026-09-04 — events.html — ✅ SHIPPED (run 12; third consecutive productive run)

**Gate re-checked live, not inherited.** GOALS.md read from disk: `## Settled Decisions` still carries the Ashley byline, and `rancho-content-weekly` is still under **Keep running**. Author block remains unblocked.

**Testimonial — STILL BLOCKED, re-verified.** `brand/approved-testimonials.md` read fresh: T-001 is still `STATUS: UNAPPROVED — awaiting Adam`, `EVENT DATE: UNKNOWN`, unchanged for 51 days. Moot for this specific page regardless — T-001 is corporate-retreat content and its own note says it doesn't serve wedding/accommodation/glamping pages; `events.html` (the public event calendar) isn't its target page type either. → **NEEDS ADAM**, TODO.md header re-verified and bumped.

**Page picked:** `events.html` — held the #1 queue slot, named "next up" by the 8/19 run.

**Shipped (1 file, +53/−0):**

- **3 real photos, each opened and visually verified before alt text was written.** All three were **orphaned assets** — present in the responsive ladder (480w/1024w), referenced nowhere in the repo:
  - `event-porch-yellow-umbrella` — the stone-faced Lodge porch, wood picnic table, open yellow umbrella, rocking chairs, cedar log posts, golden hour. A different building from the other two photos.
  - `event-rm-exterior-firepit` — Adirondack chairs circled around a fire pit outside the black event barn, string lights, a nearby picnic table.
  - `mural-be-here-now-night` — the hand-painted thunderbird-and-sunburst mural on the event barn's wall, lit by string lights at night.
  - New section "Where the Nights Happen" placed between the blog cross-links and the AEO block, using the existing `.features` / `.feature-card` grid class already established on `host-your-event.html` — no new CSS.
- **Named author block** — `Ashley · Rancho Moonrise` + role line + review date, matching the inline-style convention from the two prior pages (still no dedicated CSS class). Matching `author` Person added to the page's `WebPage` JSON-LD alongside `dateModified: 2026-09-04` — this page's `WebPage` block previously carried neither.
- **Local detail** — the barn's mural is hand-painted directly on the metal siding, not printed or a decal; described from the photo itself (sunburst, wingspan, wildflowers either side) without guessing at the small artist-credit text visible in-frame, which wasn't legible enough at this resolution to state as fact. Paired with a second, previously-unpublished-on-this-page detail pulled straight from `VOICE-GUIDE.md`'s Property Facts: the same barn is the Event Barn by day and the **Neon Moon Barn Lounge** by night, and that lounge is event-guest-only, never a walk-in bar — relevant precisely because this page is the one selling public, walk-up nights.

**Distinctness check against `host-your-event.html` (8/19):** that page already features the same mural in daytime (`event-picnic-thunderbird`) as part of its courtyard photo. This run's mural photo is a different file, shot at night, and used for a different reason (events-page night-energy, not courtyard-for-private-events context) — not a duplicate placement.

**Verification:** `npm run validate:site` passes. All 3 JSON-LD blocks parse; `WebPage.author.name = Ashley` and `dateModified = 2026-09-04` asserted by parse, not grep. All 6 image variants (3 × 480w/1024w) exist and decode at their real dimensions (`event-porch-yellow-umbrella` 1024×1821 portrait, `event-rm-exterior-firepit` 1024×768 — already 4:3, no crop — `mural-be-here-now-night` 1024×1366 portrait). HTML tag balance checked programmatically — 0 unclosed, 0 mismatched. 0 banned filler words (checked against the task's list), 0 emoji. `Manor` appears only in pre-existing schema/footer postal-address contexts — no new instance. Committed by explicit pathspec (`site/pages/events.html` only) — the 5 pre-existing uncommitted files from other workstreams (`api/inquiry.js`, `site/css/styles.css`, `site/js/main.js`, `site/pages/contact.html`, `site/pages/weddings.html`) were left untouched, per the standing NEEDS OWNER flag. Pushed to `origin/main` (`cdffcec`) and verified at the destination three ways: `git ls-remote` matches local HEAD, `git show origin/main:site/pages/events.html` contains the new section, and the Vercel production deployment for that commit (`dpl_3ZpFeBdnjJBW5QrSKFHCA8b4oG1p`) reached `READY` and aliased to `ranchomoonrise.com` — confirmed with a live `curl` of `/events/` returning the new section headings.

**Portrait-crop note (same caveat as 8/19):** two of the three new photos are portrait sources landing in `.feature-card`'s `aspect-ratio: 4/3` container with `object-fit: cover`, so they center-crop. The crop was reasoned through against each photo's real pixel dimensions and the subject placement holds up, but — as with the 8/19 run — no dev server could be started from this unattended run to see it rendered. Worth a human glance next time someone's on the page.

**Next run:** `pool-day-pass-austin.html`.

---

### 2026-09-09 — pool-day-pass-austin.html — ✅ SHIPPED (run 13; fourth consecutive productive run)

**Gate re-checked live, not inherited.** GOALS.md read from disk: `## Settled Decisions` still carries the Ashley byline, `rancho-content-weekly` still under **Keep running**.

**Testimonial — STILL BLOCKED, re-verified.** `brand/approved-testimonials.md` read fresh: T-001 is still `STATUS: UNAPPROVED — awaiting Adam`, unchanged for 56 days. Moot here regardless — the file's own Coverage-gaps table lists Pool day pass as **"No — only the unattributed Yelp fragment"** on file, and T-001 is corporate-retreat content that doesn't serve this page type either. → **NEEDS ADAM**, TODO.md re-verified and bumped rather than duplicated.

**Page picked:** `pool-day-pass-austin.html` — held the #5 queue slot, named "next up" by the 9/04 run. Note: this page (and most of the remaining queue) is structurally a **blog post** (`BlogPosting` schema, `/blog/` canonical), not a landing page like the three pages strengthened before it — the queue file's "landing pages only" label is a pre-existing mislabel, not something this run corrected (out of scope for a content pass).

**Photo element — verified, not churned.** Unlike the three prior pages, this one already carries a real, non-placeholder gallery: a hero image plus 6 distinct gallery photos, each with descriptive alt text, none duplicated within the page. Checked every candidate "orphaned" pool photo across the repo before deciding not to add a 7th: `venue-poolside` and `event-free-friday-pool` are real but already placed on other pages (host-your-event/index and events/index); the only genuinely unused pool asset, `brand-cup-poolside.jpg`, is a 382×510 source — too small for the responsive ladder and would reproduce the exact low-res-thumbnail problem already logged in CONTEXT.md's "Low-res source JPGs" section. Adding it would have manufactured a new instance of a known defect. Counted the existing verified-real gallery toward the photo element instead of forcing a swap that would either duplicate a photo cross-page or introduce a new low-res asset.

**Shipped (2 files, +8/−2 on the page, 1 line on the sitemap):**

- **Named author block** — `Ashley · Rancho Moonrise` + role line + review date, matching the inline-style convention from the three prior pages (still no dedicated CSS class; 4 pages now carry one). `BlogPosting` JSON-LD's `author` changed from `Organization` (the site-wide default on all 16 blog posts) to `Person` Ashley, matching the `Person`/`jobTitle`/`worksFor` shape used on the landing pages' `WebPage` schema — and `dateModified` bumped 2026-05-26 → 2026-09-09. **Scoped to this one page only**, per "zero new URLs / one page per run" — whether the other 15 `BlogPosting` pages should also move off the Organization-author default is a separate, larger decision, not made here.
- **Local detail, verified against the photo itself before writing:** opened `pool-thunderbird-empty-1024.webp` — the pool's shallow-end depth marker (`3 FT 6 IN`) is stenciled directly into the poured deck tile, bordered by a black-and-white checkerboard tile pattern tracing the sun shelf and spa steps, not a bolted-on plastic sign. Paired with two verifiable operational facts pulled from `policies.html`/`faqs.html` (published elsewhere, not yet stated on this page): the hot tub runs **on request**, not continuously, and there's **no lifeguard on duty**. None of the three facts are guessable by a competitor's generic pool-day-pass copy — they're specific to this build and this operation.

**Verification:** `npm run validate:site` passes. All 4 JSON-LD blocks (`BlogPosting`, `BreadcrumbList`, `FAQPage`, `WebPage`+`ReservePage`) parse cleanly via `json.loads` per-block, confirming `BlogPosting.author.name = Ashley` and `dateModified = 2026-09-09` by parse, not grep. 0 banned filler words, 0 emoji, and the sole `Manor` occurrence is the pre-existing footer postal address (untouched). Committed by explicit pathspec (`site/pages/pool-day-pass-austin.html` + `site/sitemap.xml` only) — a concurrent workstream had `CONTEXT.md`, `api/inquiry.js`, `brand/review-aggregate.json`, `site/admin/dashboard-state.json`, `site/css/styles.css`, `site/js/main.js`, `site/pages/contact.html`, `site/pages/safari-tents-near-austin.html`, `site/pages/weddings.html`, and two `review-monitor` task files dirty in the working tree at the time — all left untouched, none of it this run's.

**Next run:** `glamping-near-austin-texas.html`.

---

### 2026-10-01 — glamping-near-austin-texas.html — ✅ SHIPPED (run 14; fifth consecutive productive run)

**Gap noted:** no strengthener run is logged between 9/09 and today (three Wednesdays, 9/16, 9/23 and 9/30, have no entry). No cause was found in the repo. This run picks up the queue where 9/09 left it.

**Gates re-checked live:** GOALS.md `## Settled Decisions` still lists the Ashley byline, and `rancho-content-weekly` is still under Keep running. `brand/approved-testimonials.md` still has T-001 as the only candidate, `UNAPPROVED`, event date unknown. Its Coverage-gaps table lists accommodations and glamping as **"No — nothing on file"** → testimonial is **NEEDS ADAM** (TODO re-verified and bumped).

**Deploy safety checked before pushing:** the 9/24 CLI-deploy pin (`/offthegrid/` live but not in git) is **resolved**. `site/offthegrid/index.html` is now in `origin/main`, and git pushes promote again: `c39c1cf` was pushed 08:52:16 on 9/30, and the production deploy was created 08:52:22. The main checkout is **still mid-rebase** (detached at `f878a47`, "rebasing main"), so this run used a clean worktree (`rancho-moonrise-content-20261001`) cut from `origin/main` and left the main checkout alone.

**Shipped (2 files: the page plus the sitemap `lastmod`):**
- **3 real photos, each opened and checked before alt text was written.** All three were used only on `accommodations.html` before this run, and each illustrates a claim this guide already makes:
  - `accom-safari-tent-exterior`: safari tent **#13** on its raised deck, with the number marker staked in the grass.
  - `accom-cabin-dusk`: a black-framed cabin with a glass front, next to a fire-pit circle and picnic table.
  - `accom-outdoor-bath`: inside the shared bathhouse (corrugated metal walls, cedar floor, river-rock sink, walk-in shower).
  - All three are portrait 1024×1366 sources in `.feature-card` 4:3 crops, the same caveat as 8/19 and 9/04. They have not been seen rendered from a local server.
- **Named author block:** `Ashley · Rancho Moonrise`, inside the article column after the CTA. `BlogPosting.author` changed from Organization to Person (Ashley), the same shape as on pool-day-pass. `dateModified` changed 2026-05-26 → 2026-10-01.
- **Local detail (verifiable, already published in `faqs.html`/`policies.html`):** the tent-number → bathroom map. **Tents #13–#20 are ensuite; cabins and tents #1–#12 use the shared bathhouse.** It replaces the vague "some share… others have…" line and ties to photo #1, which shows tent 13's marker. The fire-pit bullet also now says fires are out by midnight and paused during an active **Travis County** burn ban.

**Verification:** `npm run validate:site` passes. All 4 JSON-LD blocks parse, and author and dateModified were confirmed by parsing, not grep. HTML tag balance is 0 unclosed and 0 mismatched. The page has 0 banned filler words and 0 emoji. All 6 image variants exist.

**Left alone deliberately (pre-existing, outside the scope of a content pass):**
- `publisher.aggregateRating.reviewCount: 125` is stale; live Google was 143 on 9/29.
- "Manor, TX" appears in body copy twice (lines 225 and 284 before this edit) as part of the street address. VOICE-GUIDE bans "Manor" as a location descriptor, but these are address contexts, so they were not touched.
- The page mentions the 9:30 PM quiet hours. That is consistent with policies; no conflict.

**Next run:** `bachelorette-party-austin-texas.html`.

---

### 2026-10-16 — bachelorette-party-austin-texas.html — ✅ SHIPPED (run 15; sixth consecutive productive run)

**Gap noted:** no entries for 10/08 or 10/15. Nothing in the repo explains it, same as the 9/16–9/30 gap. This run continues the queue from where 10/01 stopped.

**Gates re-checked live:** GOALS.md `## Settled Decisions` still names Ashley as the byline, and `rancho-content-weekly` is still under Keep running. `brand/approved-testimonials.md` hasn't changed since 2026-07-20. T-001 is still `UNAPPROVED`, and the Coverage-gaps table lists Bachelorette as "Nothing on file", so the testimonial is **NEEDS ADAM** (TODO updated, not duplicated).

**Repo state:** the main checkout is **still mid-rebase** (detached at `5160813`, with weekly-metrics commits from 9/20, 9/30 and 10/07 that never reached `origin/main`). This run used a clean worktree (`rancho-moonrise-content-20261016`) cut from `origin/main` `590db96` and did not touch the main checkout.

**Shipped (2 files: the page plus the sitemap `lastmod`):**
- **3 real photos.** I opened each one and checked it before writing alt text. Before this run, each was used on only one other page:
  - `pool-striped-umbrella-guests` (also on pool-day-pass): guests in the pool, an orange-striped umbrella, the breeze-block wall, and the barn mural.
  - `accom-safari-tent-bunks` (also on accommodations): a bunk bed plus a second bed, with a wall-mounted AC. It supports the page's "sleep the whole party on-site" line without stating a bed count.
  - `accom-campfire-evening`: **the file name is wrong.** The photo shows the front of The Lodge (limestone, cedar posts, rocking chairs, orange door). On this page its alt text describes what's actually in the photo. Everywhere else on the site it's still described as a campfire → logged to TODO as a separate fix (out of scope for one page per run).
  - The new section "Where the Weekend Actually Happens" sits after the article, using the existing `.features` / `.feature-card` grid. No new CSS. Two of the sources are portrait (1024×1536 and 1024×1366) going into 4:3 crops, the same caveat as earlier runs. Not seen rendered.
- **Named author block:** `Ashley · Rancho Moonrise` after the CTA, in the same inline-style form as glamping. `BlogPosting.author` changed from Organization to Person (Ashley). `dateModified` changed 2026-08-16 → 2026-10-16.
- **Local detail (verifiable, already published in `policies.html` / `faqs.html`):** for groups that book rooms rather than a private event, the ranch is shared with families and quiet hours begin at **9:30 PM**. Fires can burn until midnight unless there's an active **Travis County** burn ban, and firewood is sold at **The Lodge**. This is the most useful planning fact a bachelorette page can carry, and the page had left it out.
- **Two existing lines corrected so they agree with that policy:** "fire pits you can use until late" became "until midnight". The packing tip "a Bluetooth speaker is the right call" for the fire pit now applies to the pool deck in the afternoon, turned down at 9:30. The statement is limited to room bookings on purpose. Whether quiet hours apply to *private events* is still the open question logged 8/19 for Ashley, and this run doesn't answer it.

**Verification:** `npm run validate:site` passes. All 4 JSON-LD blocks parse, and author/dateModified were confirmed by parsing them. HTML tag balance: 0 unclosed, 0 mismatched. No banned filler words and no emoji. All 6 image variants exist.

**Left alone deliberately (already there, outside a content pass):** `publisher.aggregateRating.reviewCount: 125` is stale. Body copy says "a night sky that doesn't have any light pollution in it", which overstates things 20 minutes from downtown but isn't a facts-file contradiction. The FAQ copy says "on-property bar access"; that's consistent with the pool bar and The Lodge, and the Neon Moon lounge isn't mentioned.

**Next run:** `ranch-wedding-texas.html`.

---

### 2026-11-18 — ranch-wedding-texas.html — ✅ SHIPPED (run 16; seventh consecutive productive run)

**Gap noted:** no entries between 10/16 and today (four Wednesdays). Nothing in the repo explains it. This run continues the queue from where 10/16 stopped.

**Gates re-checked live:** GOALS.md `## Settled Decisions` still names Ashley as the byline, and `rancho-content-weekly` is still under Keep running. `brand/approved-testimonials.md` is unchanged: T-001 is still `UNAPPROVED`, and the Coverage-gaps table lists Weddings as "No", so the testimonial is **NEEDS ADAM** (TODO updated, not duplicated).

**Repo state:** the main checkout is still detached at `5160813` with other tasks' uncommitted work. This run used a clean worktree (`rancho-moonrise-content-20261118`) cut from `origin/main` `6b63088`. Before editing, the live `/blog/ranch-wedding-texas/` was byte-identical to `origin/main`.

**Shipped (2 files: the page plus the sitemap `lastmod`):**
- **3 real photos**, each opened and checked before alt text was written. Before this run each was used only on `weddings.html`, and this page had no body images at all:
  - `wedding-event-barn`: **the file name is wrong.** It is an outdoor long-table dinner on the grass at sunset, with a white safari tent in the distance and the barn roof at the right edge. Alt text here describes the photo. `weddings.html` still calls it the Event Barn → logged to TODO.
  - `wedding-longtable-dusk`: two long tables set in an open field, black bentwood chairs, patio heaters, and the black cabins along the tree line behind.
  - `wedding-lodge-porch-veil`: a bride and groom walking up to The Lodge porch (limestone, cedar posts, iron chandelier, orange door).
  - New section "What It Looks Like Here" after the article, using the existing `.features` / `.feature-card` grid. No new CSS. Sources are 1024×1068, 1024×1366 and 1024×1536 going into 4:3 crops. Not seen rendered.
- **Named author block:** `Ashley · Rancho Moonrise` after the CTA. `BlogPosting.author` changed from Organization to Person (Ashley). `dateModified` changed 2026-05-26 → 2026-11-18.
- **Local detail (verifiable):** (1) read off the photo: the cabins sit along the tree line behind the reception field, which backs the page's existing "wake up 100 yards from where they danced" line; (2) from the live `weddings.html` inclusions list: Bridal Suite plus a separate private safari tent for getting ready, ceremony benches and reception chairs, a day-of venue manager, and a one-hour rehearsal when no other event is booked.
- **Banned word removed:** "unforgettable" appeared in the `og:description` and the `BlogPosting` description. Both now end with the wording the page's own intro already uses.

**Verification:** `npm run validate:site` passes. All 4 JSON-LD blocks parse; author and dateModified confirmed by parsing. HTML tag balance: 0 unclosed, 0 mismatched. No banned filler words, no emoji. All 6 image variants exist.

**Left alone deliberately (already there, outside a content pass):** `publisher.aggregateRating.reviewCount: 125` is stale (live Google is 148). "in Manor, TX" appears in the AEO block and FAQ schema. Body copy says "dancing that went late" and "Venues with kitchen access (like Rancho Moonrise)"; the first runs into the open private-event quiet-hours question from 8/19, and the second is not in the facts file. Both need Ashley, not a content pass.

**Next run:** `wedding-venues-near-austin.html`.

---

### 2026-11-25 — wedding-venues-near-austin.html — ✅ SHIPPED (run 17; eighth consecutive productive run)

**Gates re-checked live:** GOALS.md `## Settled Decisions` still names Ashley as the byline, and `rancho-content-weekly` is still under Keep running. `brand/approved-testimonials.md` is unchanged: T-001 is still `UNAPPROVED`, and the Coverage-gaps table lists Weddings as "No", so the testimonial is **NEEDS ADAM** (TODO updated, not duplicated).

**Repo state:** the main checkout is still mid-rebase (detached at `5160813`) with other tasks' uncommitted work. This run used a clean worktree (`rancho-moonrise-content-20261125`) cut from `origin/main` `2fb40fe`. Before editing, the live `/blog/wedding-venues-near-austin/` was byte-identical to `origin/main`.

**Shipped (2 files: the page plus the sitemap `lastmod`):**
- **3 real photos**, each opened and checked before alt text was written. Before this run each was used only on `weddings.html` (and the corral shot on the home page), and this page had no body images:
  - `wedding-ceremony-corral`: a ceremony set at the corral. Weathered wood-stave fence with a gate at the center, pine benches either side of a grass aisle, striped woven rugs, marigolds and pampas grass in vases.
  - `wedding-wishbone-chairs`: a farm table set for dinner on the grass with wishbone chairs, and two black glass-front cabins against the tree line behind. This is the page's argument in one frame.
  - `wedding-poolside`: **the file name is wrong.** It is a bride and groom dancing among guests at night under disco balls and hanging greenery. No pool is visible. Alt text here describes the photo and names no space. `weddings.html` still describes it as poolside in five places → logged to TODO.
  - New section "Ceremony, Dinner, and the Walk to Bed" after the article, using the existing `.features` / `.feature-card` grid. No new CSS. Sources are 1024×683, 1024×1366 and 1024×1178 going into 4:3 crops. **Not seen rendered:** the preview server start was declined in this unattended run.
- **Named author block:** `Ashley · Rancho Moonrise` after the CTA. `BlogPosting.author` changed from Organization to Person (Ashley). `dateModified` changed 2026-11-13 → 2026-11-25.
- **Local detail (verifiable, all already published on `weddings.html`):** the page ends with seven questions to ask on a tour and never answered any of them for this ranch. It now answers three: rain (Event Barn 40×60 ft indoor plus 40×36 ft covered pavilion, up to 200 clear umbrellas at no charge, tenting optional), catering (outside caterers and vendors welcome, bar service from the venue), and seating (ceremony benches, reception chairs and a day-of venue manager in the rental). The benches are tied to the corral photo.
- **Copy defect fixed:** "your closest wedding party — your closest wedding party stays overnight" was a doubled phrase.

**Verification:** `npm run validate:site` passes. All 4 JSON-LD blocks parse; author and dateModified confirmed by parsing. No banned filler words, no emoji. All 6 image variants exist.

**Left alone deliberately (already there, outside a content pass):** "2026 Saturday dates are booking fast" is stale in late November 2026 and needs Ashley's real availability. `reviewCount: 125` and "125+ Google reviews" lag the live 150. "in Manor, TX" appears in the AEO block and FAQ schema. The noise-curfew tour question is still unanswered for this ranch: it is the open private-event quiet-hours question from 8/19. `wordCount` in the schema was not recalculated.

**Next run:** `corporate-retreat-near-austin.html`. T-001 is suggested for that page, so it is the first page where one approval would deliver all 4 elements.

---

### 2026-12-02 — corporate-retreat-near-austin.html — ✅ SHIPPED (run 18; ninth consecutive productive run)

**Gates re-checked live:** GOALS.md `## Settled Decisions` still names Ashley as the byline, and `rancho-content-weekly` is still under Keep running. `brand/approved-testimonials.md` is unchanged: T-001 is still `UNAPPROVED` with `EVENT DATE: UNKNOWN`. This is the page T-001 was drafted for, so this run stopped at 3 of 4 on the one page where an approval would have made it 4 of 4. Testimonial is **NEEDS ADAM** (TODO updated, not duplicated).

**Repo state:** the main checkout is still mid-rebase (detached at `5160813`). This run used a clean worktree (`rancho-moonrise-content-20261202`) cut from `origin/main` `b223c4f`. Before editing, the live `/blog/corporate-retreat-near-austin/` was byte-identical to `origin/main`.

**Shipped (2 files: the page plus the sitemap `lastmod`):**
- **3 real photos**, each opened and checked before alt text was written. The page had no body images:
  - `event-rm-prickly-pear` (orphan, 1600×1200, already 4:3): the black metal Event Barn with the RM mark on the gable, wood pergola with bench seating, Adirondack chairs circled on the gravel, picnic tables under yellow umbrellas, white breeze-block wall, prickly pear in a limestone ring.
  - `event-fringe-pergola` (also on `host-your-event.html`): the built-in bench under the pergola, small round tables, flagstone floor. It was dressed with paper fringe garlands for an event, and the alt text says so.
  - `feature-event-barn` (also on `host-your-event.html`): guests at night outside the barn's glass wall, bistro lights through a tree. It is a social event, not a corporate one, and neither the alt text nor the caption claims otherwise.
  - New section "Where the Agenda Actually Happens" after the article, using the existing `.features` / `.feature-card` grid. No new CSS. Two sources are portrait going into 4:3 crops. **Not seen rendered.**
- **Named author block:** `Ashley · Rancho Moonrise` after the CTA. `BlogPosting.author` changed from Organization to Person (Ashley). `dateModified` changed 2026-05-26 → 2026-12-02.
- **Local detail (verifiable, all already published):** Event Barn indoor room 40×60 ft plus a 40×36 ft covered pavilion (`weddings.html`); complimentary WiFi is in The Lodge (`faqs.html`, `corporate-retreats.html`), with a prompt to ask about coverage where sessions will run; fires out by midnight, paused under a Travis County burn ban, firewood sold at The Lodge (`policies.html`).
- **Voice-rule fix:** "at Rancho Moonrise in Manor, TX puts your team" in the body copy lost "in Manor, TX". CONTEXT.md bans Manor as a location descriptor in copy.

**Verification:** `npm run validate:site` passes. All 4 JSON-LD blocks parse; author and dateModified confirmed by parsing. `<section>` and `<div>` open/close counts balance. No banned filler words, no emoji. All 6 image variants exist.

**Rejected during drafting:** `accom-firepit-adirondack` (a fire-pit circle, on theme) has a rental moving truck in the background that survives the 4:3 crop. `event-outdoor-bar-disco` and `event-rm-pm-logo` are still orphans; the first is a bar shot and the second duplicates the prickly-pear framing.

**Left alone deliberately (already there, outside a content pass):** "in Manor, TX" remains in the AEO block and the matching FAQ schema (the two must change together; same call as the last two runs). `reviewCount: 125` / `ratingValue: 4.9` lag the live 152 / 4.8. "The ranch has handled everything from 30-person startup retreats to 150-person company celebrations" is not in the facts file and needs Ashley. The page does not say whether WiFi reaches the Event Barn; only The Lodge is published. `wordCount` was not recalculated.

**Next run:** `safari-tents-near-austin.html`. If T-001 is approved with an event date first, return to this page and `host-your-event.html`: each needs only the quote to reach 4 of 4.

---

### 2026-12-09 — safari-tents-near-austin.html — ✅ SHIPPED (run 19; tenth consecutive productive run)

**Gates re-checked live:** GOALS.md `## Settled Decisions` still names Ashley; `rancho-content-weekly` still under Keep running. `brand/approved-testimonials.md` unchanged: T-001 `UNAPPROVED`, event date unknown, and it is corporate content anyway. Accommodations/glamping is a listed coverage gap with nothing on file. Testimonial is **NEEDS ADAM** (TODO updated, not duplicated).

**Repo state:** main checkout still mid-rebase. This run used a fresh worktree (`rancho-moonrise-content-20261209`) off `origin/main` `53575fb`.

**Shipped (2 files: the page plus sitemap `lastmod`):**
- **3 real photos**, each opened before alt text was written. All three were previously only on `accommodations.html`:
  - `accom-safari-tent-cedar` (1024×875): iron-frame bed, paper lantern from the steel frame, cedar plank partition with hooks, vanity with sink, cowhide rug.
  - `accom-safari-tent-cowhide` (1024×1366 portrait): toilet and sink behind the cedar partition with a full-length mirror, two woven leather sling chairs. Copy does not name which tier this is; it says tents with a private bathroom have it behind the cedar wall, others share the bathhouse (consistent with the page's own FAQ).
  - `hero-tent-sunset` (1024×1366 portrait): sunset framed by the tent door over a low tree line.
  - Placed as a new section between "Every Stay Includes" and "Location", using the existing `.features` / `.feature-card` grid. No new CSS. Two portrait sources center-crop into 4:3; reasoned through, **not seen rendered**.
- **Author block:** `Ashley · Rancho Moonrise` under the CTA buttons, same inline markup as prior runs. This page had no `BlogPosting`; `author` and `dateModified` went on the `WebPage` block (same call as `events.html`).
- **Local detail:** dogs in safari tents only, not casitas or cabins (`faqs.html`, VOICE-GUIDE per Ashley 2026-11-02); fires out by midnight and subject to any active Travis County fire ban (`policies.html` now says "fire bans", not "active burn ban", so the copy follows the current wording); the cedar partition, read off the photos.

**Verification:** `npm run validate:site` passes. All JSON-LD blocks parse; `WebPage.author.name = Ashley`, `dateModified = 2026-12-09` by parse. `<section>` 8/8 and `<div>` 60/60 balance. No banned filler, no emoji. `Manor` count unchanged at 3 (schema address, FAQ schema answer, footer). All 6 image variants exist.

**Rejected:** `accom-safari-tent-lounge` (strong, but a third interior next to two interiors); `accom-safari-tent-bunks` and `-exterior` already used on two pages each; `cta-tent-morning` is on five pages.

**Left alone deliberately:** the three 340px configuration-card thumbnails (known low-res issue in CONTEXT.md; swapping them would mean guessing which real photo shows which tier). The unsourced "Google Review, 5 Stars" donkeys quote in the CTA (not on the approved list; deleting content is a hard stop) → TODO. Check-in "3–5 PM" copy vs `checkinTime: 16:00` schema → TODO. `reviewCount: 125` / 4.9 lags live 152 / 4.8. "in Manor, TX" in the FAQ schema answer.

**Next run:** `things-to-do-near-austin-with-kids.html`.
