# Rancho Moonrise — Competitive Intelligence Report
**Prepared for:** Rancho Moonrise Operations
**Subject Property:** Rancho Moonrise · 20117 Lockwood Rd, 78653 (20 min from downtown Austin)
**Research Date:** November 30, 2026 (published December 1)
**Previous Report:** November 23, 2026

---

## Executive Summary

**The 10-keyword baseline reads 5/10, down from 6/10.** Both of last week's one-read moves reversed. `glamping near Austin TX` is back (glamping guide #6 of 9), and `pool day pass Austin TX` is gone again. The real loss is `corporate retreat venue Austin TX`: the landing page held #6 to #7 there on every read since October and is absent this week. All nine results on that query are now listicles (Teamout, Offsite.io with four URLs, Carter Creek, Element Ranch). One read.

**The rest of the corporate cluster is fine.** The head term improved a place (blog ~#7, landing ~#8). The ranch variant went from two owned URLs to four (landing #3, blog #4, `/host-your-event/` #5, homepage #7), and the engine calls Rancho "the closest match" there.

**Glamping and safari-tent placements grew.** `safari tent austin texas` now returns two owned URLs (`/accommodations/` ~#3, glamping guide ~#5), third read. `weekend getaway near austin glamping` returns three (blog ~#3, homepage ~#5, glamping guide ~#7).

**The brand answer read clean this week.** It says "safari tents and cabins on about 36 acres" with no unit count. That is one read, and the source is not fixed: a Knot-only search still returns "20 luxury cabins and safari tents for up to 50 guests" (10th read). Yodel still carries the 50-guest paraphrase and 34 acres.

**Competitors: one small price move.** Lucky Arrow's ResortPass day room reads from $75 (was $90). Everything else on Lucky Arrow, Serana and 7744 Ranch is unchanged. Rancho's ResortPass listing is unchanged at $20 / $15, 9.4 from 57.

**⚡ Top 3 Actionable Findings (Week of November 30):**

1. **Fix The Knot description (Ashley or Adam, ~15 min).** 10th confirmed read. The clean brand answer this week does not change this; the same thing happened on 10/16 and the sentence came back.
2. **Fill in the Wed Society vendor profile.** Still an empty stub. Wed Society republished its on-site-lodging article on November 20, it still omits Rancho, and it now also ranks #2 on `overnight event venue Austin`. Confirm cost first.
3. **Watch `corporate retreat venue Austin TX` for one more week before acting.** If the landing page is absent again on 12/7, hand it to `rancho-site-daily`. The set has turned into listicles, so the fix may be getting onto Teamout or Offsite.io lists, not an on-page change.

---

## Re-Verify Gate — Claims Checked Live (November 30)

Brand canary run first, extended mode: **passed.** `Rancho Moonrise Manor Texas` returned `ranchomoonrise.com/blog/things-to-do-manor-tx/` and `/contact/` at #8–9 of 9. All queries below ran in extended mode. Direct page reads used a browser-header fetch.

| Claim (from 11/23) | Live Verification (November 30) | Result |
|---|---|---|
| Brand answer carries the banned sentence | Brand query: *"safari tents and cabins on about 36 acres"*. No unit count, no "luxury". Still cites The Knot for 300+ guests and Hipcamp for 34 and 37 acres. | ❌ **NO LONGER TRUE** this read (1 read; dirty 4 of the last 6) |
| The Knot carries the banned sentence | Knot-restricted query, phrase not in query: *"Lodging is 20 luxury cabins and safari tents for up to 50 guests."* Page fetch 403. The exact-phrase query used on earlier reads returned no Knot or Rancho result this week, so the check moved to the domain-restricted query. | ✅ **CONFIRMED — 10th read** (search-level) |
| Wed Society 2020 carrier article is gone | 404 again. | ✅ **STILL TRUE** |
| Wed Society vendor profile is an empty stub | Direct fetch: *"Rancho Moonrise hasn't shared their full story with us just yet."* The on-site-lodging article now shows a November 20 publish date and has zero mentions of Rancho in the raw HTML. | ✅ **STILL TRUE** |
| Yodel: 50-guest paraphrase and 34 acres | Yodel-restricted query: *"luxury cabins and safari tents that can host up to 50 guests… 34 acres."* Page fetch 403. | ✅ **STILL TRUE** (snippet-level) |
| WeddingWire: unconfirmed | Same `/biz/rancho-moonrise/` URL under the same category-page title, with a 142-acre snippet that cannot be tied to Rancho. Page fetch 403. | ⚠️ **STILL UNCONFIRMED** — human check only |
| Hotels.com clean (9 reads) | Hotels.com-restricted query: pool, pool bar, cafe, bar, free parking and WiFi; 8.4 from 37. No unit count, no "luxury". | ✅ **STILL TRUE — 10th clean read** |
| Rancho ResortPass: $20 / $15, 9.4 / 57 | Direct fetch: Day Pass from $20, Half-Day from $15, 9.4 "Exceptional", 57 reviews (9.5 in the lower review block). Newest review still September 16. | ✅ **STILL TRUE** |
| Lucky Arrow ResortPass: $35, 9.2 / 224; $75 family; $175 cabanas; $90 day room | Direct fetch: $35 day pass (family and adult pools), $75 family pass, $175 cabanas, 9.2 from 224. **Day room (private yurt) now from $75 for 2 guests.** Newest review October 24. | ⚠️ **PARTIAL** — day room $90 → $75 (1 read; "from" prices can vary by date) |
| Day-pass gap: Rancho $20 vs Lucky Arrow $35 | Both sides read live. | ✅ **STILL TRUE** |
| Lucky Arrow Resort: 41 stays incl. safari tents; 200 event guests; 35 minutes | Homepage direct fetch: 41 guest rooms, 200 event guests, 35 minutes, 4.9 from 96 on TripAdvisor, "forty-one private cabins, yurts and safari tents across 15 acres". Old domain still redirects. The per-type table on the stay page was not re-parsed. | ✅ **STILL TRUE** |
| Lucky Arrow: $545–650 pp/night; buyout from $19,500/night | `/corporate` returned no readable text to a direct fetch for a third run, and a browser render hung for a second run. A search restricted to the resort's domain found no per-person or buyout price anywhere on it; the events page says pricing arrives in a proposal within 48 hours. | ⚠️ **STALE:2026-10-16** — 3rd failed read; logged in `tasks/seo-aeo/BLOCKERS.md`. Search-level evidence says the prices are no longer published. |
| Serana publishes no price; groups up to 9 | Direct fetch: *"flat package rate based on the size of your group and the length of your stay"*; up to nine overnight. | ✅ **STILL TRUE — 8th read** |
| 7744 Ranch: 20 min, 100 events, 10 vs 18 overnight, no pricing | Direct fetch: all unchanged, including the 10-vs-18 inconsistency. | ✅ **STILL TRUE** |
| Camp Lucy absent from the corporate head term | Not in the 9-result set. | ✅ **STILL TRUE — 4th read absent** |
| Corporate head term: 2 owned URLs (~#8, ~#9) | Blog ~#7, landing ~#8 of 9. | ✅ **STILL TRUE** (+1 each) |
| Corporate venue keyword: landing #7 | Not in the 9-result set. No venue's own site is in the set except Element Ranch's blog post. | ❌ **NO LONGER TRUE** — absent (1 read) |
| Ranch-variant corporate query: 2 owned URLs | Landing #3, blog #4, `/host-your-event/` #5, homepage #7 of 9. | ❌ **NO LONGER TRUE** — four URLs |
| `glamping near Austin TX`: absent | Glamping guide #6 of 9; the answer lists Rancho first. | ❌ **NO LONGER TRUE** — back to its 11/16 position |
| `pool day pass Austin TX`: blog #6 | Not in the 9-result set (ResortPass ×3, Tribeza, Do512, pooldaypass.com, hotels-austin.com, 365 Things Austin, Time Out). | ❌ **NO LONGER TRUE** — the 11/23 gain did not reproduce |
| `glamping weekend getaway from Austin`: 2 owned URLs | Blog ~#2, homepage ~#6 of 9. Answer: *"Rancho Moonrise (closest)"*. | ✅ **CONFIRMED — 3rd read** (home +1) |
| `weekend getaway near austin glamping`: 2 owned URLs | Blog ~#3, homepage ~#5, glamping guide ~#7 of 10. | ✅ **CONFIRMED — 5th read** (now 3 URLs) |
| `safari tent austin texas`: `/accommodations/` ~#3 | `/accommodations/` ~#3, glamping guide ~#5 of 9; the answer lists Rancho first. | ✅ **CONFIRMED — 3rd read** (now 2 URLs) |
| `things to do Manor TX`: blog #7 | Blog #7 of 9. The answer names Rancho this week. | ✅ **CONFIRMED — 3rd read** |
| 200-guest ranch wedding with lodging: 3 owned URLs | `/weddings/` ~#5, homepage ~#8, blog ~#9. Wed Society #1 and #2. | ✅ **STILL TRUE** |
| Hipcamp "20 Best": Lucky Arrow #9, Ranch 3232 #18, Rancho absent | Full list read directly: Lucky Arrow #9, **Ranch 3232 #19**. Rancho not on the page. | ⚠️ **PARTIAL** — Rancho absence holds (**17th read**); Ranch 3232 −1 |
| Glamping Hub: Rancho absent | Domain-restricted search returns no Rancho listing. The Travis County page, fetched directly, has no mention of Rancho. | ✅ **STILL TRUE — ~32 weeks** |
| `/safari-tents-near-austin/` not surfacing | Not re-run here. `rancho-site-daily` re-confirmed it on 11/29. | ✅ CARRIED (site-daily's 11/29 read) |
| Competitor GBP posts, reviews, photos | No live read path through harness search or fetch. | **UNVERIFIED** — no live path |

**Resolution summary:** 29 claims checked. 18 still true or confirmed, 5 no longer true (two gains, two losses, one clean brand read), 2 partial, 1 stale and now a logged blocker, 1 unconfirmed, 2 carried or unverifiable. The five reversals and the Hipcamp position change were written to the done-log as resolved.

---

## Section 1 — SERP Rankings Summary (November 30, 2026)

> Methodology note: ordering is from the harness `WebSearch` tool in extended mode (a US, logged-out, non-geolocated proxy). Presence and absence are reliable; exact ranks are approximate.

### A. The 10 tracked baseline keywords (phrasing per `scripts/serp-baseline.py`)

| # | Keyword | 11/16 | 11/23 | 11/30 | Δ vs 11/23 |
|---|---|---|---|---|---|
| 1 | glamping near Austin TX | glamping guide #6 | absent | ✅ glamping guide #6 of 9; Rancho is first in the answer | ⬆ **BACK** |
| 2 | wedding venue Austin TX ranch | `/weddings/` #6 | `/weddings/` #6 | ✅ `/weddings/` #7 of 9 | ≈ (−1) |
| 3 | unique wedding venues near Austin | absent | absent | absent (The Knot, Here Comes the Guide, Junebug, Zola, Eventective) | = |
| 4 | corporate retreat venue Austin TX | landing #7 + blog #8 | landing #7 | absent (Teamout ×2, eqiqs, Carter Creek, Element Ranch, Offsite.io ×4) | ⬇ **LOST** (1 read) |
| 5 | pool day pass Austin TX | absent | blog #6 | absent (ResortPass ×3, Tribeza, Do512, pooldaypass.com, hotels-austin.com, 365 Things Austin, Time Out) | ⬇ **LOST** (the gain was 1 read) |
| 6 | things to do Manor TX | blog #6 | blog #7 | ✅ blog #7 of 9 | = |
| 7 | bachelorette party Austin ranch | blog #8 | blog #8 | ✅ blog #8 of 10; Rancho is the first item in the answer | = |
| 8 | events venue Austin TX | absent | absent | absent (Bizzabo, EventUp, Reventals, Peerspace, Beerburg, 800 Congress) | = |
| 9 | glamping with pool Texas | absent | absent | absent (Booking.com, Hipcamp ×2, My Curly Adventures, Glamping Hub, U.S. News, Talula Mesa, Spoon Mountain ×2) | = |
| 10 | overnight event venue Austin | blog #6 | blog #7 | ✅ blog #7 of 9 (wedding-venues blog) | = |

**Result: 5 / 10 ranking** (11/23: 6/10; 11/16: 6/10; 10/16: 5/10). Keywords 2, 6, 7 and 10 have held for three reads. Keywords 1 and 5 have each flipped twice in three weeks and should be read as unstable, not as gains or losses.

### B. Additional tracked queries

| Keyword | Top results (approx. order) | Rancho position | Δ vs 11/23 |
|---|---|---|---|
| corporate retreat near austin texas | Lake Austin Spa, Teamout, Sage Hill, Carter Creek, Sage Hill (2nd), Serana, **Rancho blog**, **Rancho landing**, Retreat at Crystal Creek | ✅ ~#7 blog, ~#8 landing | ⬆ (+1 each) |
| corporate retreat venue near austin ranch | Tagvenue, Milk and Honey, **Rancho landing**, **Rancho blog**, **Rancho `/host-your-event/`**, 7744, **Rancho home**, Rough Creek Lodge, Wrenwood Ranch | ✅ ~#3, #4, #5, #7 | ⬆ (2 URLs → 4) |
| ranch wedding venue with overnight lodging near Austin, 200 guests | Wed Society ×2, The Knot (Ranch Austin), Wedding Spot, **Rancho `/weddings/`**, Moonshadow Ranch, River Ranch Inn, **Rancho home**, **Rancho blog** | ✅ ~#5, #8, #9 | = |
| glamping weekend getaway from Austin | Glamping Hub, **Rancho blog**, Cameron Ranch, Spoon Mountain, Blue River Camp, **Rancho home**, Son's Geronimo, Retreat on the Hill, Expedia | ✅ ~#2 blog, ~#6 home | ⬆ (home +1) |
| weekend getaway near austin glamping | Hipcamp, Cameron Ranch, **Rancho blog**, Udoscape, **Rancho home**, Walden, **Rancho glamping guide**, Cameron Ranch (2nd), Safari for the Soul, Expedia | ✅ ~#3, #5, #7 | ⬆ (2 URLs → 3) |
| safari tent austin texas | Vrbo, Glamping Hub, **Rancho `/accommodations/`**, Loving Heart, **Rancho glamping guide**, Spoon Mountain ×2, austinvacationrentals, Expedia | ✅ ~#3, #5 | ⬆ (1 URL → 2) |
| Rancho Moonrise Manor Texas (brand canary) | Apple Maps, Hipcamp, The Knot, LinkedIn, ResortPass, Yelp, Romantic Spots Austin, **Rancho blog**, **Rancho `/contact/`** | ✅ #8–9 of 9 | = (Wheree dropped out) |

**Read:** every query with "glamping", "safari tent" or "ranch" in it held or added an owned URL. The two losses are both on queries where the result set is dominated by aggregators and listicles. `/blog/glamping-near-austin-texas/` now appears on three separate queries.

---

## Section 2 — Competitor Highlights

### Lucky Arrow Resort — [luckyarrowresort.com](https://www.luckyarrowresort.com/)
Homepage figures unchanged: 41 guest rooms, 200 event guests, 35 minutes to Austin, 4.9 from 96 TripAdvisor reviews. The 4th-night-free offer ended; the homepage banner is now 20% off gift cards (code BF26). Events page unchanged: events without lodging are only considered within 90 days.

On ResortPass the day room (private yurt) reads from $75 for two guests, down from $90. Day pass $35, family pass $75 and cabanas $175 are unchanged, as is 9.2 from 224. Third-party corporate listicles and Hipcamp still call it "Lucky Arrow Retreat".

Corporate price points ($545–650 pp/night, buyout from $19,500/night) are still `STALE:2026-10-16` and should not be quoted. This was the third failed read, so it is now a logged verification blocker. A search limited to the resort's own domain found no published per-person or buyout price, which suggests the rebrand removed them. That needs one human look at the page to confirm.

### Serana — [seranatx.com](https://www.seranatx.com/austin-corporate-retreats/)
8th direct read: no published price, up to nine overnight guests, one hour from downtown Austin. Holds ~#6 on the corporate head term, one place above Rancho's blog.

### 7744 Ranch — [7744ranch.com/corporate-rentals](https://www.7744ranch.com/corporate-rentals)
Unchanged: 100 for events, five mobile estates, ~20 minutes from downtown, no pricing, 10-versus-18 overnight inconsistency. It dropped from two URLs to one on the ranch-variant corporate query and now sits below three Rancho URLs.

### Camp Lucy
Absent from the corporate head term for a fourth straight read.

### Third-party copy carriers — state of the map

| Surface | Carries banned sentence? | Evidence level | Reads |
|---|---|---|---|
| The Knot | Yes | Knot-restricted query, phrase not in query; page 403 | 10 |
| Brand-query answer | Not this week | Uncontaminated brand query | Clean 1; dirty 4 of last 6 |
| Yodel | Paraphrase: "luxury cabins and safari tents… up to 50 guests", "34 acres" | Uncontaminated domain query; page 403 | 2 consecutive |
| Wed Society (2020 article) | Page gone | 404 | Resolved |
| Wed Society vendor profile | No (empty stub) | Direct fetch | 3 |
| WeddingWire | Unconfirmed | Listing URL under a category title; page 403 | 0 since 9/21 |
| Hotels.com | No | Uncontaminated domain query | 10 clean |

Other off-site inconsistencies in the brand answer: The Knot says capacity 300+ (site says 200); Hipcamp says 34 acres in one place and 37 in another (site says 36). The Hipcamp listing URL in the brand results still redirects to Hipcamp's Texas category page, as `rancho-metrics-weekly` reported on 11/25.

---

## Section 3 — Content Gap Analysis (Updated November 30)

| Content Type | Who Has It | Rancho Moonrise Status | Δ vs. last read |
|---|---|---|---|
| Glamping-intent SERP presence | Aggregators, Cameron Ranch, Spoon Mountain | Head term back at #6; weekend-getaway queries hold 2 and 3 URLs | ⬆ |
| Safari-tent SERP presence | Vrbo, Glamping Hub, Spoon Mountain | `/accommodations/` ~#3 plus glamping guide ~#5 | ⬆ |
| Pool day pass SERP presence | ResortPass ×3, Tribeza, Do512, pooldaypass.com | Absent | ⬇ (1-read gain gone) |
| Corporate venue keyword | Teamout, Offsite.io, Carter Creek listicles | Absent; Rancho is on none of those lists | ⬇ new |
| Corporate ranch variant | Milk and Honey, 7744 | 4 owned URLs | ⬆ |
| Day-pass pricing vs. market | Lucky Arrow $35 | $20 / $15 | Re-verified |
| Published corporate pricing | None of the tracked set, as far as can be read | Custom-quoted | Lucky Arrow unreadable (blocker) |
| Wed Society presence | Venues in the lodging article (#1 on the 200-guest query, #2 on overnight event venue) | Empty vendor stub; not in the article | = |
| Third-party listing copy hygiene | n/a | Knot 10th read; Yodel paraphrase; brand answer clean once | Slightly better |
| Hipcamp curated "20 Best" | Lucky Arrow (#9), Ranch 3232 (#19) | Absent, 17th read | = |
| Glamping Hub listing | Others | Absent | ~32 weeks |

---

## Section 4 — Quick Wins This Week

1. **Fix the venue description on The Knot (~15 min).** 10th read.
2. **Fill in the Wed Society vendor profile and ask about their on-site-lodging article.** Confirm cost first.
3. **Open the WeddingWire listing as a logged-in owner (~15 min).** `weddingwire.com/biz/rancho-moonrise/f38c5e35e5491216.html` returns 403 to automation.
4. **Glamping Hub submission, ~32 weeks absent.** Glamping Hub is #1 on `glamping weekend getaway from Austin` and #2 on the safari-tent query, directly above Rancho on both.
5. **Hipcamp question for Ashley (17th read):** should the listing be bookable, or is it presence only? The listing URL currently redirects to a category page.
6. **Correct the capacity on The Knot (300+) and the acreage on Yodel (34) and Hipcamp (34 and 37).** The site says 200 guests and 36 acres.
7. **Open `luckyarrowresort.com/corporate` in a normal browser once (~2 min)** and note whether any price is shown. Automation cannot read that page.

---

## Section 5 — Recommendations for This Week

**Priority 1: The Knot description.** Unchanged since August.

**Priority 2: Don't change the title or H1 on four pages.** `/blog/weekend-getaways-near-austin/`, `/blog/glamping-near-austin-texas/`, `/accommodations/` and `/blog/things-to-do-manor-tx/`. `/blog/pool-day-pass-austin/` comes off this list; its placement did not hold.

**Priority 3: Treat baseline keywords 1 and 5 as unstable.** Each has flipped twice in three weeks. Don't act on a single read of either.

**Priority 4: Re-read `corporate retreat venue Austin TX` on 12/7.** If the landing page is absent a second time, the question for `rancho-site-daily` and Adam is whether to pitch Teamout, Offsite.io and Carter Creek for inclusion in their Austin lists. Rancho is on none of them, and they now hold the whole set.

**Priority 5: Stop spending runs on Lucky Arrow's corporate page.** Three fetches and two browser renders have failed; the second render stalled this run for a day. Until a person reads it, the old prices stay stale and unquoted.

---

## Appendix: Rancho Moonrise Competitive Positioning (November 30, 2026)

| Attribute | Current State | Change Since Last Read |
|---|---|---|
| Tracked-keyword ranking (10-keyword baseline) | 5 / 10 | −1 (+glamping near Austin TX; −corporate venue, −pool day pass) |
| Glamping intent | Guide #6 on the head term; blog ~#2 and ~#3; home ~#5 and ~#6 | ⬆ |
| Safari-tent intent | `/accommodations/` ~#3, guide ~#5 | ⬆ (3rd read) |
| Pool day pass | Absent | ⬇ |
| Corporate retreat | Head term ~#7–8 (2 URLs); ranch variant 4 URLs; venue keyword absent | Mixed |
| Wedding cluster | `/weddings/` #7 and ~#5; home ~#8; blog ~#9 and #7 | Steady |
| Rancho day pass | $20 / $15, 9.4 / 57 | Unchanged, live |
| Lucky Arrow day pass | $35, 9.2 / 224; day room from $75 | Day room −$15 (1 read) |
| Lucky Arrow identity | Lucky Arrow Resort, 41 stays | Unchanged |
| Lucky Arrow corporate pricing | Unreadable | STALE:2026-10-16; logged blocker |
| Serana | No price; up to 9; ~#6 corporate head term | 8th read |
| Camp Lucy | Absent from corporate head term | 4th read absent |
| The Knot listing copy | Confirmed, 10th read | = |
| Brand answer copy | Clean | 1 read |
| Yodel | 50-guest paraphrase, 34 acres | = |
| Wed Society | Vendor stub empty; not in the lodging article (republished 11/20) | = |
| Hotels.com listing copy | Clean, 10th read | = |
| Hipcamp curated list | Absent, 17th read; Lucky Arrow #9, Ranch 3232 #19 | Ranch 3232 −1 |
| Glamping Hub | Absent | ~32 weeks |
| `/safari-tents-near-austin/` | Not surfacing | Carried at site-daily's 11/29 read |
