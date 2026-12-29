# Travel Itineraries — Hungary F1 2027 Project Log

**Date:** 28 December 2026 · **Updated:** 29 December 2026
**Owner:** Jayanth (jsshekar)
**Assistant:** Muse
**Status:** Live on GitHub Pages — https://jsshekar.github.io/travel-itineraries/hungary-f1-2027/ (verified 28 Dec 2026, HTTP 200)

---

## 1. What we set out to do

Plan a shareable Hungary Formula 1 trip itinerary for **4 people travelling from Bengaluru**, and host it on a simple website that can grow to hold future trip itineraries — mobile- and desktop-friendly, with a link that can be forwarded to the group.

- **Trip window:** in Hungary by 30 July 2027; trip ends 15 August 2027 (18 nights, 28 Jul – 15 Aug 2027 in the current plan)
- **Must-includes:** Budapest and Vienna
- **Race:** Hungarian Grand Prix, Fri 30 Jul – Sun 1 Aug 2027 (race Sun 15:00)
- **Key recommendation:** arrive in Budapest on **Thu 29 Jul 2027** instead of race Friday, to avoid landing on a race day

## 2. Itinerary work done

### First version
- Proposed open-jaw route: **Budapest 5N → Vienna 4N → Salzburg 3N (Hallstatt day trip) → Český Krumlov 1N → Prague 4N**, fly Prague → Bengaluru
- Added to the **All Things Travel** space as *Planning*
- Built a shareable itinerary page (Muse artifact `hungary-f1-2027-trip-itinerary`) and shared the link

### Friend's plan folded in
Jayanth shared a friend's PDF plan and asked for two versions. Friend's plan summary:
- 28 Jul – 11 Aug, Budapest / Vienna / Ljubljana only
- SWISS multi-city via Zurich, ~₹3.29L per person
- Specific Airbnb quotes; Grand Prix 2 grandstand ~€350

### Two versions (current)
Both versions are kept live — **Jayanth is still deciding** ("Still deciding — keep both").

| | Version A — Prague | Version B — Slovenia |
|---|---|---|
| Route | Budapest 6N → Vienna 4N → Salzburg 3N → Český Krumlov 1N → Prague 4N | Budapest 6N → Vienna 4N → Ljubljana 3N → Bled 3N → Piran 1N → Ljubljana 1N |
| Schengen visa via | Austria | Slovenia |
| Mid-case estimate | ~₹3.87L per person | ~₹3.75L per person |
| Best for | First Europe trip, classic cities | Lakes, mountains, coast, slower pace |

Each stop has tagged **must-do / hidden gem / offbeat / nature** lists, as requested.

### Flights note
- SWISS Bengaluru–Zurich runs 5× weekly with **no Thursday Bengaluru departure** in winter 2026/27, so **Wed 28 Jul out / Sun 15 Aug back** fits; Thu 29 Jul does not on SWISS
- Summer 2027 operating days still to be confirmed

### Instagram saves check
Checked Jayanth's reorganised Instagram saves for this trip: **61 rows** across Austria (22), Hungary (14), Czechia (14) and Slovenia (11), mostly generic Europe listicles. Place-specific gems found:
- Driving a tank in Budapest
- The Dosa Story (South Indian veg, Aradi utca 41, Budapest)
- Gmunden / Traunsee and Hallstatt (Austria)
- Prague: Strahov Monastery Library, miniature-train restaurant
- Slovenia: exactly one specific save — Lake Bled

Conclusion shared with Jayanth: his saved library quietly leans **Version A**. Full filtered list with reel links saved at `workspace/proactivity/hungary-f1-from-your-saves-2026-12-28.md`. Decision pending: fold these into the shared itinerary or keep private.

## 3. Sharing the itinerary — what happened

1. **Muse share link** — long tokenised URL; Jayanth asked for a short link
2. **is.gd short link** created (`https://is.gd/HungaryF1Trip2027`) — but friends could not open it: **"server not found"** (likely the shortener domain being blocked on their networks)
3. **PDF fallback** — 10-page, phone-readable PDF with both versions, budgets and hidden gems, made for forwarding (no link needed). Jayanth confirmed: "Yes done works for now." Note: Muse did **not** forward it anywhere; Jayanth forwards it to the group himself (Muse cannot access his WhatsApp groups)
4. **UI fixes** — fixed a white-on-white selected "Version B" toggle button; added a **dark/light mode toggle** (follows phone theme by default, manual choice remembered); verified mobile layout with no sideways scrolling

## 4. Hosting decision

Jayanth asked to host on his **GitHub or Cloudflare** so future trip itineraries can be added.

Options evaluated:
- **GitHub Pages** — free, simple, `jsshekar.github.io/travel-itineraries/`
- **Cloudflare Workers/Pages** — also free, `workers.dev` URL, custom domain possible

Privacy questions asked and answered:
- **Can the repo be made private later?** Yes, anytime — but on GitHub Free, Pages only works from a public repo (site goes down if made private), and even on paid plans a private repo does not make the Pages website private. Truly private Pages needs GitHub Enterprise Cloud.
- **Google sign-in to access the website?** Feasible via Cloudflare Access (free up to 50 users, email allowlist + Google login; needs a domain on Cloudflare) or Google OAuth built into a Cloudflare Worker (works on `workers.dev`). A Google button in plain HTML would not be real security.

**Decision (28 Dec 2026):** *"Leave it not required. Proceed with GitHub page only."*
→ Public GitHub Pages, no login, no Cloudflare.

## 5. Website built

Static site prepared locally at `workspace/travel-itineraries-site/`:
- `index.html` — hub page listing trips (one card per trip)
- `hungary-f1-2027/index.html` — the Hungary itinerary page (self-contained HTML, ~3 MB, dark/light toggle, Version A/B toggle)
- `README.md` — how to add a new trip (new folder + `index.html` + hub card + push)
- `.nojekyll` — serve files as-is

Design: plain HTML, no build step, one folder per trip, mobile + desktop responsive.

## 6. GitHub setup — done and pending

### Done
- Jayanth created the public repo: **https://github.com/jsshekar/travel-itineraries** ("my travels")
  - Muse could not create it: the Muse GitHub App can work in selected repos but has no repository-creation permission (403), and there is no setting Jayanth can toggle to grant it
- Jayanth selected the repo for Muse access
- First push attempt failed with 403 — root cause was the **GitHub Actions workflow file** (`.github/workflows/pages.yml`); Muse's GitHub app cannot write workflow files
- Dropped the workflow and pushed the site directly to `main`:
  - Commit `4b063a4` — hub + Hungary itinerary + README + `.nojekyll`
  - Commit `6bca7ec` — hosting notes updated for branch-based Pages deploy
- Switched deploy model to **GitHub Pages from branch** (`main`, root) — every push redeploys automatically, no workflow needed

### Pages enabled and verified
Jayanth enabled Pages on 28 Dec 2026 (**Deploy from a branch → `main` → `/ (root)`**). Both links verified live the same evening (HTTP 200):
- Hub: https://jsshekar.github.io/travel-itineraries/
- Hungary: https://jsshekar.github.io/travel-itineraries/hungary-f1-2027/

## 7. Decisions still open

- **Version A (Prague) vs Version B (Slovenia)** — both kept live for the group
- **F1 tickets:** general admission vs grandstand (friend's plan: Grand Prix 2, ~€350) — worth locking early, shared by both versions
- **Budapest apartment** — worth locking early, shared by both versions; trade-offs on the friend's Airbnb quotes to settle
- **Budget per person** — final number to agree (estimates: A ~₹3.87L, B ~₹3.75L, friend's plan ~₹3.29L)
- **Instagram saves** — fold into shared itinerary or keep private
- **Nothing is booked yet**

## 8. How future trips get added

1. Create a folder named after the trip, e.g. `japan-2027/`
2. Put the itinerary page inside as `index.html` (self-contained HTML)
3. Add a card in the root `index.html`
4. Push to `main` — GitHub Pages redeploys automatically

## 9. Key links & files

- Repo: https://github.com/jsshekar/travel-itineraries
- Site: https://jsshekar.github.io/travel-itineraries/
- Hungary page: https://jsshekar.github.io/travel-itineraries/hungary-f1-2027/
- Muse artifact: `hungary-f1-2027-trip-itinerary`
- Local site source: `workspace/travel-itineraries-site/`
- Saves note: `workspace/proactivity/hungary-f1-from-your-saves-2026-12-28.md`
- All Things Travel space: trip added as *Planning*

---

*Plans are tentative until booked; prices are planning estimates.*

---

## 10. Update — 29 December 2026

### Page additions (all live and verified on GitHub Pages)

1. **Visa requirements** — researched against official sources (European Commission, Austrian/Slovenian VFS checklists):
   - Apply to longest-stay country: **Version A → Austria (7 nights), Version B → Slovenia (8 nights)**
   - Earliest 28 Jan 2027 (6 months before travel); practical window Feb–Mar 2027; processing normally 15 days, up to 45
   - Fees per adult: Austria ≈₹12,289, Slovenia ≈₹12,471 (€90 + VFS fee); ≈₹50,000 for four; non-refundable
   - Full 11-point document checklist (passport valid to mid-Nov 2027, €30k insurance from approved insurers only, reservations not paid tickets, accommodation all 18 nights naming all four, 3 months' bank statements, 2 years' ITR, employer leave/NOC, cover letter)
   - Biometrics, first-timer vs cascade-regime validity (2 Schengen visas in 3 years → 2-year, then 5-year), EES, ETIAS not applicable to Indians, refusal/appeal differences (Austria 4 weeks; Slovenia 8 days in Slovenian, €153)
   - **"Visa at a glance"** summary card near the top of the page + clear **Visa** nav link (added after Jayanth couldn't spot the section; he settled it with "A simple visa but clear section should be fine")
   - **"Where to go in India"** table (29 Dec): all four countries (Hungary, Czechia, Slovenia, Austria) accept applications via **VFS Global Bengaluru** (Gopalan Innovation Mall, JP Nagar — confirm address on booking); only one visit needed, for Austria (A) or Slovenia (B); decided by the respective Delhi embassy. Other-city lists included.
   - **No embassy interview** clarification (29 Dec): unlike a US visa, no consular interview — one in-person VFS visit for documents + biometrics, decision on papers, passport returned by collection/courier.
2. **YouTube videos** — 21 verified videos, ~2 per stop (Budapest, Hungaroring, Vienna, Salzburg, Hallstatt, Český Krumlov, Prague, Ljubljana, Bled+Bohinj, caves, Piran), thumbnails + one-line why. Flagged on page: no good normal-fan Hungaroring logistics video exists.
3. **Indian creators** — 12 more verified videos (33 total): Hola Namaste, Shravi, Travel With Jayesh, Curly Tales, Being Joy (vegetarian), Hindi Hallstatt vlogs, Desi Couple On The Go, Slovenia cost-for-Indians, TopGear India, plus visa/forex/veg-survival practicals.
4. **Feedback / comments / questions** — form at page bottom: name, type, **A vs B vote**, message; send via WhatsApp share, copy text, or pre-filled GitHub issue. No account needed (static hosting, no backend; comments are not stored on the page). True threaded comments (giscus/GitHub Discussions) offered, not taken up.
5. **Weather for every stop** — late Jul–mid Aug climate table (day high, night low, rain/wet days, what it means): Budapest hottest 28°C (spikes 33–35°), Piran sunniest/driest 29°C sea ~24–25°, Salzburg/Hallstatt wettest ~160–185mm, caves 10–12°C inside. Packing card + A-vs-B weather comparison.
6. **Search bar** — top nav, searches whole page, snippet results, tap to jump with match highlighted; un-hides the other version if the result is inside it.
7. **Scroll-to-top button** — subtle floating ↑ bottom-right, appears after scrolling.
8. **Veg/vegan food** — "Eating well without meat": cheap-yet-good spots for all 9 stops with prices (Szabad Bisztró/Napfényes/Govinda Budapest, Karma Food Vienna €10.50, Dhaba Beas/Dosa Dosa Prague, €2–3.50 burek Ljubljana, vegan kremšnita Bled, etc.) + egg/meat-stock/ocvirki watch-outs.
9. **Local customs** — "Don't be that tourist": per-country greetings, tipping, Sunday closures (Austria/Slovenia), tap-water traps, ticket-validation fines, thermal-bath etiquette, cash vs card, bottle deposits; Hungaroring race-day rules (bag ≤20L, card-only food stands, poncho not umbrella); church etiquette.

Commits for the above: `431e38c` (visa/videos/feedback), `cdb90e0` (weather), `9d664f2` (search/scroll-top/Indian creators/food/customs/visa surfacing), `c03ae26` (where-to-apply table), `7a1e40a` (no-interview clarification). Each verified live on the public URL after push.

Also drafted (29 Dec morning) a ready-to-forward group message with the link, both routes, what's new, and the A/B vote ask — Jayanth sends it himself; nothing was sent by Muse.

### Still pending / open

- **Group decision: Version A (Prague) vs Version B (Slovenia)** — feedback/vote section is live for this; no result recorded yet
- **F1 tickets** — GA (~€170) vs Grand Prix 2 grandstand (~€350); lock early either way
- **Budapest apartment** — lock early either way; settle flat trade-offs (sofa bed, lift, bathrooms, AC)
- **Budget per person** — agree final zone (A ~₹3.87L, B ~₹3.75L)
- **Flights** — confirm SWISS summer-2027 operating days (Wed 28 Jul out / Sun 15 Aug back assumed); book Jan 2027
- **Visa** — check all 4 passports now (valid to ≥Nov 2027, 2 blank pages, issued <10 years ago); book VFS Bengaluru from 28 Jan 2027, lodge Feb–Mar 2027, after A/B is picked
- **Instagram saves** — fold into shared itinerary or keep private (unanswered)
- **Threaded comments** — only if group wants giscus/GitHub Discussions (needs Discussions enabled + GitHub accounts)
- **Nothing is booked yet** — no flights, tickets, stays, or visa appointments

*Updated 29 Dec 2026. This log lives in Drive → Agentic Projects, with a local copy in the workspace.*

---

## 11. Update — 29 December 2026 (page fixes PR)

This section records the GitHub PR that improves `hungary-f1-2027/index.html`. The live site still deploys from `main` root; this work is on a review branch, not pushed to `main`.

### Bugs verified, then fixed

1. **Budget calculator ₹NaN.** Cause: duplicate `id="food"` — the Food section and the calculator’s food `<select>`. `getElementById("food")` returned the section, so `+undefined` became NaN. The select is now `id="food-style"`. At the original default mix (Version A, GP2 €350, mid-range stay/food) the baseline total is ₹3,87,000 pp / ₹15,48,000 for four; Version B is ₹3,75,000 pp. Live FX then updates those rupee figures.
2. **F1 tickets.** Official shop [gpticketshop.hu](https://www.gpticketshop.hu/Formula_1_HungarianGP/Formula_1.html) checked 29 Dec 2026: Grand Prix 1 & 2 weekend seats sold out; Grid 3 weekend still on sale at €430; main Hungaroring weekend €650 sold out that day; Friday ~€90 and Saturday €160–190 still listed on many stands. Weekend GA (€170) was reported sold out on 27 Dec (hungaryunlocked.com) and showed back on sale on 29 Dec — treated as tight. Page no longer calls GP2 “the sweet spot”. Timeline now says buy now.
3. **Mobile nav.** Was ~191px / ~4 wrapped rows on 390×844, search truncated, F1 and Customs hidden. Nav is now a compact two-row bar: horizontally scrollable links (all shown) plus a full-width search. Anchor jumps use the real nav height so headings are not hidden.
4. **Weather and visa-centre tables.** 5-column `table-layout:fixed` broke words mid-word. On phones those tables become stacked cards.
5. **Weight and sharing.** HTML was ~3.1 MB because 9 JPEGs were base64 (Parliament twice). Photos are now WebP files (~1.3 MB total images, HTML ~130 KB). Non-hero images lazy-load. Added meta description, Open Graph / Twitter tags with absolute 1200×630 `og:image`, canonical URL, and a real favicon. Hub `index.html` also got OG tags.

### Content fixes

- Gellért Baths marked closed (since 1 Oct 2025, reopening ~2028); Széchenyi / Rudas / Lukács instead.
- Race-day exit warning: Kerepes shuttle queue can be 2–3h; ~30 min walk to Mogyoród station.
- Arrival day: 100E Airport Express to Deák Ferenc tér, then M2.
- Google Maps search links for stays, HÉV/stations, sights and food spots.
- “If you skip Friday practice” day-trip options: Szentendre / Danube Bend, Lake Balaton, or Eger.
- Videos: Finland “survival hacks” replaced; Turkish Hallstatt guide replaced with an English ELVN Travel guide; Hungarian GP vlog relabelled to Andy Whyte Journal. 33 cards collapsed into two `<details>` groups.
- Schematic route maps for Version A and B (plus a small Hungaroring access sketch). Visual only. Switch with the existing A/B toggle. Work in dark/light, print, and offline (inline SVG, no tile server).

### Live INR rates

- Primary: Frankfurter / ECB at `https://api.frankfurter.dev/v1/latest` (the old `api.frankfurter.app` URL 301s without CORS headers).
- Fallback: `https://open.er-api.com/v6/latest/EUR`.
- Offline: baked-in baseline €1 ≈ ₹100, with HUF/CZK/CHF crosses from the 28 Dec 2026 ECB print scaled to that planning rate.
- Cache: `localStorage` ~12h. Banner shows “rates as of …”. If any of EUR/HUF/CZK/CHF moves more than 3% from baseline, a flag appears.
- Food prices that were only in HUF/EUR/CZK now show a rupee equivalent. Calculator uses live EUR.

### Still open

Same as section 10: A vs B, tickets, Budapest flat, budget, SWISS 2027 days, visa timing, Instagram saves, optional threaded comments. Nothing booked.

*Updated 29 Dec 2026. Running log committed at `docs/hungary-f1-2027-project-log.md`.*
