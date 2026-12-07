# Journal

Append-only. Newest entry last.

---

## 0 · 2026-08-24 (night) — Founding

Born from a 10-agent research pass run for the Canicrawl project: among five verified tracker candidates, ShortSupply ranked first — openFDA shortages endpoint confirmed live (keyless public JSON, 1,628 records), and the moat gap proven by the strongest possible evidence: HHS/NCBI researchers had to reconstruct shortage history from 84 Wayback Machine snapshots because the FDA overwrites status with no history. The user then said "build both and manage both" — so this was scaffolded the same night as Canicrawl's overnight growth loop, reusing its proven engine: fetch → snapshot → diff → static site → daily Actions cron.

Founding facts from the first fetch: 1,628 records (1,177 Current, 441 To Be Discontinued, 10 Resolved — the near-absence of Resolved records confirms resolutions vanish from the feed). First record inspected was generic Vyvanse (lisdexamfetamine), in shortage since 2023-07-14 — a 1,100+ day counter available on day one because the API carries initial_posting_date.

**Decisions:** never medical advice (hard rule in CLAUDE.md); Pages URL until the user buys a domain; cron at 06:47 UTC (offset from Canicrawl's 06:17); Canicrawl launches first.

**Deploy (same night):** live at https://mrmushu.github.io/shortsupply/ — repo MrMushu/shortsupply, repo-scoped write deploy key (~/.ssh/shortsupply_deploy), Pages via Actions, daily cron 06:47 UTC. First snapshot: 237 drugs, 71 in shortage, longest-running counter day 1,138 (lisdexamfetamine). Domain deferred: shortsupply.com taken; RDAP says shortsupply.io/.co/.today likely available — user picks later, DNS wiring same as canicrawl. Modal-fighting lesson: when a GitHub UI rerun stalls, an empty-commit push is the cleaner trigger.

---

## 1 - 2026-08-24 (night) - Ring SS-1: GEO parity

llms-full.txt (whole 237-drug ledger in one file), WebSite/Organization JSON-LD on the homepage, IndexNow key + submission script wired into the daily workflow post-deploy. Data surprise found while verifying: the longest-running US drug shortage is Atropine Sulfate Injection at day 5,350 - over 14 YEARS - dwarfing the lisdexamfetamine counter. Prime digest/launch material.


---

## 2 - 2026-08-25 (early AM) - Ring SS-2 + cron verified

The 06:47 UTC cron fired at 07:30 UTC (GitHub schedule jitter - noted as normal) - run 7 SUCCESS, first unattended crawl. Ring SS-2: the differ now catches per-NDC availability-wording revisions (synthetic test green: one changed presentation -> one changelog entry), and /graveyard/ is live - the page that catches drugs quietly deleted from the FDA list, empty-state until the first departure. Both engines of the archive thesis (quiet revisions + quiet removals) are now instrumented.

**Ring SS-3, ~02:05:** Launch kit written (MARKETING.md): positioning 'The FDA overwrites this record. We kept it.'; hooks are the day counters (Atropine day 5,350), vanishing resolutions (10 of 1,628 records), and the graveyard; channels Show HN / Data Is Plural / health-data journalists / r/pharmacy-with-care; tone rule codified - never patient-fear framing, never medical advice, every post user-gated. Press & citation block added to /about/. Launch gated behind Canicrawl's and >=2 weeks of diffs.

**Ring BOTH-1, ~03:45:** /colophon/ added (making-of story), footer cross-links to canicrawl.

**Ring SS-4, ~04:50:** Per-category RSS feeds - one per therapeutic area (22 feeds), linked from the changelog page. Someone on ADHD meds can now follow only Psychiatry; a clinic can follow only Oncology. Empty until diffs accumulate, exactly like the main feed.

---

## 3 - 2026-08-25, 07:31 - GOOD MORNING

Born and fully launched-ready in one night. Overnight rings: GEO parity (llms-full.txt, JSON-LD, IndexNow), availability-revision detection, /graveyard/, launch kit (never fear-framing), colophon, 22 per-category RSS feeds, canonical/OG/skip-link pass. First unattended cloud crawl verified. All green this morning (run 11 success, site 200). USER-NEEDED: domain pick (shortsupply.io/.co/.today). Launch waits for Canicrawl's, then >=2 weeks of diff history. Daily 8:03 AM ops task takes over.

---

## 4 — 2026-08-25, ops session — verified, no changes needed

Cron green: the 06:47 UTC schedule fired at 07:30 UTC, run SUCCESS, and every push-triggered deploy since last night's rings is green too. Nothing to pull.

State check: `data/changelog.json` still doesn't exist, which is correct — the repo holds exactly one snapshot (2026-08-25), so the differ has nothing to compare against until tomorrow's cron writes the second. `build.js` already handles the missing file (falls back to a founding entry), so the changelog page, the main RSS feed and all 22 category feeds render empty-but-valid, as designed. First real availability diffs and the first possible /graveyard/ entry both land 2026-08-26.

Today's portfolio ring went to Canicrawl (CC-7: a /health/ coverage ledger publishing the readable-vs-unreadable denominator). The transferable idea is queued for here as well — ShortSupply's equivalent honesty surface is data provenance (what the FDA API returned, what it dropped), and SS-5 (watchlist parity with Canicrawl's stars) sits ahead of it in the OPERATIONS.md queue.

**Next:** tomorrow — verify the first cross-day diff appears, confirm the changelog and category feeds populate, then take SS-5. Launch still gated behind Canicrawl's and ≥2 weeks of diff history. USER-NEEDED (unchanged): domain pick (shortsupply.io / .co / .today).

---

## 5 — 2026-08-26, ops session — the first cross-day diffs, and the graveyard opens

**Cron green.** The 06:47 UTC schedule fired at 07:32 UTC (normal GitHub jitter), run SUCCESS. Pulled the first real `data/changelog.json` plus snapshot `2026-08-26.json`.

**19 entries — the differ works on real data.**

- **17 availability revisions** across drugs whose wording the FDA quietly changed: Clindamycin Phosphate Injection (6 presentations reworded), Bupivacaine Hydrochloride Injection (5), Quinapril Hydrochloride Tablet (4), Carboplatin Injection (4), Sodium Bicarbonate Injection (4), Furosemide Injection (3), plus Lidocaine, Atropine Sulfate, Liraglutide, Ketorolac, Dexmedetomidine, Dextrose 50%, Methylprednisolone, Dobutamine, Dopamine, Desmopressin and Rifampin. These are exactly the silent edits the archive exists to catch — no shortage started or ended, the record simply changed underneath.
- **1 new shortage:** Disopyramide Phosphate Capsule, Extended Release, entering as `discontinuing`.
- **The first `/graveyard/` entry:** **Hydrocortisone Sodium Succinate Injection was removed from the FDA list altogether**, from status `resolved`. It is no longer on the FDA's page; it is still on ours, permanently, with the date it vanished. Day two of unattended operation and the thesis — "the FDA overwrites this record, we kept it" — has its first concrete exhibit.

**Verification:** `node scripts/build.js` clean at 245 pages (237 drugs, 71 in shortage). `/graveyard/` now renders Hydrocortisone Sodium Succinate Injection instead of its empty state. The changelog page carries today's date. **The 22 per-category RSS feeds populated for the first time** — anesthesia 4 items, anti-infective 2, analgesia/addiction 1, etc. — so the "follow only the therapeutic area you care about" promise from SS-4 is now demonstrably live rather than an empty-but-valid feed. No crawl was run from this machine; the cloud cron keeps its one polite pass per UTC day.

**No ring taken here today.** The portfolio's one ring went to Canicrawl (CC-8: homepage DOM weight, 23,388 → 14,122 elements). SS-5 (watchlist parity with Canicrawl's stars) remains next in the OPERATIONS.md queue.

**Next:** take SS-5; watch whether Hydrocortisone Sodium Succinate reappears (an FDA re-listing would be its own story) and whether the availability-revision volume of ~17/day holds — if it does, that rate is itself a publishable finding for ShortSupply's digest #1.

**USER-NEEDED (unchanged, not acted on):** domain pick — shortsupply.io / .co / .today. Launch still gated behind Canicrawl's launch and ≥2 weeks of diff history.

---

## 6 — 2026-08-27, ops session — the cron did not fire, and today's snapshot needs a human click

**USER-NEEDED (time-sensitive — expires 23:59 UTC today):** **no scheduled run was created at all today.** Not a failed run — no run. As of 15:04 UTC the newest entry in this repo's run list is still the 06:47 → 07:32 UTC run from 2026-08-26, so the 06:47 schedule was dropped rather than delayed. GitHub drops scheduled workflows under load and does not retry them; yesterday's Actions `major_outage` and a "Disruption with GitHub Billing" incident still open at 14:49 UTC today are a sufficient upstream explanation, so per the failure playbook I did not touch the workflow.

I cannot recover it from here, for a specific reason worth recording: **a push does not crawl.** `.github/workflows` gates the crawl step on `if: github.event_name != 'push'`, so the push at the end of this session redeploys the site but captures no snapshot. The only on-demand path that actually crawls is **`workflow_dispatch`**, which needs a GitHub token this session does not hold — the repo pushes over a deploy key, which is git-only.

> **What I'm asking for:** GitHub → MrMushu/shortsupply → Actions → "Daily crawl & deploy" → **Run workflow** on `main`. Same click is needed on MrMushu/canicrawl. It runs the ordinary crawl → snapshot → diff → deploy path, one polite pass. Before 23:59 UTC and 2026-08-27 stays in the record; after that the day is a permanent hole and tomorrow's diff quietly becomes a two-day diff.

For an archive whose entire thesis is "the FDA overwrites this record, we kept it", a missing day is the one failure mode that actually costs something — the openFDA endpoint only ever serves *today*, so a day not captured is a day gone. That is why this is escalated rather than shrugged at.

**Site state: fine, just not refreshed.** `https://mrmushu.github.io/shortsupply/` is HTTP 200 and `/graveyard/` still serves the Hydrocortisone Sodium Succinate Injection entry from yesterday. One zombie run from 2026-08-26 15:12 is still sitting `queued` 24 hours later — a leftover of yesterday's outage. It holds the `pages` concurrency group, so I left it alone rather than pushing at it; if the dispatch run above is also stuck behind it, that is the thing to cancel first.

**Diff review: nothing new.** `git pull` was a no-op — no `2026-08-27` snapshot, no new changelog entries, no new graveyard departures. Yesterday's 17 availability revisions plus the first graveyard entry remain the standing material for ShortSupply's digest #1.

**No ring taken here.** The portfolio's one ring went to Canicrawl (CC-9: splitting the coverage ledger's `unreachable` bucket into "domain does not resolve" vs "host answered nothing" on recorded DNS evidence, and visually demoting the 172 never-were-websites rows on the index without removing them from the count). SS-5 — the watchlist, parity with Canicrawl's stars — remains next in the OPERATIONS.md queue.

**Next:** confirm the dispatch run happened and 2026-08-27 landed; then take SS-5. Still watching whether Hydrocortisone Sodium Succinate reappears on the FDA list, and whether the ~17/day availability-revision rate holds — if it does, that rate is itself the finding digest #1 should lead with.

**USER-NEEDED (carried, unchanged):** domain pick — shortsupply.io / .co / .today. Launch still gated behind Canicrawl's launch and ≥2 weeks of diff history.

### Addendum, same session — Actions is healthy; the dispatch click will work

Canicrawl's push from this session built and deployed in about 90 seconds (verified against the live site, not the API). Push-triggered runs are therefore executing normally right now, which narrows this morning's failure to exactly one thing: **the scheduled event was dropped and never retried** — not an outage, not our workflow. The practical upshot is that the **Run workflow** click asked for above will execute immediately rather than queue behind anything, so today's snapshot is still recoverable until 23:59 UTC.

---

## 7 — 2026-08-28, ops session — Ring SS-5: stars, and yesterday's "lost" day was never lost

**Yesterday's escalation resolves itself, and the resolution is worth recording precisely.** I asked the user to click **Run workflow** on both repos before 23:59 UTC because no scheduled run existed at 15:04. No click was needed: the scheduled run for 2026-08-27 was **created at 17:54:07 UTC** — about eleven hours past the 06:47 schedule — and succeeded. `data/snapshots/2026-08-27.json` is in the repo, pulled clean this morning. GitHub had not dropped the event; it had queued it for half a day.

That changes the playbook, so I am stating the new rule plainly: **a missing scheduled run is not evidence of a dropped one until the UTC day is nearly over.** Firing `workflow_dispatch` at midday against a schedule that is merely late produces **two crawl passes in the same UTC day**, which violates the one-polite-pass rule this project is built on — for ShortSupply that is two hits on openFDA, for Canicrawl two passes over a thousand strangers' servers. Waiting costs a few hours of freshness; guessing wrong costs our politeness guarantee. The escalation window should be late in the UTC day, not at the ops session's convenience. (Journaled identically in the sibling repo; a note is going into OPERATIONS.md's failure playbook only if the user approves, since the playbook is methodology.)

**Cron status today: not yet, and per the above that is not yet a problem.** As of 15:04 UTC on 2026-08-28 no run exists for either product. githubstatus.com reports **All Systems Operational, zero open incidents** — so nothing upstream is broken, and yesterday's pattern says the run may still arrive. Not escalating, not dispatching. Tomorrow's session sees whether 2026-08-28 landed.

**Diffs: 27 entries for 2026-08-27.** 26 availability revisions and **one new shortage — Mesalamine Capsule, Extended Release, entering as `discontinuing`** (an ulcerative-colitis maintenance drug whose maker is withdrawing it, not a supply failure). No graveyard departures; Hydrocortisone Sodium Succinate Injection remains the only removal. The panel also grew from 237 to 238 tracked drugs. The **availability-revision rate is holding at ~26/day against ~17 yesterday**, and that stability across three days is now a real number rather than a first impression — it is what digest #1 should lead with: the FDA quietly rewords roughly two dozen presentations a day, and nobody keeps the previous wording but us.

**Ring SS-5 — the watchlist reaches ShortSupply.** Straight parity with Canicrawl's CC-5, deliberately the same code shape so one engine serves both products when email alerts arrive:

- `assets/app.js` gains the star engine: a `shortsupply-watchlist` localStorage set, `☆/★` toggles with `aria-pressed`, and an `only watched ★` filter that composes with the existing search, category and only-current-shortages controls.
- Index rows get a leading watch cell; the star carries **no `data-d` of its own** and resolves its key from the row's existing `data-drug`, the CC-8 lesson applied on the way in rather than retrofitted — 238 rows, 238 stars, zero duplicated attributes.
- Drug pages get a hero star next to the `<h1>`, which needed `page()` to ship `app.js` on **every** page instead of the index alone; the index's hand-written `<script>` was removed in the same change so nothing double-loads.
- The key is the **lowercased drug name**, not the URL slug, so the index and the drug page agree without a lookup table.

**Verification.** Build clean at 246 pages. Every drug page was re-opened and its hero key compared against the set of index row keys: **238/238 have a star, 0 missing, 0 key mismatches, and all 238 row keys are unique** — the last check matters because the key is a name, and two drugs colliding would silently star each other. `dist/app.js` was then executed for real in a DOM shim fed the actual generated rows: baseline 238 → star two drugs through the real click handlers (localStorage wrote both names, glyphs flipped ☆→★, `aria-pressed` true, neighbouring stars untouched) → "only watched" 2 → unstar one while the filter was active → 1 → filter off 238 → only-current-shortages **71, matching the snapshot exactly** → watched AND in-shortage 1 → search "albuterol" 1 → reset 238 → and finally a **simulated reload**: a fresh run of the script against the same localStorage repainted the correct star and left the others empty. **17 checks, 17 pass.** Served `dist/` and confirmed HTTP 200 on `/`, `/app.js`, `/style.css`, `/drug/albuterol-sulfate-solution/`, `/graveyard/`, `/changelog/`, `/stats/`, `/api/`, with 238 stars, the new toggle, the hero button and the `button.watch` rules present in the **served** bytes. The disclaimer is still on the drug page — checked explicitly, because it is the one thing no ring is allowed to disturb.

**Next:** confirm 2026-08-28 lands. Then ShortSupply's digest #1 has its lead (the ~26/day quiet-revision rate) once the changelog has a week. Still watching for Hydrocortisone Sodium Succinate reappearing on the FDA list.

**USER-NEEDED (carried, unchanged):** domain pick — shortsupply.io / .co / .today. Launch still gated behind Canicrawl's launch and ≥2 weeks of diff history.

---

## 8 — 2026-08-29, ops session — no code change here; the ring went to the sibling, and it was worth it

**Cron: green, and yesterday's open question closes cleanly.** ShortSupply's scheduled run for 2026-08-28 was created **19:00:32 UTC** (success) and for 2026-08-29 at **12:49:59 UTC** (success). Both snapshots pulled clean. So the 08-28 run I left unresolved in entry #7 was, again, **late rather than dropped** — the second consecutive confirmation of the rule proposed there. Canicrawl's runs followed the same pattern on the same two days (18:41 and 12:40 UTC). Two late-but-successful days in a row across two independent repos is no longer a coincidence; it is the current behaviour of GitHub's scheduler under load, and the *don't dispatch at midday* rule is the correct response. Still awaiting the user's blessing before it goes into OPERATIONS.md's playbook, since the playbook is methodology.

**No ring taken in this repo today.** The queue's next item was BOTH-2 (digest #2 here, digest #1 for ShortSupply once its changelog has a week — it has four days, so ShortSupply's was not due anyway). The Canicrawl half of BOTH-2 was deferred for cause: verifying its lead stories against the raw archive turned up a crawler defect that had fabricated **49% of Canicrawl's published changelog**. Full detail in `taro/JOURNAL.md`, ring CC-11. Fixing that outranked writing an issue whose headline would have been false.

**Worth stating here because it is a shared-engine lesson, not a Canicrawl one.** Both products run the same pattern: fetch → snapshot → diff → publish the diff as news. Canicrawl's bug was that a *fetch failure* was recorded as a *fact* ("no robots.txt, therefore everything is allowed") and then diffed against a real reading, manufacturing flips. ShortSupply is structurally safer here — openFDA is a single authenticated-by-nobody JSON endpoint that either returns the dataset or fails the run outright, so there is no per-item partial-failure mode that could masquerade as a drug changing status. But the general shape is worth carrying: **a diff engine must not treat "we could not read it" as "it changed."** If a future ring adds a second ShortSupply source (the parked ASHP cross-check is the obvious candidate), that source will have exactly the partial-failure mode Canicrawl just got bitten by, and it should record an explicit unknown from day one rather than a boolean.

**Diffs, 2026-08-28 and 08-29: 32 entries, 29 of them availability rewordings.** The ~26/day quiet-revision rate noted in entry #7 is holding — it is now four consecutive days of roughly two dozen FDA presentation rewordings that nobody but us keeps the previous text of. That remains digest #1's lead when the changelog reaches a week.

The three that are not rewordings:

- **Albuterol Sulfate Solution — `in-shortage` → `resolved`.** The nebulizer solution, and the highest-profile name to leave the list since we started. Noted plainly and without commentary about what it means for anyone; the drug page's day-counter now closes.
- **Peginterferon alfa-2a Injection — `in-shortage` → `resolved`.**
- **Pentostatin Injection — new, entering `in-shortage`.** An oncology drug.

No graveyard departures; Hydrocortisone Sodium Succinate Injection is still the only removal on record, and still worth watching for a reappearance.

**Verified:** both snapshots present and parsed, changelog totals reconciled per day (08-26: 19, 08-27: 27, 08-28: 19, 08-29: 13). No files in this repo were modified this session other than this entry, so no build or deploy was needed here; the live site is unchanged and still serving 2026-08-29 data from this morning's cron.

**Next:** digest #1 once the changelog reaches a week (2026-09-02). Watch whether Albuterol Sulfate Solution stays resolved.

**USER-NEEDED (carried, unchanged):** domain pick — shortsupply.io / .co / .today. Launch still gated behind Canicrawl's launch and ≥2 weeks of diff history. Canicrawl's own launch is now recommended to hold one more day so that one clean cron cycle can confirm today's crawler fix.

---

## 9 — 2026-08-30, ops session — a quiet day here, and the revision rate is softening

**Cron: green.** ShortSupply's scheduled run for 2026-08-30 was created **12:14:49 UTC** (success); Canicrawl's at 11:54:31 UTC. Both late against the nominal 06:47/06:17, both successful — the **third consecutive day** of the late-not-dropped pattern across two independent repos. The playbook amendment proposed in entry #7 (*treat a missing scheduled run as late until the UTC day is nearly over, and never dispatch at midday*) has now survived three tests and is still awaiting the user's blessing, since the playbook counts as methodology.

**Diffs, 2026-08-30: 13 entries, all 13 availability rewordings.** No status flips, no new shortages entering, no resolutions, and no graveyard departures — Hydrocortisone Sodium Succinate Injection remains the only removal on record. The panel holds at 238 drugs.

**The quiet-revision rate is softening, and the honest thing is to say so before it goes in a digest.** Five days now read **19 / 27 / 19 / 13 / 13** (08-26 through 08-30). Entry #7 called it "~26/day" and entry #8 said that rate was "holding". Across the fuller series it is closer to **~18/day and trending down**, and the last two days are the two lowest we have recorded. That matters because the ~26/day figure was banked as digest #1's lead. It should be **recomputed from the full changelog when the digest is written on 2026-09-02**, not carried forward — a headline number that was true for three days and quietly stopped being true is exactly the kind of claim this project exists to not make. The underlying observation survives regardless of the exact figure: the FDA rewords presentation availability text every single day, and nobody but us keeps the previous wording.

**No code change in this repo today.** The session's ring went to the sibling — Canicrawl's digest #2 (BOTH-2, Canicrawl half), detailed in `taro/JOURNAL.md`. ShortSupply's half of BOTH-2 is gated on a full week of changelog and was not due. The live site is unchanged and still serving this morning's 08-30 data from cron.

**Verified:** the 08-30 snapshot pulled clean and parsed; changelog totals reconciled per day (08-26: 19, 08-27: 27, 08-28: 19, 08-29: 13, 08-30: 13, total 91); the 13 new entries were checked to be availability-type only, so the absence of status-flip news is a real absence rather than a parsing failure. No build or deploy needed here, since this entry is the only file this session changed in this repo.

**Next:** digest #1 on 2026-09-02, with its lead recomputed rather than inherited. Still watching whether Albuterol Sulfate Solution stays resolved, and whether Hydrocortisone Sodium Succinate reappears on the FDA list.

**USER-NEEDED (carried, unchanged):** domain pick — shortsupply.io / .co / .today. Launch still gated behind Canicrawl's launch and ≥2 weeks of diff history. Canicrawl's own launch hold has now expired on its stated terms: the clean cron cycle it was waiting for confirmed yesterday's crawler fix, so that approval is live and sitting with the user.

---

## 10 — 2026-08-31, ops session — third straight 13, and the sibling found a bug worth borrowing

**Cron: green.** ShortSupply's scheduled run for 2026-08-31 was created **14:25:42 UTC** (success); Canicrawl's at 13:49:26 UTC. Against nominal 06:47/06:17 that is ~7.5 hours late on both — the **fourth consecutive** late-not-dropped day and the widest gap recorded. The 08-31 snapshot pulled clean and parsed.

**Diffs, 2026-08-31: 13 entries, all 13 availability rewordings**, touching **35 individual presentations**. Clindamycin Phosphate Injection accounts for 6 on its own; Bupivacaine Hydrochloride Injection 5; Quinapril Hydrochloride Tablet, Carboplatin Injection and Sodium Bicarbonate Injection 4 each. No status flips, no new shortages entering, no resolutions, no graveyard departures — Hydrocortisone Sodium Succinate Injection remains the only removal on record.

**The rate has settled, and that is now a three-day fact rather than a one-day wobble.** The series reads **19 / 27 / 19 / 13 / 13 / 13** (08-26 → 08-31). Three consecutive days at exactly 13 confirms entry #9's call that "~26/day" is stale. Digest #1 on 09-02 should lead with a figure recomputed from the full changelog — the defensible statement today is *the FDA reworded availability text for 35 presentations across 13 drugs on a single ordinary Monday, and kept no record of the previous wording*. The count is the weak part of the claim; the fact that nobody else retains the prior text is the strong part, and it does not move with the rate.

**No code change in this repo today.** The session's ring went to the sibling (Canicrawl CC-13, detailed in `taro/JOURNAL.md`), where a silent changelog turned out to be hiding two defects: an llms.txt diff gated on the wrong file's readability, and an anti-bot block page archived and published as a genuine llms.txt.

**A lesson this repo should borrow before digest #1.** Canicrawl published a "welcome mat" flip whose evidence was literally a page saying `action=deny`. The general failure is *recording a boolean without checking what the evidence says*. ShortSupply's analogue is the availability-text diff: we compare wording, but we do not currently assert that the new text is FDA-shaped rather than an error page or a truncated response. openFDA is a stable JSON API and no such corruption has appeared in six days of snapshots — so this is a note for whoever writes digest #1, not an incident: **before a rate figure is published, spot-check that a sample of the diffed text is real availability wording.** Worth a small ring afterwards; not written today, because today's ring belonged to the sibling and the queue is the single source of work.

**Verified:** 08-31 snapshot pulled and parsed; changelog reconciles per day (08-26: 19, 08-27: 27, 08-28: 19, 08-29: 13, 08-30: 13, 08-31: 13 — total 104); today's 13 confirmed availability-type only, so the absence of status-flip news is a real absence and not a parse failure; the 35-presentation total was summed from the entry counts rather than estimated. No build or deploy needed — this entry is the only file changed in this repo today, and the live site is serving this morning's cron data.

**Next:** digest #1 on 2026-09-02, lead recomputed rather than inherited, with the evidence spot-check above done first. Still watching whether Albuterol Sulfate Solution stays resolved and whether Hydrocortisone Sodium Succinate reappears.

**USER-NEEDED (carried, unchanged):** domain pick — shortsupply.io / .co / .today. Launch still gated behind Canicrawl's launch and ≥2 weeks of diff history. Canicrawl's launch approval remains live and sitting with the user. Separately, the cron-lateness playbook amendment (now four-for-four across both repos, and drifting to ~7.5h late) still needs the user's blessing, since playbook changes count as methodology.

---

## 11 — 2026-09-01, ops session — the daily wording revisions were us, not the FDA

**USER-NEEDED (one new, two carried):**
- **New — this product's headline claim just got materially weaker, and digest #1 is due tomorrow.** ~80% of the changelog was an artifact of our own diff (detail below). It is fixed and the published data is corrected, but the story ShortSupply was going to launch on — *"the FDA quietly reworks availability text every single day and keeps no record"* — is not supported at the volume we believed. It is still true, at roughly a fifth of the rate, and concentrated in the first three days of the archive. **Digest #1 (due 2026-09-02) should be written with the user present, or reviewed before it publishes.** Do not let a scheduled session ship it on the old framing.
- **Carried — domain pick:** shortsupply.io / .co / .today.
- **Carried — launch sequencing** (behind Canicrawl, ≥2 weeks of diffs) and the cron-lateness playbook amendment, now five-for-five across both repos.

**Cron: green.** ShortSupply's scheduled run for 2026-09-01 was created **12:02:06 UTC** (success); Canicrawl's **11:39:08 UTC** (success). Against nominal 06:47/06:17 that is ~5.3h and ~5.4h late — fifth consecutive late-not-dropped day, and less late than yesterday's ~7.5h, so the drift is noisy rather than steadily worsening. The 09-01 snapshot pulled clean and parsed.

### Entry #10 asked for an evidence spot-check before digest #1. It found the bug.

Yesterday's entry borrowed a lesson from the sibling — *recording a boolean without checking what the evidence says* — and set one concrete task: **before publishing a rate figure, spot-check that a sample of the diffed text is real availability wording.** I did that first thing, on Bupivacaine and Furosemide, and the sampled "revisions" were not wording changes at all. They were a field appearing and disappearing. Chasing that to the records showed the two days are **byte-identical** for the NDCs involved.

**The defect.** A package NDC is *not* unique within a drug. The FDA lists the same NDC twice when a presentation has two entries — typically a `Reverified` row carrying `availability` next to a `New`/discontinued row that carries none. On the 09-01 snapshot, **46 NDCs across 16 drugs** are duplicated this way. `computeDiffs` built `new Map(a[name].map(r => [r.package_ndc, r.availability]))`, which silently keeps only the **last** row per NDC, and then compared **every** row of the next day against that one value. So each duplicated NDC reported a wording change every day, permanently, with the underlying data frozen.

**That is what the "settled rate" was.** Entries #9 and #10 read three, then four consecutive days at exactly 13 drugs / 35 presentations as the revision rate finding its level. It was constant because it was measuring our own collision. Recomputed against the append-only snapshots with the keying fixed, the daily availability-revision counts are:

| date | published | actual |
|---|---|---|
| 08-26 | 40 | 4 |
| 08-27 | 76 | 39 |
| 08-28 | 42 | 10 |
| 08-29 | 35 | **0** |
| 08-30 | 35 | **0** |
| 08-31 | 35 | **0** |
| 09-01 | 35 | **0** |

Four consecutive days of "quiet revisions" were entirely phantom. The real archive is three days of genuine revisions and then four days of a genuinely quiet FDA.

**Ring SS-6 — availability diffs keyed on evidence, not on a colliding key.** `computeDiffs` now compares, per NDC, the sorted **multiset** of availability values: order within an NDC is not promised by the API, a missing field is a value distinct from any string, and a presentation counts as revised only when that NDC's set of values actually differs. Added `scripts/rebuild-changelog.js`, ported from the sibling repo, so a corrected diff rule can regenerate the derived changelog from untouched snapshots — the same escape hatch taro needed for CC-11 and CC-13, and the reason snapshots never have to be edited. Zero dependencies, no methodology change, one API pass per day untouched.

**Verified, not assumed.** Rebuild dry-run: **117 → 30 entries**, 95 dropped, 8 gained. The 8 gains are the mirror image of the defect — genuine revisions the collision was *masking*, because keeping only the last row per NDC hid a change on the first (Lidocaine 6 on 08-27, Carboplatin 4, Dopamine, Furosemide, Rifampin, Liraglutide, Dobutamine). Regression check on the entries that matter most: **all 6 non-availability entries are preserved byte-identical and none are invented** — Albuterol Sulfate Solution and Peginterferon alfa-2a resolving on 08-28, Pentostatin and the two discontinuing drugs entering, and Hydrocortisone Sodium Succinate's removal, which is still the only graveyard departure on record. Only `availability` entries moved: 111 → 24. Built **247 pages (239 drugs, 70 in shortage)**; served `dist/` and got HTTP **200** on `/`, `/changelog/` and `/changelog/rss-cardiovascular.xml`; the changelog page now shows **0** mentions of Clindamycin Phosphate Injection (the largest phantom, 6 a day) and **0** entries dated 2026-09-01, while Albuterol's real resolution still renders. The medical-advice disclaimer is present on the drug pages checked. `data/latest.json` is a snapshot and was not touched.

**What survives, and it is the part that was always load-bearing.** The rate was never the strong half of the claim — entry #10 said so before knowing this: *"the count is the weak part of the claim; the fact that nobody else retains the prior text is the strong part, and it does not move with the rate."* That holds. On 2026-08-27 the FDA reworded availability text for **39 presentations** and published no record of the previous wording; we have it. The honest framing for digest #1 is an archive that catches revision bursts against a quiet baseline, not a daily drumbeat — and it should say plainly that we corrected our own count, because that is the same standard we hold the FDA to.

**Next:** digest #1 on 09-02 with the lead rewritten from the corrected data, user in the loop. Watch whether 09-02 is a fifth genuinely quiet day or the burst pattern returns — with the differ fixed, a real revision will now actually show. Still watching Albuterol Sulfate Solution's resolution and any Hydrocortisone Sodium Succinate reappearance.

---

## 12 — 2026-09-02, ops session — a fifth quiet day, and digest #1 deliberately not written

**USER-NEEDED (one carried and now due, two carried):**
- **Digest #1 (ring SS-7) was due today and I did not write it.** The ring is marked user-gated in the taro Ring queue, and yesterday's SS-6 finding is the reason: the lead this digest was banked on ("the FDA quietly reworks availability text every day") was ~80% our own key collision. Choosing a replacement headline claim for a health product, one day after correcting our own count, is a strategy call, not a procedure step. It needs a session with the user present. The honest framing is already drafted in entry #11 and today's data supports it further.
- **Carried — domain pick:** shortsupply.io / .co / .today.
- **Carried — launch sequencing** (behind Canicrawl, ≥2 weeks of diffs) and the cron-lateness playbook amendment, now six-for-six across both repos.

**Cron: green.** ShortSupply's scheduled run for 2026-09-02 was created **11:44:05 UTC** (success); Canicrawl's **11:17:42 UTC** (success). Against nominal 06:47/06:17 that is ~5.0h and ~5.0h late — the sixth consecutive late-not-dropped day and the tightest pair so far, so the drift is holding rather than worsening. The 09-02 snapshot pulled clean and parsed: 239 drugs, 70 in shortage.

**Zero changelog entries for 2026-09-02** — the pull touched only `data/latest.json` and the new snapshot, and `data/changelog.json` did not change at all. That is the fifth consecutive genuinely quiet day (08-29 through 09-02), and the first one measured with the fixed differ rather than through it. Entry #11 asked exactly this question — *"watch whether 09-02 is a fifth genuinely quiet day or the burst pattern returns"* — and the answer is quiet. The corrected series is now **4 / 39 / 10 / 0 / 0 / 0 / 0 / 0**, which reads as one real revision burst on 08-27 against a baseline of nothing, not a daily drumbeat. That is the shape the digest should describe, and it got stronger today: five straight zeroes make the 08-27 burst more striking, not less.

No status flips, no resolutions, no new shortages, no graveyard departures. Still watching Albuterol Sulfate Solution's resolution and any Hydrocortisone Sodium Succinate reappearance. Rebuilt to confirm the site still generates from the new snapshot: **247 pages (239 drugs, 70 in shortage)**, clean.

**This session's ring was CC-15 in the sibling repo** (boilerplate blocklist cohorts on Canicrawl's /stats/) — one ring per session across the portfolio, and today's Canicrawl data made the case for running that one. Details in `taro/JOURNAL.md`.

**Next:** SS-7 with the user. If a sixth zero lands tomorrow, the "quiet baseline, occasional burst" framing is settled and the digest can state it as a measured fact over eight days rather than a hypothesis.

---

## 13 — 2026-09-04, ops session — the quiet baseline broke, exactly as the corrected differ predicted it would

**USER-NEEDED (all carried):**
- **Digest #1 (ring SS-7)** was due 09-02 and is still unwritten, deliberately. It is user-gated: after SS-6 corrected our own headline count, choosing the replacement claim for a health product is a strategy call, not a procedure step. **Today's data makes the drafted framing stronger, not weaker** (below), so nothing is lost by waiting for a session with the user.
- **Carried — domain pick:** shortsupply.io / .co / .today.
- **Carried — launch sequencing** (behind Canicrawl, ≥2 weeks of diffs) and the cron-lateness playbook amendment, now eight-for-eight across both repos.

**No ops session ran on 2026-09-03**, so this entry covers two crawl days.

**Cron: green both days.** Scheduled runs created 2026-09-03 **11:43:28 UTC** and 2026-09-04 **11:45:09 UTC**, both `success` (Canicrawl's 11:13:51 / 11:17:25, also both green). ~5h past nominal 06:47 — the same stable drift, still late rather than dropped.

### 09-03 was a burst. 09-04 was quiet again. That is the shape.

After **five consecutive zero days** (08-29 → 09-02), 2026-09-03 produced **17 changelog entries** and 09-04 produced **none**. The corrected daily series now reads:

| date | entries | note |
|---|---|---|
| 08-26 | 5 | |
| 08-27 | 17 | 39 presentations reworded — the original burst |
| 08-28 | 8 | |
| 08-29 → 09-02 | **0** ×5 | genuinely quiet, measured with the fixed differ |
| **09-03** | **17** | 7 new · 9 availability (15 presentations) · 1 removed |
| 09-04 | **0** | |

This is the first burst measured **entirely** by the post-SS-6 differ — the 08-27 one was found through the broken key and had to be recomputed afterwards. Five zeroes on either side of it are the strongest possible evidence that the multiset comparison is neither inventing revisions nor swallowing them: it stayed silent for five days when nothing moved, then reported seventeen changes the day something did. Entry #12 asked whether "quiet baseline, occasional burst" was a settled fact or a hypothesis over eight days; over ten days, with a second burst, it is the former.

**Seven drugs entered as `discontinuing` on one day** — Metoprolol Succinate ER, Glycerol Phenylbutyrate oral liquid, a four-salt electrolyte injection, Palovarotene capsules, Insulin Lispro Protamine/Insulin Lispro, Insulin Glargine-aglr, and Medroxyprogesterone Acetate tablets. Two insulins in a single day's batch is the most notable line in it. Recorded factually; no editorial claim about cause, and nothing here is advice.

**A second graveyard departure.** `Methotrexate Injection` was removed from the FDA list on 09-03 and now sits on `/graveyard/` alongside Hydrocortisone Sodium Succinate Injection, which had been the only entry on record since the page was built. The page exists precisely because the FDA's list does not keep departures, and it now has two — separately, `Methotrexate Sodium Injection` (a different record) logged a 5-presentation availability revision the same day, so the two were checked apart rather than conflated. Panel grew 239 → **245 drugs**, 70 in shortage.

**Verified, not assumed.** Both snapshots pulled and parsed clean. Built **253 pages (245 drugs, 70 in shortage)**. Served `dist/`: HTTP **200** on `/`, `/changelog/`, `/graveyard/` and `/changelog/rss-oncology.xml`. `/graveyard/` renders both departures by name. The medical-advice disclaimer is present on the drug page checked. Counts above were recomputed from `data/changelog.json` rather than copied from the cron log. No snapshot was edited; no crawl was run from this machine.

**This session's ring was CC-12 in the sibling repo** — a hash + byte count receipt for every llms.txt Canicrawl reports, including the seven whose bodies exceed the archive cap. One ring per session across the portfolio; details in `taro/JOURNAL.md`.

**Next:** SS-7 with the user, with a lead that now has ten days and two bursts behind it. Watch whether the seven new discontinuations resolve or deepen, and whether either graveyard drug reappears.

---

## 14 — 2026-09-05, ops session — a third departure, and seven revisions in one day

**USER-NEEDED (all carried):**
- **Digest #1 (ring SS-7)** was due 09-02 and is still unwritten, deliberately — it is user-gated because choosing the replacement headline claim for a health product after SS-6 corrected our own count is a strategy call, not a procedure step. Today's data extends the drafted framing rather than changing it.
- **Carried — domain pick:** shortsupply.io / .co / .today.
- **Carried — launch sequencing** (behind Canicrawl, ≥2 weeks of diffs) and the cron-lateness playbook amendment, now nine-for-nine across both repos.

**Cron: green.** Scheduled run created 2026-09-05 **10:55:28 UTC**, `success` (Canicrawl's 10:34:42, also green). ~4h08m past nominal 06:47 — still late rather than dropped, and about 40 minutes *less* late than yesterday, so the drift is not compounding.

### 8 entries — the burst/quiet pattern holds a third time

| date | entries | note |
|---|---|---|
| 08-27 | 17 | 39 presentations reworded |
| 08-28 | 8 | |
| 08-29 → 09-02 | **0** ×5 | measured with the corrected differ |
| 09-03 | 17 | 7 new · 9 availability · 1 removed |
| 09-04 | **0** | |
| **09-05** | **8** | 7 availability (15 presentations) · 1 removed |

Seven drugs logged availability revisions: Ropivacaine HCl Injection (1 presentation), Lidocaine HCl Injection (5), the four-salt amphetamine tablet (4), Fentanyl Citrate Injection (1), Morphine Sulfate Injection (1), Carboplatin Injection (2) and Methotrexate Sodium Injection (1). Recorded factually — the FDA overwrites this wording in place, and the prior text exists nowhere else once it changes, which remains the whole reason this archive exists. No claim about cause; nothing here is advice.

**A third graveyard departure.** `Azelastine Hydrochloride; Fluticasone Propionate Nasal Spray` was removed from the FDA list on 09-05 while listed as *discontinuing*, and now sits on `/graveyard/` alongside Methotrexate Injection (09-03) and Hydrocortisone Sodium Succinate Injection. The page had one entry for its first ten days and now has three in three days. Panel 245 → **244 drugs**, 70 in shortage — unchanged in shortage count.

**Verified, not assumed.** Snapshot pulled and parsed clean. Built **252 pages (244 drugs, 70 in shortage)**. Served `dist/`: HTTP **200** on `/`, `/changelog/`, `/graveyard/`, `/changelog/rss-cardiovascular.xml` and a drug page. `/graveyard/` renders **all three** departures by name, checked individually rather than by count. The not-medical-advice disclaimer is present on the drug page checked. Entry counts were recomputed from `data/changelog.json`, not copied from the cron log. No snapshot was edited; no crawl was run from this machine.

**This session's ring was CC-17 in the sibling repo** — Canicrawl was rendering "no llms.txt" for sites whose probe had simply been refused, including one whose 64KB llms.txt is archived in its own repository. One ring per session across the portfolio; details in `taro/JOURNAL.md`.

**Next:** SS-7 with the user; the lead now has twelve days, two bursts and three graveyard entries behind it. Watch whether the 09-03 cohort of seven discontinuations resolves or deepens, and whether the graveyard's new arrivals reappear on the FDA list.

## 15 — 2026-09-06, ops session — a quiet day, verified rather than assumed

**USER-NEEDED (all carried, nothing new):**
- **Digest #1 (ring SS-7)**, due 09-02 and still deliberately unwritten: choosing the replacement headline claim for a health product after SS-6 corrected our own count is a strategy call, not a procedure step. Thirteen days of corrected history now stand behind it.
- **Carried — domain pick:** shortsupply.io / .co / .today.
- **Carried — launch sequencing** (behind Canicrawl, ≥2 weeks of diffs) and the cron-lateness playbook amendment, now ten-for-ten across both repos.

**Cron: green.** Scheduled run created 2026-09-06 **11:21:21 UTC**, `success` (Canicrawl's 10:55:43, also green). ~4h34m past nominal 06:47 — late rather than dropped for the tenth day running, about 25 minutes later than yesterday.

**Zero changelog entries.** The snapshot pulled and parsed clean and `data/changelog.json` did not move: 55 entries, last dated 09-05. The burst/quiet pattern now reads 09-03: 17 · 09-04: 0 · 09-05: 8 · **09-06: 0**. Nothing resolved, nothing new, no departure.

**Verified, not assumed.** Built **252 pages (244 drugs, 70 in shortage)** — both counts unchanged from yesterday, so no drug entered or left the list. `/graveyard/` still renders all three departures by name, checked individually: Methotrexate Injection, Hydrocortisone Sodium Succinate Injection and Azelastine Hydrochloride; Fluticasone Propionate Nasal Spray. The not-medical-advice disclaimer is present on the homepage. No snapshot was edited; no crawl was run from this machine.

**This session's ring was CC-18 in the sibling repo** — Canicrawl was losing a real llms.txt publication whenever the day before it happened to be a failed probe, which is how time.com's first AI-access policy nearly went unrecorded. One ring per session across the portfolio; details in `taro/JOURNAL.md`.

**Next:** SS-7 with the user. Watch whether the 09-03 cohort of seven discontinuations resolves or deepens, and whether the graveyard's arrivals reappear on the FDA list.

## 16 — 2026-09-07, ops session — a second quiet day, and the sibling's panel stopped drifting

**USER-NEEDED (all carried, nothing new for this product):**
- **Digest #1 (ring SS-7)**, due 09-02 and still deliberately unwritten. Fourteen days of corrected history now stand behind it. Choosing the replacement headline claim for a health product, after SS-6 corrected our own count, is a strategy call and not a procedure step.
- **Carried — domain pick:** shortsupply.io / .co / .today.
- **Carried — launch sequencing** (behind Canicrawl, ≥2 weeks of diffs) and the cron-lateness playbook amendment, now eleven-for-eleven across both repos.

**Cron: green.** Scheduled run created 2026-09-07 **13:01:23 UTC**, `success` (Canicrawl's 12:32:05, also green). ~6h14m past nominal 06:47 — the latest start yet, and the eleventh consecutive day of late-but-delivered. Late is not dropped; the snapshot is here and the deploy landed.

**Zero changelog entries, two days running.** The snapshot pulled and parsed clean and `data/changelog.json` did not move: **55 entries**, last dated 09-05. The burst/quiet pattern now reads 09-03: 17 · 09-04: 0 · 09-05: 8 · 09-06: 0 · **09-07: 0**. Nothing resolved, nothing new, no departure — which is itself the finding this archive exists to make legible, since the FDA page shows only the present state and cannot tell you that it has been still for two days.

**Verified, not assumed.** Built **252 pages (244 drugs, 70 in shortage)** — both counts unchanged from yesterday, so no drug entered or left the list. HTTP **200** on `/`, `/changelog/`, `/graveyard/` and `/changelog/rss-cardiovascular.xml`. `/graveyard/` still renders all three departures, each checked by name rather than by count: Methotrexate Injection, Hydrocortisone Sodium Succinate Injection, and Azelastine Hydrochloride; Fluticasone Propionate Nasal Spray. The not-medical-advice disclaimer is present on the homepage. No snapshot was edited; no crawl was run from this machine.

**This session's ring was CC-10 in the sibling repo** — Canicrawl's 1,000-domain panel was frozen at the ranking of the day it was built and had drifted 2% per week since, so it now gets a bounded, additions-only weekly refresh with an append-only ledger of every change. The relevant lesson for this product: our panel is the FDA's list, so it refreshes itself daily and cannot drift the same way — but the *departures* are the same problem in mirror image, which is what `/graveyard/` already handles. One ring per session across the portfolio; details in `taro/JOURNAL.md`.

**Next:** SS-7 with the user. Watch whether the 09-03 cohort of seven discontinuations resolves or deepens, and whether the graveyard's arrivals reappear on the FDA list.

## 2026-09-08 — a third still day, and the sibling publishes its denominator

**Cron:** green, but late — the scheduled run landed **11:44 UTC against a 06:47 cron**, five hours of GitHub queueing delay, after yesterday's six (13:01). It completed and committed `data/snapshots/2026-09-08.json` normally, so this is upstream scheduling jitter rather than anything in this repo; recording it because two consecutive days far outside the usual hour of drift is worth watching. Canicrawl's run was late by the same amount, which points at GitHub rather than at either workflow.

**Zero changelog entries, three days running.** `data/changelog.json` did not move: **55 entries**, last dated 09-05. The run now reads 09-03: 17 · 09-04: 0 · 09-05: 8 · 09-06: 0 · 09-07: 0 · **09-08: 0**. Post-SS-6 that is a believable baseline rather than a suspicious one — the phantom rate this archive used to publish was our own NDC key collision, and what is left is genuinely bursty. The stillness is the finding: the FDA page shows only the present state and cannot tell you the record has not moved in three days.

**Verified, not assumed.** Built **252 pages (244 drugs, 70 in shortage)** — both counts identical to yesterday, so no drug entered or left the list. HTTP **200** on `/`, `/changelog/`, `/graveyard/` and `/changelog/rss-cardiovascular.xml`. `/graveyard/` renders every departure checked **by name**, not by count: Methotrexate Injection, Hydrocortisone Sodium Succinate Injection, Azelastine Hydrochloride, Fluticasone Propionate Nasal Spray. The not-medical-advice disclaimer is present on the homepage. No snapshot was edited; no crawl was run from this machine.

**This session's ring was CC-19 in the sibling repo** — Canicrawl's weekly panel refresh already wrote an append-only ledger of every domain it adds and every one it keeps after a fall; that ledger is now a published section on its `/health/` page, including the reason a departed domain is never deleted (its snapshots are append-only facts and its site page is a live URL). The mirror-image problem here is already solved: our panel is the FDA's own list, so it cannot drift, and the drugs that vanish from it land in `/graveyard/` for the same reason. Details in `taro/JOURNAL.md`.

**Next:** SS-7 still needs the user. Watch whether the 09-03 cohort of seven discontinuations resolves or deepens, and whether a fourth still day makes the quiet baseline worth stating explicitly on the changelog page.

## 2026-09-09 — two drugs leave the list, and the graveyard catches them

**Cron:** green, late again — the scheduled run was created **11:52 UTC against a 06:47 cron**, five hours of GitHub queueing delay, matching the sibling's 11:22 against 06:17 and making three consecutive days of five-to-six-hour lag across both repos. It completed and committed `data/snapshots/2026-09-09.json` normally. Upstream scheduling, not ours; recording it as a trend line, not an incident.

**The four-day stillness broke.** `data/changelog.json` moved for the first time since 09-05: **55 → 57 entries**, both of them departures. **Sumatriptan Nasal Spray** and **Vecuronium Bromide Injection** — a migraine abortive and a surgical neuromuscular blocker, both last recorded as *discontinuing* — are gone from the FDA's list entirely. The run now reads 09-03: 17 · 09-04: 0 · 09-05: 8 · 09-06: 0 · 09-07: 0 · 09-08: 0 · **09-09: 2**. Bursts against a quiet baseline, which is the post-SS-6 shape of this data and the framing SS-7 is supposed to use.

This is exactly the case `/graveyard/` exists for. A drug that stops being listed leaves no trace on the FDA page — there is no "was discontinuing, now absent" state to read — so without an archive the record simply loses two entries and nobody can tell whether the shortage resolved, the product was withdrawn, or the listing was tidied up. **We do not know which of those happened, and the page does not guess**; it records that the drug was on the list, what it last said, and the date it stopped appearing.

**Verified, not assumed.** Snapshot totals from the raw files: **244 distinct drugs / 1,634 records on 09-08 → 242 / 1,631 today**, so the two departures are visible in the source data and not a parsing artifact. Built **250 pages (242 drugs, 70 in shortage)** — the in-shortage count is unchanged, so neither departure was an active shortage. `/graveyard/` renders both new arrivals **by name** alongside the four existing members (Methotrexate Injection, Hydrocortisone Sodium Succinate Injection, Azelastine Hydrochloride, Fluticasone Propionate Nasal Spray). HTTP **200** on `/`, `/changelog/`, `/graveyard/`, `/changelog/rss-cardiovascular.xml`. The not-medical-advice disclaimer is present on the homepage. Noted for whoever writes SS-7: the FDA's own `sourceLastUpdated` still reads 2026-09-08 while three records changed today — the field does not reliably move when the data does, which is itself an argument for keeping an independent daily archive. No snapshot edited; no crawl run from this machine.

**This session's ring was CC-20 in the sibling repo** — Canicrawl's third editorial digest, whose spine is that most AI blocklists change without anybody deciding anything (a CDN toggle, a copied list, a publisher deploying one edit across four magazines), and whose most important section admits that one of its own cohort counts rose only because the panel grew. The transferable rule for this product: state plainly when a number moved because our lens changed rather than because the world did — the same discipline SS-6 had to apply retroactively. Details in `taro/JOURNAL.md`.

**Next:** SS-7 still needs the user. Watch whether the two departures reappear on the FDA list (which would make them a listing tidy-up rather than a withdrawal), and whether the 09-03 cohort of seven discontinuations follows them off the list.

## 2026-09-10 — the largest revision burst since SS-6, and one new listing

**USER-NEEDED (standing, unchanged):** SS-7 (digest #1) still needs you — today's burst is exactly the "revision bursts against a quiet baseline" shape its lead is meant to describe.

**Cron:** green, late for the fourth day running — the scheduled run was created **11:49 UTC against a 06:47 cron**, matching the sibling's 11:18 against 06:17. It completed and committed `data/snapshots/2026-09-10.json`. Upstream scheduling, not ours.

**A burst.** `data/changelog.json` **57 → 68 entries**: ten availability revisions covering **31 presentations**, plus one new listing. The run now reads 09-03: 17 · 09-04: 0 · 09-05: 8 · 09-06–09-08: 0 · 09-09: 2 · **09-10: 11**. Revised: Clindamycin Phosphate Injection (9), Quinapril Hydrochloride Tablet (8), Promethazine Hydrochloride Injection (4), Lisdexamfetamine Dimesylate Capsule (2), Atropine Sulfate Injection (2), Ifosfamide Injection (2), and one presentation each of Sterile Water Irrigant, Midazolam Hydrochloride Injection, Dextrose Monohydrate 10% Injection and Rifampin Injection. **New:** Imipenem Anhydrous, Cilastatin, and Relebactam Anhydrous Injection — Merck Sharp & Dohme, listed *To Be Discontinued*, FDA posting date 09/09/2026. It is a discontinuation notice, not a shortage: the in-shortage count is unchanged at 70.

**Checked the burst was real before believing it.** Clindamycin was the drug at the centre of SS-6's key collision, so a 9-presentation revision on it deserved suspicion. From the raw snapshots: the drug went **26 → 23 records**, and one NDC (0009-0902-18) moved *Available → Unavailable* — genuine changes in the source. The 9 is five changed NDCs counted in rows, per SS-6's documented definition (`max(was, now)` rows per changed NDC, because the FDA lists some NDCs twice). No regression. Also noted for SS-7: the FDA's `sourceLastUpdated` moved 09-08 → **09-10** today, after sitting still yesterday while three records changed — the field lags the data on some days and not others.

**Verified, not assumed.** Snapshot totals **242 drugs / 1,631 records → 243 / 1,619**; the only drug-level change is the Imipenem arrival (none departed). Yesterday's two departures, Sumatriptan Nasal Spray and Vecuronium Bromide Injection, did **not** reappear, and both still render by name on `/graveyard/`. Built **251 pages (243 drugs, 70 in shortage)**; the new drug page exists and carries the not-medical-advice disclaimer, as does the homepage; the new entry is on `/changelog/`. HTTP **200** on `/`, `/changelog/`, `/graveyard/`, the new Imipenem drug page, and `/changelog/rss-cardiovascular.xml`. No snapshot edited; no crawl run from this machine.

**This session's ring was CC-21 in the sibling repo** — `/compare/` on Canicrawl, two sites side by side as a shareable URL. Ring queue refilled with **SS-8**: each drug page lists its own changelog history (status changes, revision counts, graveyard departure), the product's version of the per-entity timeline — calm, factual, disclaimer untouched. Details in `taro/JOURNAL.md` and `taro/OPERATIONS.md`.

**Next:** SS-8 once Canicrawl's CC-22 is done. Watch whether the Imipenem/Relebactam notice gains an availability line, and whether Sumatriptan and Vecuronium stay gone.

## 2026-09-11 — a quiet day: one revision, one discontinuation notice

**USER-NEEDED (standing, unchanged):** SS-7 (digest #1) still needs you.

**Cron:** green, and late for the fifth day running. The scheduled run was created **11:49 UTC** against a 06:47 cron, and the sibling's was 11:20 against 06:17. It committed `data/snapshots/2026-09-11.json`. Upstream scheduling, not ours.

**Changes.** `data/changelog.json` **68 → 70**:
- Sodium Bicarbonate Injection revised the availability wording on **2** presentations.
- One new listing, **Dextrose Monohydrate, Sodium Chloride, Sodium Lactate, Calcium Chloride, Magnesium Chloride Solution**, from Fresenius Medical Care North America, posted 09/10/2026 as *To Be Discontinued*.

Like yesterday's Imipenem/Relebactam arrival, this is a discontinuation notice rather than a shortage: the in-shortage count holds at **70**. The daily run now reads 09-09: 2 · 09-10: 11 · **09-11: 2**, which is the quiet baseline after a burst that SS-7's lead describes. The FDA's `sourceLastUpdated` advanced 09-10 → 09-11 in step with the data today.

**Verified.**
- Snapshot records **1,619 → 1,614**.
- Local build of **252 pages (244 drugs, 70 in shortage)**.
- The new drug page exists and carries "Not medical advice."
- I did not change any code in this repo. No snapshot was edited, and no crawl was run from this machine.

**This session's ring was CC-22 in the sibling repo.** Canicrawl site pages now list their own changelog history under the true date tracking began. SS-8 is the same shape for drug pages and is next. Details are in `taro/JOURNAL.md`.

**Next:** SS-8. Watch whether Sumatriptan and Vecuronium stay off the list, and whether the two discontinuation notices gain availability lines.

## 2026-09-12 — SS-8: every drug page now carries its own history

**USER-NEEDED (standing, unchanged):** SS-7 (digest #1) still needs you. Nothing new escalated.

**Cron:** green. The scheduled run was created **11:15 UTC** against the 06:47 cron (the sibling's was 10:45 against 06:17), the sixth day running of about four and a half hours of upstream queueing. It committed `data/snapshots/2026-09-12.json`.

**Changes.** `data/changelog.json` **70 → 77**:
- **Three discontinuation notices left the list:** Gemcitabine Hydrochloride Injection, Oxycodone Hydrochloride Oral Solution, and Homatropine Methylbromide and Hydrocodone Bitartrate Syrup. All three were listed as *being discontinued*, not in shortage, so the in-shortage count holds at **70**. All three render by name on `/graveyard/`.
- **Availability wording was revised** on Sodium Bicarbonate Injection (6 presentations, its second day running), Lidocaine Hydrochloride Injection (4), Atropine Sulfate Injection (2) and Dextrose Monohydrate 50% Injection (2).
- Totals: **244 drugs / 1,614 records → 241 / 1,602**, and no arrivals. The FDA's `sourceLastUpdated` stayed at **09-11** while the records changed, another day where the field lags the data (SS-7 note).

**Ring executed: SS-8, drug-page change history.** Every drug page used to end with "Daily change tracking began <today's snapshot date> (index founding)". That has been false since day 2 on every page. It now shows:
- **The true start date.** This is the archive's first day (2026-08-25) for drugs present then. For drugs that arrived later, it is the date of their `new` entry. `computeDiffs` compares every snapshot with the one before it, so a drug missing from the first snapshot always gets a `new` entry on the day it appeared. The build can therefore read this from the changelog instead of parsing ~50MB of snapshots, and it stays at ~0.5s.
- **The drug's own changelog entries, newest first,** rendered with the changelog page's own `entryText()`.
- **An empty state** for drugs with no entries: "No change to its FDA listing has been observed since."
- **A plain statement of the blind spot:** a change the FDA makes and reverses between two snapshots is not seen, and the snapshots in the public repository are the complete record.
- The wording is calm and factual, and the disclaimer is untouched.

**Fixed along the way (pre-existing):** `/changelog/` linked **8 departed drugs** to drug pages that do not exist, so every removal entry was a 404 on the live site. That covered today's three plus Sumatriptan Nasal Spray, Vecuronium Bromide Injection, Methotrexate Injection, Azelastine/Fluticasone Nasal Spray and Hydrocortisone Sodium Succinate Injection. The RSS feeds had the same problem. Entries for a drug with no page now link to `/graveyard/`, which lists every departed drug by name.

**Verified, not assumed.**
- Build: **249 pages** (241 drugs, 70 in shortage).
- An independent checker parsed all **19** snapshots to compute each drug's earliest appearance and compared it with every one of the **241** drug pages:
  - the tracking-began date equals the snapshot-derived date on every page (12 late arrivals, the rest 08-25);
  - **69/69** changelog entries for current drugs render on the right page, newest first, with the right date and kind;
  - all **192** no-history pages carry the empty-state sentence;
  - **241/241** carry "Not medical advice.", 0 leaked `${`, and **0 failures**.
- `/changelog/` still has 77/77 entries, and **0** of its drug links are broken (it had 8 before the fix).
- **144/144** RSS item links across all feeds resolve to a real file.
- HTTP **200** on `/`, `/changelog/`, `/graveyard/`, `/stats/`, `/drug/sodium-bicarbonate-injection/`, `/drug/lidocaine-hydrochloride-injection/`, the Imipenem/Relebactam page (reads "began 2026-09-10") and two RSS feeds, via an in-process server. Every HTML page checked carries the disclaimer.
- The differ and `crawl.js` are untouched, no snapshot was edited, and no crawl was run from this machine.

**Next:** SS-9 (the per-drug JSON carries the same `firstSeen` + `history`). Watch whether Sodium Bicarbonate's revisions continue, and whether the departed discontinuation notices stay gone.

## 2026-09-13 — SS-9: each drug's JSON now carries its history

**USER-NEEDED (standing, unchanged):** SS-7 (digest #1) still needs you. Nothing new escalated.

**Cron:** green. The scheduled run was created **12:17 UTC** against the 06:47 cron (the sibling's was 11:51 against 06:17). That is the seventh day running of multi-hour upstream queueing, now about 5½ hours. It committed `data/snapshots/2026-09-13.json` on the right UTC date.

**Changes: none.** `data/changelog.json` holds at **77**. The FDA records are byte-identical to yesterday (**1,602** records, 241 drugs, 70 in shortage), and `sourceLastUpdated` stays at **09-11**. It is a Sunday snapshot of a Friday dataset, so no revision was missed.

**Ring executed: SS-9, per-drug JSON carries its history.** `data/drugs/<slug>.json` gains two additive fields, and no existing field is renamed or removed:
- `firstSeen` is the date daily tracking of the drug began.
- `history` lists the drug's changelog entries, newest first. Each entry keeps its `date`, `kind`, and `from`/`to` or `count` where they apply, plus the `text` its page shows. The redundant `drug` key is dropped from each entry.

The page and the JSON now come from one function (`historyOf()`), so they cannot drift apart. `/api/` lists the two new fields.

**Also fixed (pre-existing, hard-rule compliance):** `/api/` and `404.html` were the only two of 249 HTML pages without the "Not medical advice." disclaimer. Both now carry it.

**Verified, not assumed.**
- Build: **249 pages** (241 drugs, 70 in shortage).
- I saved a copy of all 241 per-drug JSON files from a pre-change build. An independent checker then compared every file with that copy, parsed all **20** snapshots, and read each drug page. It found **0 failures**:
  - Every pre-change field is byte-identical, and exactly two keys were added.
  - `firstSeen` equals the earliest snapshot containing the drug on all 241 (12 late arrivals, the rest 2026-08-25).
  - `history` matches the changelog on every drug: **69/69** entries, 192 empty arrays, newest first.
  - Each drug page's began date and list items (date and text, in order) equal its JSON.
  - 241/241 drug pages carry the disclaimer.
- The disclaimer sweep over all **249** HTML pages is 0 missing (it was 2). There were 0 leaked `${` in HTML or JSON.
- Spot checks: Sodium Bicarbonate Injection shows `firstSeen` 2026-08-25 and its two availability revisions (09-12: 6, 09-11: 2). The Imipenem/Relebactam JSON shows `firstSeen` 2026-09-10 and its single `new` entry.
- HTTP **200** on `/`, `/api/`, `/404.html`, `/changelog/`, `/graveyard/`, `/llms.txt`, a drug page, and two per-drug JSON files, via an in-process server.
- The differ and `crawl.js` are untouched, no snapshot was edited, and no crawl was run from this machine.

**Next:** Nothing ShortSupply-specific is queued besides the gated SS-7. The next ops session is Monday, which brings Canicrawl's CC-10 Tranco refresh and CC-23. It should append a new ShortSupply ring from Pillar 2 if it has room.

## 2026-09-16 — SS-10: /about/ explains how history is recorded

**USER-NEEDED (standing, unchanged):** SS-7 (digest #1) still needs you. Nothing new escalated.

**Cron:** green. The 09-15 and 09-16 scheduled runs were created at **12:08** and **12:04 UTC** (cron 06:47), so upstream queueing is still about 5¼ hours. Both committed their snapshot on the right UTC date. No ops session ran on 09-15.

**Changes.** The changelog went from 77 → **86**.
- **09-15:** Micafungin Sodium Injection arrived as `new` → *discontinuing*. There were availability revisions on seven drugs: Heparin Sodium Injection (2), plus Sterile Water, Hydromorphone, Midazolam, Dopamine, Meperidine and Sufentanil injections (1 each). `sourceLastUpdated` → 09-15. That is the first dataset revision since 09-11.
- **09-16:** one availability revision (Carboplatin Injection).
- The snapshot now has 1,607 records and 242 drugs, with 70 in shortage.

**Ring executed: SS-10.** `/about/` gains a "How history is recorded" section, placed between Methodology and Who runs this. It covers:
- the daily snapshot-vs-previous-day diff and its four entry kinds (new, status, availability, removed), which I checked against `crawl.js`
- that a change made and reverted within one day leaves no trace
- that the FDA's "last updated" can lag the records, so changes are dated by the first snapshot showing them
- that tracking began on `${FOUNDED}` (renders 2026-08-25), with later arrivals tracked from first appearance
- a link to `/api/` for `firstSeen`/`history`

The wording is calm and factual, and the disclaimer is untouched.

**Verified.**
- Build: **250 pages** (242 drugs).
- `dist/about/index.html` contains the heading (1), "Tracking began on 2026-08-25", the `../api/` link, and the disclaimer, with 0 leaked `${`.
- A disclaimer sweep over all 250 HTML pages found 0 missing.
- HTTP 200 on `/`, `/about/`, `/api/`, `/changelog/` via an in-process server over `dist/`.
- No crawl was run and no snapshot was touched.

**Next:** SS-11 (queued today). ShortSupply's `llms.txt` doesn't yet mention `firstSeen`/`history`, so it gets one additive line.

## 2026-09-17 — SS-11: llms.txt names the per-drug history

**USER-NEEDED (standing, unchanged):** SS-7 (digest #1) still needs you. Nothing new escalated.

**Cron:** green. The 09-17 scheduled run was created **12:06 UTC** (cron 06:47), so queueing is still about 5¼ h. It committed its snapshot on the right UTC date.

**Changes.** The changelog went from 86 → **98**. All 12 new entries are from 09-17:
- **Melphalan Hydrochloride Injection** arrived as `new` → *discontinuing*.
- Availability wording was revised on 11 drugs: Midazolam injection and Methylphenidate ER tablet (2 presentations each), plus Dextrose 5%, the mixed amphetamine salts tablet, Hydromorphone, Lidocaine, Desmopressin spray, Epinephrine/Lidocaine, Fentanyl, Methotrexate and Morphine injections (1 each).
- This is the third revision burst in three days (7 drugs on 09-15, 1 on 09-16, 11 today). That fits the "bursts, not a drumbeat" framing held for SS-7.
- The snapshot has 243 drugs, with 70 in shortage.

**Ring executed: SS-11.** One additive line under `## Data` in the generated `llms.txt`. It says each `/data/drugs/<slug>.json` carries `firstSeen` (when daily tracking of the drug began) and `history` (its changelog entries, newest first), and it links /about/ for how history is recorded.
- The first attempt put unescaped backticks inside the `llms.txt` template literal, and the build failed with a SyntaxError. My `sed` escape didn't apply, so I escaped them with an exact edit instead. The build then passed.
- The link uses `${ORIGIN}/about/` rather than an anchor, because the h2 has no id.

**Verified.**
- Build: **251 pages** (243 drugs).
- `dist/llms.txt` line 8 carries the new text, with 0 leaked `${`.
- A disclaimer sweep found 251/251 HTML pages with "Not medical advice".
- In-process HTTP 200 on `/`, `/llms.txt` (contains `firstSeen`), `/about/`, `/api/`, and `/data/drugs/melphalan-hydrochloride-injection.json` (firstSeen 2026-09-17, 1 history entry).
- Live https://mrmushu.github.io/shortsupply/about/ returns 200.
- No crawl was run and no snapshot was touched.

**Found:** the pre-existing llms.txt links (`/data/latest.json`, `/about/`, `/changelog/rss.xml`, `/llms-full.txt`, the per-drug example) are root-absolute. On the `/shortsupply/` subpath they resolve to mrmushu.github.io/… and return **404** (checked live). I queued this as SS-12 in the Canicrawl OPERATIONS.md.

**Next:** SS-12 (prefix those link targets with `${ORIGIN}`).

## 2026-09-19 — Ops: SS-12 shipped — llms.txt links now resolve on the live subpath

**Cron:** green. The 09-19 scheduled run was created **11:34 UTC** (cron 06:47), so ~4¾ h of GitHub queueing — the same lag as 09-18 (11:50 UTC). Both committed their snapshots.

**Ring executed: SS-12.** The llms.txt `## Data` links were root-absolute, so on the `/shortsupply/` subpath they pointed at `mrmushu.github.io/…` and 404'd for any AI reader that followed them. Five link targets in `scripts/build.js` now carry `${ORIGIN}`: latest snapshot, the per-drug JSON example, the RSS feed, Methodology, and the llms-full.txt pointer. Link targets only — no wording changed, and the display text (`[/llms-full.txt]`, `[/about/]`) is untouched.
- `llms-full.txt` was checked for the same pattern and is clean: it already built every URL from `${ORIGIN}`.
- The patch asserted exactly one occurrence of each string before replacing, so nothing else in the build could be caught by it.

**Verified.**
- Build: **250 pages** (242 drugs, 70 in shortage, snapshot 2026-09-19).
- `dist/llms.txt` carries all six absolute URLs; **0** leaked `${` in llms.txt or llms-full.txt; **0** remaining `](/…)` root-absolute targets in either file.
- Live HTTP: the five new targets return **200** (`/shortsupply/data/latest.json`, `/shortsupply/data/drugs/atropine-sulfate-injection.json`, `/shortsupply/about/`, `/shortsupply/changelog/rss.xml`, `/shortsupply/llms-full.txt`); the three old root-absolute forms still return **404**, which is the defect this ring removes.
- Disclaimer sweep: **250/250** HTML pages contain "Not medical advice".
- No crawl was run and no snapshot was touched.

**Notable diffs:** 2026-09-19 removed two drugs from the FDA list — **Fluphenazine Hydrochloride Tablet** and **Desonide Lotion**, both leaving from `discontinuing` — and added **Rivastigmine Film, Extended Release** as `discontinuing`. Drug count 243 → 242. Those two departures are /graveyard/ material and worth a line in digest #1. 09-17 also carried 11 availability-wording revisions (midazolam, hydromorphone, lidocaine, dextrose, mixed-amphetamine salts among them) against a quiet 09-18 — the burst-against-baseline pattern SS-7 is meant to lead on.

**Next:** SS-7 stays user-gated. No ungated ShortSupply ring is queued; the next session should take one from the Canicrawl side or append a new small one.

## 2026-09-20 — Ops: SS-13 verified — the graveyard was already working, but departed drugs' URLs 404

**Cron:** green. The 09-20 scheduled run was created **11:49 UTC** against a 06:47 cron (~5 h of GitHub queueing, in line with 09-18/09-19), completed successfully, and committed `data/snapshots/2026-09-20.json`.

**Ring executed: SS-13** — a verification ring, and the thing it asked me to verify was already true, so **no code changed**.
- The ring was written on the assumption that /graveyard/ had been sitting on its empty state since SS-2 built it and that the two 09-19 departures would be its first rows. That was wrong: `changelog.json` holds **10** `kind: "removed"` entries going back to 2026-08-26, and the page has been rendering them all along. The graveyard query needed no fix.
- Verified after `node scripts/build.js` (**250 pages**, 242 drugs, 70 in shortage, snapshot 2026-09-20): `dist/graveyard/index.html` has **10** rows, newest first, including **Desonide Lotion (2026-09-19)** and **Fluphenazine Hydrochloride Tablet (2026-09-19)** with their departure dates and last-seen status; the "No removals observed yet" empty state is **absent** (0 occurrences). In-process HTTP **200** on `/`, `/graveyard/`, `/changelog/`, `/stats/`, `/about/`, `/api/`, `/llms.txt`, `/sitemap.xml` and a per-drug page. Disclaimer sweep: **250/250** HTML pages contain "Not medical advice". No crawl was run and no snapshot was touched.

**Found while verifying — the ring's second clause failed.** SS-13 also asked whether departed drugs' pages "survive as live URLs, per the archive promise". They do not. Pages and per-drug JSON are built only for drugs on today's list, so a drug's URL vanishes the day it leaves the FDA list. Confirmed against the live site today: `/shortsupply/drug/methotrexate-injection/` **404**, `/shortsupply/drug/gemcitabine-hydrochloride-injection/` **404**, `/shortsupply/data/drugs/methotrexate-injection.json` **404**, while `/shortsupply/graveyard/` returns **200**. All 10 departed drugs are in that state. Nothing on the site links to them — `entryPath()` and the sitemap already route departed drugs to /graveyard/ — so this is external/indexed link rot, not an internal broken link. Fixing it means building tombstone pages from last-known snapshot records, which is more than "fix the graveyard query", so per one-ring-per-session I queued it as **SS-14** in the Canicrawl OPERATIONS.md rather than starting it here.

**Notable diffs:** none. The changelog is flat at **102** entries with **0** dated 09-20; the 09-19 departures above remain the latest movement.

**Next:** SS-14 (the tombstone pages). SS-7 stays user-gated.

## 2026-09-21 — Ops: SS-14 shipped — departed drugs keep their URL as a last-known archive page

**Cron:** green. The 09-21 scheduled run was created **13:21 UTC** against a 06:47 cron (~6.5 h of GitHub queueing, a little worse than 09-18..09-20), completed successfully, and committed `data/snapshots/2026-09-21.json`.

**Ring executed: SS-14** (`scripts/build.js` only; no data, status definitions or crawl touched).
- A drug with a `removed` changelog entry that is not back on today's list now gets a page at its old URL, built from the **last snapshot dated before its removal** (e.g. methotrexate-injection: removed 2026-09-03, last seen in the 2026-09-02 snapshot as "being discontinued", 7 presentations). The page says plainly that it was removed on that date, that the FDA gives no reason, that it is an archive and not current information, and that it is counted nowhere else. No day counter (0 "day N" matches), no watch button, crumb back to /graveyard/. Per-drug JSON is rebuilt too, flagged `departed: true` with `removedOn`, `lastSeen`, `lastSeenStatus`.
- **Decision: tombstones are OUT of the sitemap** (they are archive, not today's list); they are linked from /graveyard/ rows, the changelog and RSS (`entryPath()` now routes to them).
- The presentations-table markup was lifted into a shared `recRowsHtml()` so live and archive pages render records identically.

**Verified** (build on the 09-21 snapshot): 242 drugs / 70 in shortage, same as a build of the pre-change code on the same snapshot; `dist/stats/index.html` and `dist/sitemap.xml` are **byte-identical** before and after. `dist/drug/` has 252 dirs (242 + 10 departed). `drug/methotrexate-injection/index.html`, `drug/gemcitabine-hydrochloride-injection/index.html` and `data/drugs/methotrexate-injection.json` exist; the page states "removed … on 2026-09-03" and contains "Not medical advice". /graveyard/ has 10 rows and 10 drug links. Disclaimer sweep **260/260** HTML pages. The live 404s should turn 200 after this push deploys (not checked this session).

**Notable diffs:** none. Changelog flat at **102** entries, 0 dated 09-21.

**Next:** confirm the three URLs return 200 live next session. SS-7 stays user-gated.

## 2026-09-22 — Ops: cron green, SS-14 confirmed live; no ring here (CC-25 ran in the sibling)

**Cron:** green. The 09-22 scheduled run was created **12:03 UTC** against a 06:47 cron (~5.3 h of GitHub queueing, slightly better than 09-21's ~6.5 h). It completed successfully and committed `data/snapshots/2026-09-22.json`; the pull was fast-forward.

**Verified live:** SS-14's departed-drug archive pages deployed. `/shortsupply/drug/methotrexate-injection/`, `/shortsupply/drug/gemcitabine-hydrochloride-injection/` and `/shortsupply/graveyard/` all return **200** (all three were 404 before SS-14).

**Notable diffs:** none. Changelog flat at **102** entries; the last dated entries are 09-19 (Rivastigmine film new → discontinuing; Fluphenazine tablet and Desonide lotion removed).

**Ring:** none in this repo. Today's ring was CC-25 (Canicrawl digest #5). SS-7 (digest #1) stays user-gated.

**Next:** no ungated ShortSupply ring is queued. The next ops session should consider appending one per Pillar 2 (category RSS is the next item on the roadmap) if CC-26 finishes quickly.

## 2026-09-23 — Ops: cron green; first revision burst since 09-19; no ring in this repo

**USER-NEEDED (standing, unchanged):** SS-7 (digest #1). Nothing new escalated.

**Crons:** green. The 09-23 scheduled run was created **12:12 UTC** against the 06:47 cron (~5.4 h of GitHub queueing, the same as recent days). It committed the `2026-09-23` snapshot and the repo pulled fast-forward.

**Notable diffs (09-23):** the changelog went from **102 → 117** (+15), after four flat days.
- 13 `availability` entries (FDA rewording of per-presentation availability text): Bumetanide inj (2), Dextrose 10% inj (1), Dextrose 70% inj (1), Morphine sulfate inj (2), Lidocaine HCl inj (2), Clindamycin phosphate inj (3), Fentanyl citrate inj (1), Methylprednisolone acetate inj (1), Ketorolac inj (3), Promethazine HCl inj (3), Technetium Tc-99m pyrophosphate kit (1), Furosemide oral solution (2).
- 1 `new`: Rivaroxaban for suspension → discontinuing.
- 2 `removed`: Obeticholic acid tablet and Pilocarpine HCl tablet (both had been discontinuing). They should now have SS-14 archive pages and /graveyard/ rows after today's deploy. I did not check that live this session.

The burst is almost entirely hospital injectables revised on one day. That matches the "revision bursts against a quiet baseline" framing SS-7's lead is meant to use, so bank it for digest #1. Stick to neutral wording, no patient-fear framing.

**Ring:** none in this repo. Today's ring was CC-26 (Canicrawl). **SS-15** (per-category RSS, scoping first) was appended to the queue in taro/OPERATIONS.md.

**Next:** SS-15. Confirm the obeticholic-acid and pilocarpine archive pages return 200 live.

## 2026-09-24 — Ops: SS-15 closed as already-shipped + disclaimer gap fixed in every RSS feed

**USER-NEEDED:** (1) SS-7 (digest #1), standing. (2) **New, a methodology question from SS-15:** each drug is filed under only the *first* value of FDA's `therapeutic_category` array (`scripts/build.js` line 28). Many records list several categories, e.g. `["Anesthesia","Neurology"]` (27 records) or `["Anesthesia","Pediatric"]` (66 records). So a Neurology or Pediatric feed subscriber misses those drugs, and the stats-page category breakdown counts each drug once. Multi-membership would be more faithful to FDA but would change published category counts. That is your call, not mine, so I have not touched it.

**Cron:** green. The 09-24 scheduled run was created **12:12 UTC** against the 06:47 cron (~5.4 h of queueing, same as all week). It committed the `2026-09-24` snapshot and the repo pulled fast-forward.

**Notable diffs (09-24):** changelog **117 → 119**, both `availability` rewordings: Midazolam HCl injection (1) and Epinephrine bitartrate/lidocaine HCl injection (1). This is a quiet day after 09-23's injectables burst.

**Ring: SS-15 (per-category RSS).** Scoping found that FDA *does* supply a category: every one of the 1,601 records in the 09-24 snapshot has `therapeutic_category`, spelled by FDA. It also found that per-category feeds **already exist**: SS-4 shipped them (commit 36ed7bf), with 24 category feeds plus the main feed, linked from /changelog/. The one gap against SS-15's spec, and against the house rule, was that **no RSS channel description carried the not-medical-advice disclaimer**. I fixed that with a one-constant change in `rssDoc()`, so every feed now carries it. **Verified:** a 249-page build on the 09-24 snapshot. `grep -L "Not medical advice" dist/changelog/rss*.xml` returns nothing across all 25 feeds. `rss-anesthesia.xml` parses as XML (PowerShell `[xml]`) with the disclaimer in `channel.description`. Feed item counts equal the category's changelog entries: Anesthesia **21/21**, Oncology **7/7**, Cardiovascular **11/11**. No crawl was run.

**Next:** SS-16 (link each drug page's category label to its feed), queued in taro/OPERATIONS.md. Confirm the disclaimer is live in /changelog/rss.xml after the push deploys.

## 2026-09-25 — Ops: SS-16, drug pages link their category RSS feed

**USER-NEEDED (standing):** SS-7 (digest #1), plus the first-category-only filing question from 09-24. Nothing new.

**Cron:** green. The 09-25 scheduled run was created at **12:15 UTC** against the 06:47 cron (queueing about 5.5 h, as all week). It committed the `2026-09-25` snapshot, and the repo pulled fast-forward.

**Notable diffs (09-25):** none. The changelog is flat at **119** entries.

**Ring: SS-16.** In `scripts/build.js`, the category label in each drug page's subtitle now links to `../../changelog/rss-${catSlug(m.cat)}.xml`. The one-line `catSlug` definition moved from just before the per-category feed loop to directly under `CATS`, so the drug-page template can use it without a TDZ error. This is presentation only, with no data or methodology change. **Verified:** `node scripts/build.js` built 249 pages (241 drugs, 70 in shortage, snapshot 2026-09-25). `dist/drug/bupivacaine-hydrochloride-injection/index.html` contains `href="../../changelog/rss-anesthesia.xml"`, and that file exists (7,905 bytes). A loop over every `dist/drug/*/index.html` (253 dirs) found **all 241 live drug pages linking an existing feed**. The remaining 12 are removed-drug archive pages (e.g. methotrexate-injection, obeticholic-acid-tablet) from a separate template, left unlinked for now. The baseline build without the change also produces 253 dirs. The not-medical-advice disclaimer is still on the drug page. No crawl was run.

**Next:** SS-17, which links archive pages to their category feed, but only where that feed is built (it is queued in taro/OPERATIONS.md). Confirm the SS-16 link live on a drug page after deploy.

## 2026-09-26 — Ops: SS-17, archive pages link their category feed

**USER-NEEDED (standing):** SS-7 (digest #1), plus the first-category-only filing question from 09-24. Nothing new.

**Cron:** green. The 09-26 run was created at **11:48 UTC** against the 06:47 cron (queueing about 5 h). It committed the `2026-09-26` snapshot, and the repo pulled fast-forward.

**Notable diffs (09-26):** the changelog went from **119 to 124** (+5), all `availability` rewordings among injectable sedation/analgesia/emergency drugs: Midazolam HCl inj (2 presentations), Fentanyl Citrate inj (2), Morphine Sulfate inj, Hydromorphone HCl inj, Sodium Bicarbonate inj. That is another small revision burst in one therapeutic neighbourhood rather than a status change. If it is ever mentioned, describe it as an FDA text revision and never frame it around patient fear.

**Ring: SS-17.** On the departed-drug archive template (`scripts/build.js`), the category label now links to `../../changelog/rss-${catSlug(cat)}.xml`, but **only when `CATS.includes(cat)`**. `CATS` is the exact set the per-category feed loop builds, and any other category keeps a plain label. This is presentation only. **Verified:** `node scripts/build.js` built 249 pages (241 drugs, 70 in shortage, snapshot 2026-09-26). A loop over all 253 `dist/drug/*/index.html` counted 241 live and 12 archive pages. **All 12 archive pages now link a feed**, e.g. methotrexate-injection links rss-rheumatology and vecuronium links rss-anesthesia, and **0 links point at a missing file**. The plain-label fallback is untested on real data today because every departed drug's category is still current. The disclaimer is still present on the archive page. Also confirmed that **SS-16 is live**: the deployed bupivacaine page links rss-anesthesia.xml, which returns HTTP 200. No crawl was run.

**Next:** SS-18 (the inline catSlug duplicate on /changelog/, must produce byte-identical output), then SS-19 (llms.txt names the category feeds). Both are queued in taro/OPERATIONS.md.

## 2026-09-27 — Ops: SS-18, one catSlug on /changelog/

**USER-NEEDED (standing):** SS-7 (digest #1), plus the first-category-only filing question from 09-24. Nothing new.

**Cron:** green. The 09-27 run was created at **12:27 UTC** (queueing about 5.5 h). It committed the `2026-09-27` snapshot, and the repo pulled fast-forward.

**Notable diffs (09-27):** none. The changelog stays at **124**.

**Ring: SS-18.** In `scripts/build.js`, the `/changelog/` category-links line (`CATS.map`) now uses `catSlug(c)` instead of re-implementing the slug inline. This is a pure refactor. **Verified:** I saved `dist/changelog/index.html` from a pre-change build (249 pages, 241 drugs, 70 in shortage, snapshot 2026-09-27). After the edit and a rebuild, `cmp` reports it **byte-identical**. There are still 24 `rss-<category>.xml` files plus `rss.xml`. The disclaimer and page content are unchanged. No crawl was run.

**Next:** SS-19 (llms.txt points agents to the per-category feeds).

## 2026-09-28 — Ops: SS-19, llms.txt points agents to the category feeds

**USER-NEEDED (standing):** SS-7 (digest #1), plus the first-category-only filing question from 09-24. Nothing new.

**Cron:** green. The 09-28 run was created at **14:29 UTC** (queueing about 7.5 h, up from about 5.5 h). It committed the `2026-09-28` snapshot, and the repo pulled fast-forward.

**Notable diffs (09-28):** none. The changelog stays at **124**.

**Ring: SS-19.** `scripts/build.js` llms.txt `## Data` gained one line, "Per-category RSS: one feed per FDA therapeutic category, listed on [/changelog/](${ORIGIN}/changelog/)", with the example `rss-oncology.xml`, both in the subpath-safe `${ORIGIN}` form. This is additive text only. **Verified:** `node scripts/build.js` built 249 pages (241 drugs, 70 in shortage, snapshot 2026-09-28). The line is present in dist/llms.txt with 0 leaked `${`, and `dist/changelog/rss-oncology.xml` exists. The disclaimer is on every page (0 misses). Live `/shortsupply/changelog/` and `/shortsupply/changelog/rss-oncology.xml` both return HTTP 200. No crawl was run.

**Next:** SS-20 (one sentence on /about/ naming the category feeds; it is queued in taro/OPERATIONS.md).

## 2026-10-04 — Ops: cron check and diffs (no ShortSupply ring today)

**USER-NEEDED (standing):** SS-7 (digest #1), plus the first-category-only filing question from 09-24. Nothing new. No ops session ran 09-29 to 10-03, but the cron covered every day.

**Cron:** green every day 09-29 through 10-04. All six snapshots are present, and today's run was created at **12:51 UTC**.

**Notable diffs (09-29 to 10-04):** the changelog went from **124 to 136** (+12).
- **Bumetanide Injection moved from in-shortage to resolved (10-02)**, alongside 12 availability rewordings on the same drug.
- Removed from FDA's list: Fondaparinux Sodium inj, Triazolam tab and Tafamidis Meglumine cap (09-30), plus Oseltamivir Phosphate cap and Hydrochlorothiazide/Quinapril tab (10-02). All were `discontinuing` before removal, so the archive keeps them.
- New: **Ivermectin Tablet, discontinuing (09-30).**
- Availability text revisions: dexmedetomidine inj (10-02), methylphenidate ER tab ×2, mixed amphetamine salts tab, Tc-99m pyrophosphate kit (10-03). These are FDA text revisions only, and none should be framed around patient fear.

**Ring:** none in this repo today. The session's ring was CC-27 in taro. SS-20 (/about/ names the category feeds) is still queued.

**Next:** SS-20.

## 2026-10-05 — Ops: cron check (no ShortSupply ring today)

**USER-NEEDED (standing):** SS-7 (digest #1) and the first-category-only filing question from 09-24. Nothing new.

**Cron:** green. Today's run was created at **15:17 UTC**, and the 2026-10-05 snapshot pulled fast-forward.

**Notable diffs:** none. data/changelog.json holds at **136** entries, with nothing dated 10-04 or 10-05, a quiet two days after the 10-02 burst.

**Ring:** none in this repo. The session's ring was CC-28 (Canicrawl digest #6) in taro.

**Next:** SS-20 (/about/ names the category feeds), which is now first in the queue.

## 2026-10-11 — Ops: SS-20 shipped (/about/ names the category feeds)

**USER-NEEDED (standing):** SS-7 (digest #1) and the first-category-only filing question from 09-24. Nothing new. Ops sessions 10-06..10-10 did not run.

**Cron:** green. The last 3 runs succeeded. Today's run was created at 13:32 UTC, and the 10-09..10-11 snapshots pulled fast-forward.

**Notable diffs (10-06..10-11):** data/changelog.json went from 136 to **150** entries (+14).
- **New, discontinuing:** Fluocinonide Ointment (10-06). Two Felodipine extended-release tablet presentations (10-08).
- **Removed from FDA's list** (all from `discontinuing`, so the archive keeps them): Cobicistat Tablet and Paricalcitol Capsule (10-08). Omeprazole Delayed Release Capsule and Adalimumab-afzb Injection (10-10).
- **Availability-text revision burst on 10-07:** 7 injectables/irrigants (dextrose 5%, midazolam, furosemide, lidocaine, clindamycin, ifosfamide, sterile water irrigant; 10 presentations). These are FDA wording revisions only, and none should be framed around patient fear.

**Ring: SS-20.** `scripts/build.js` gained one sentence on /about/, placed after "How history is recorded". It says each FDA therapeutic category has its own RSS feed, linked to `../changelog/`, and that a drug is filed under its first-listed FDA category only, with uncategorised drugs under Other.

**Verified:** build 244 pages (236 drugs, 69 in shortage, snapshot 2026-10-11). The sentence is present once in dist/about/index.html, and its link target dist/changelog/index.html exists, as does rss-other.xml. The page has 0 `${`, and the disclaimer is on 265/265 HTML files.

**Next:** no ShortSupply ring is queued and not user-gated. Confirm the sentence live on /shortsupply/about/ after deploy.

## 2026-10-12 — Ops: no ring here (CC-29 digest #7 shipped in taro)

**USER-NEEDED (standing):** SS-7 (digest #1) and the first-category-only filing question. Nothing new.

**Cron:** green through 10-11. The latest run (push-triggered, 10-11 15:34 UTC) succeeded. **Today's scheduled run had not been created as of ~15:20 UTC.** Recent days queued as late as 15:17, so this is probably late queueing. Next session: confirm the 2026-10-12 snapshot commit exists.

**Verified:** live https://mrmushu.github.io/shortsupply/about/ returns 200 and contains the SS-20 feed sentence, so the 10-11 push deployed.

**Notable diffs:** none new. Nothing to pull; data/changelog.json holds at 150.

**Next:** no ShortSupply ring is queued that isn't user-gated.

## 2026-10-26 — Ops: SS-21 shipped (llms.txt names /api/, /stats/, /graveyard/)

**USER-NEEDED (standing):** SS-7 (digest #1) and the first-category-only filing question. Nothing new.

**Cron:** green. The scheduled run was created 10-26 at 13:35 UTC and succeeded, as did the 10-24 and 10-25 runs. Pulled fast-forward through the 2026-10-26 snapshot.

**Notable diffs:** none. data/changelog.json holds at 226 (newest is still the 10-24 Clonazepam Tablet availability revision).

**Ring executed: SS-21.** `dist/llms.txt` linked none of /api/, /stats/ or /graveyard/, so I added three lines to the `## Data` block in scripts/build.js, using the subpath-safe `${ORIGIN}` form from SS-12. The text is additive and the disclaimer is untouched.

**Verified:** the build produced 245 pages. All three lines are in dist/llms.txt with the `https://mrmushu.github.io/shortsupply/` origin, and dist/api/, dist/stats/ and dist/graveyard/ index pages exist. There are 0 `${` leaks and "Not medical advice" is still present. Live /api/, /stats/ and /graveyard/ each return HTTP 200.

**Next:** no ShortSupply ring is queued that isn't user-gated.

## 2026-10-28 — Ops: SS-22 verified (homepage reachability, no change needed)

**USER-NEEDED (standing):** SS-7 (digest #1) and the first-category-only filing question. Nothing new.

**Cron:** green. The scheduled run was created 10-28 at 13:32 UTC and succeeded, as did the 10-26 and 10-27 runs. Pulled fast-forward through the 2026-10-28 snapshot.

**Notable diffs:** data/changelog.json 230 → 232. Pramlintide Acetate Injection left the FDA list from `discontinuing` (it now goes to /graveyard/, the fourth departure this week after the three insulin/busulfan removals on 10-27), and Furosemide Oral Solution had one availability-wording revision. Drug count on the list is now 233 (69 in shortage).

**Ring executed: SS-22.** I built the site (241 pages) and grepped dist/index.html for every top-level page llms.txt lists. about/, api/, changelog/, graveyard/, stats/ and data/latest.json are each linked exactly once (colophon/ too). Nothing was missing, so no source change was made and the disclaimer is untouched.

**Verified:** the live homepage carries the same non-drug hrefs as the fresh build, and live /, /about/, /api/, /changelog/, /graveyard/, /stats/, /data/latest.json, /llms.txt and /changelog/rss.xml each return HTTP 200.

**Gap noticed:** the homepage has no `<link rel="alternate" type="application/rss+xml">` and no visible link to changelog/rss.xml. Queued in OPERATIONS.md as SS-23 (presentation only).

**Next:** SS-23.

## 2026-10-29 — Ops: SS-23 shipped (RSS autodiscovery + footer RSS link)

**USER-NEEDED (standing):** SS-7 (digest #1) and the first-category-only filing question. Nothing new.

**Cron:** green. The scheduled run was created 10-29 at 13:44 UTC and succeeded, as did the 10-28 push run. Pulled fast-forward through the 2026-10-29 snapshot.

**Notable diffs:** none. data/changelog.json stayed at 232 entries; the list is still 233 drugs (69 in shortage).

**Ring executed: SS-23.** Three edits to scripts/build.js, presentation only: the shared `<head>` in `page()` now emits `<link rel="alternate" type="application/rss+xml" title="ShortSupply changes" href="${p}changelog/rss.xml">` on every page (depth-prefixed, so it is subpath-safe), the footer gained one word, `RSS`, linking to the same feed next to the JSON API link, and the changelog page's own `extraHead` copy of the tag was removed because the global one now covers it (it would otherwise have been emitted twice). The disclaimer is untouched.

**Verified:** `node scripts/build.js` built 241 pages (233 drugs, 69 in shortage, snapshot 2026-10-29). dist/index.html contains the alternate tag exactly once and `<a href="changelog/rss.xml">RSS</a>` in the footer; dist/changelog/index.html contains the tag exactly once with href `../changelog/rss.xml`; the acetaminophen-oxycodone drug page carries it with `../../changelog/rss.xml` plus the footer link; dist/changelog/rss.xml exists (17,378 bytes); 0 pages contain a `${` template leak; the drug page still carries "Not medical advice". Live deploy is checked after the push (see the taro journal for the result).

**Next:** CC-36 is the Canicrawl twin of this ring. SS-7 remains user-gated.

## 2026-10-31 — Ops: SS-24 verified (Moxifloxacin Injection departure keeps its page, graveyard and JSON live)

**Cron:** green. Scheduled run created 10-31 13:05 UTC, succeeded; repo pulled fast-forward through the 2026-10-31 snapshot (0d88b90). One changelog entry today (233 → 234): **Ciprofloxacin Hydrochloride and Hydrocortisone Otic Suspension/Drops** appeared on the FDA list as `discontinuing`. List now 233 drugs, 69 in shortage.

**Ring: SS-24** — regression check for the first real departure since SS-14. No code changed. Verified live after the 10-31 deploy: `/drug/moxifloxacin-injection/` HTTP 200, stating the drug was removed from the FDA's shortage list on 2026-10-30 and that the FDA does not say why, with the not-medical-advice line present; `/graveyard/` HTTP 200 listing it with departure date 2026-10-30; `/data/drugs/moxifloxacin-injection.json` HTTP 200 with `departed: true`, `removedOn: 2026-10-30`, `lastSeen: 2026-10-29`, and a `removed` history entry. Local build: 241 pages clean; the departed page, its JSON and the new Ciprofloxacin otic page all exist in dist/; no fear-wording on the departed page or the graveyard.

**Found:** departed drug pages are not in `dist/sitemap.xml` (`urls` in scripts/build.js is built from `NAMES`, today's list only). Queued as SS-25 in the sibling repo's OPERATIONS.md.

**Next:** SS-25 (sitemap entries for departed drugs) when a session picks it; SS-7 (digest #1) remains user-gated.

## 2026-11-02 — Ops: SS-25 shipped (departed drug pages join the sitemap); no scheduled run was created today

**USER-NEEDED (today, time-sensitive):** ShortSupply's 06:47 UTC scheduled run was **never created** today. At 16:17 UTC the public runs list for MrMushu/shortsupply has no `schedule` entry for 2026-11-02; the newest is 11-01 13:47 UTC (green). Per the OPERATIONS.md failure playbook, GitHub drops scheduled workflows under load and does not retry them, and the only in-repo recovery is **workflow_dispatch** ("Run workflow" on the Actions tab of MrMushu/shortsupply), which needs the user and must happen **before 23:59 UTC today** or the 2026-11-02 snapshot is lost for good. Canicrawl's own run was created 9.5 h late today (15:50 UTC) and succeeded, so GitHub is slow rather than broken and this one may still arrive on its own: **check the runs list first and dispatch only if there is still no `schedule` run for 11-02**, so the panel is not fetched twice in one UTC day. The push from this session rebuilds and deploys but does not crawl (the workflow gates the crawl on non-push events, by design). Standing: SS-7 (digest #1) and the first-category-only filing question.

**Cron:** no scheduled run today (above). The repo was already up to date (11-01 snapshot c2817d7), so there is no new data: changelog 234 entries, list 233 drugs, 69 in shortage.

**Ring executed: SS-25.** One line of scripts/build.js plus its section comment: `urls`, the array the sitemap is generated from, now appends `drug/<slug>/` for every key of the existing `departed` map after today's drugs. Note that this **reverses the SS-14 decision of 2026-09-21** ("tombstones are OUT of the sitemap — they are archive, not today's list"). Reason for reversing it: the 31 archive pages are live, canonical URLs, already linked from /graveyard/, the changelog and the RSS feeds, and SS-14's whole purpose was to stop external link rot; a sitemap entry only tells crawlers the URL exists and changes no count, stat or page. Side effect: the build's "Built N pages" console line now counts the departed pages it has always written (241 → 272). Nothing else changed; the disclaimer is untouched.

**Verified** (build on the 11-01 snapshot, compared with a build of the pre-change code on the same snapshot): dist/sitemap.xml went from **240 to 271** `<loc>` entries, +31 lines and 0 removed; each of the **31** departed slugs (the set of `dist/data/drugs/*.json` carrying `departed: true`, which equals the 31 graveyard rows, all 31 linked) appears **exactly once**; 0 duplicate locs; PowerShell's `[xml]` parser reads the file and reports 271 url nodes with moxifloxacin-injection among them; dist/stats/index.html, dist/index.html and dist/graveyard/index.html are **byte-identical** before and after; 0 `${` template leaks anywhere in dist/; "Not medical advice" is present on the moxifloxacin archive page. The live sitemap is checked after the push (addendum below if it lands within the session).

**Next:** the user dispatches today's run if it has not appeared by the time they read this. No further ShortSupply ring is queued; CC-37 (digest #11) is due ~11-08 in the sibling.

**Live check (addendum, same session):** about 70 s after the push (push run created 16:17:54 UTC, succeeded), https://mrmushu.github.io/shortsupply/sitemap.xml serves **271** `<loc>` entries with `drug/moxifloxacin-injection/` present once and 0 duplicates, and the archive page itself still returns HTTP 200. SS-25 is verified live. At 16:20 UTC there is still no `schedule` run for 2026-11-02 — the USER-NEEDED dispatch above stands.

## 2026-11-09 — Ops: SS-26 verified live (the five 11-04 departures kept their pages); no scheduled run created today as of 16:16 UTC

**USER-NEEDED (today, time-sensitive):** as of **16:16 UTC** the public runs list for MrMushu/shortsupply has **no `schedule` run for 2026-11-09**; the newest is 11-08 13:52 UTC (green). The sibling (canicrawl) is in the same state (newest 11-08). Yesterday's runs came ~7 h late and 11-02's dropped run arrived on its own at 16:34 UTC, so this may still self-heal. Per the OPERATIONS.md playbook: **check the Actions tab first and, only if there is still no `schedule` run for 11-09, press "Run workflow" (workflow_dispatch) before 23:59 UTC** or the 2026-11-09 snapshot is lost for good. Do not dispatch if a run has appeared (one API pass per UTC day). Standing: SS-7 (digest #1) and the first-category-only filing question.

**Cron:** 11-08 scheduled run succeeded (13:52 UTC, bf96594); repo already up to date on pull, so no new data since the 11-08 session: changelog 264, list 231 drugs, 68 in shortage.

**Ring executed: SS-26 — live confirmation, no code change.** All checks pass against the live site (mrmushu.github.io/shortsupply):
- Each of the five departed pages (`phenobarbital-tablet`, `lasmiditan-succinate-tablet`, `atazanavir-sulfate-cobicistat-tablet`, `acetaminophen-oxycodone-hydrochloride-tablet`, `scopolamine-transdermal-system`) returns **HTTP 200**, contains "Not medical advice" (2 hits each) and the line "removed from the FDA shortage list 2026-11-04".
- /graveyard/ returns 200 with **36** rows (was 31 at SS-25), all 36 linked to an archive page, and each of the five carries the date 2026-11-04 in its row.
- Live sitemap.xml has **274** `<loc>` entries, each of the five slugs exactly once, **0 duplicates**, and the set is identical to a local `node scripts/build.js` on the 11-08 snapshot (also 274; "Built 275 pages", 231 drugs, 68 in shortage).

**Correction to the ring's expected number:** SS-26 said 271 → 276; the right figure is **274**. The +5 departed pages are there, but the day-list itself went 233 → 231 in the same window (−5 departed, +3 new: Cefazolin in Dextrose Injection and Ceftriaxone Sodium Injection on 11-03, Tadalafil Tablet on 11-06), so 7 static + 231 drugs + 36 departed = 274. Snapshot check: 11-01 has 1,615 records / 233 distinct drugs, 11-08 has 1,598 / 231. Nothing on the site is wrong; the estimate in the queue was. Ticked in OPERATIONS.md with the corrected arithmetic.

**Next:** the user dispatches today's run if it has not appeared by the time they read this. No further ShortSupply ring is queued; SS-7 stays user-gated. The sibling's CC-38 (digest #12) is due ~11-15.

**Addendum (same session, 16:27 UTC):** still no `schedule` run for 2026-11-09; the USER-NEEDED dispatch above stands. The sibling's late scheduled run (created 16:17 UTC) **failed** because this session's journal push landed while it was crawling and its snapshot `git push` was rejected as non-fast-forward (details in the Canicrawl journal, 2026-11-09 addendum). ShortSupply's workflow has the identical Commit snapshot step, so the same one-line hardening is applied here: `git pull --rebase` before `git push`. Nothing else in the workflow changed; the crawl is still gated to non-push events, one pass per UTC day. The push of this commit exercises checkout → build → deploy only; the rebase line runs on the next scheduled (or dispatched) run, which the next session should confirm produced a snapshot commit.

## 2026-11-11 — Ops: crons green 11-09, 11-10, 11-11; four departures on 11-10 kept their pages

**Crons:** the 11-09 scheduled run arrived on its own at 16:52 UTC (after the last 11-09 session check) and went green with snapshot 5e4a7e7, so ShortSupply lost no day. 11-10 (7b91394) and 11-11 (8971066) green too; the rebase-before-push step from 11-09 has now run on three scheduled commits.

**Changelog (284):** 11-10: four drugs left the FDA list, all from `discontinuing` (Epinephrine Injection, Deferiprone Tablet, Calcium Chloride Injection, Ketamine Hydrochloride Injection), plus four availability rewordings; 11-11: twelve presentations reworded (largest: the mixed amphetamine salts tablet, 4 presentations; dopamine and the lidocaine/epinephrine combination, 3 each). **Verified live:** /graveyard/ lists four rows dated 2026-11-10; /drug/ketamine-hydrochloride-injection/ is HTTP 200 (SS-14/SS-25 behaviour holding).

**No ring here today** (the Canicrawl side did CC-39). No code changed in this repo. SS-7 still needs the user.

## 2026-11-12 — Ops: cron green 11-12; no changelog entries

**Crons:** 11-12 scheduled run (15:36 UTC) green; snapshot 2026-11-12 pulled. **Changelog:** 284, +0 on 11-12. No ring here today (Canicrawl side did CC-40). No code changed. SS-7 still needs the user.

## 2026-11-13 — Ops: cron green 11-13; four availability rewordings; SS-27 coverage line on /changelog/

**Crons:** 11-13 scheduled run (14:55 UTC) green; snapshot a25c0ae pulled. No run in progress at push time.

**Changelog (288, +4, all 11-13):** availability wording revised for Morphine Sulfate Injection (2 presentations), Rocuronium Bromide Injection, Atropine Sulfate Injection and Etomidate Injection (1 each). No status changes, arrivals or departures.

**Ring executed: SS-27.** /changelog/ now states the snapshot series it rests on, the same disclosure the sibling got in CC-39. `scripts/build.js` derives `missingDays` / `afterGap` from the existing `SNAP_DATES`; the page prints one coverage line and, if a gap ever occurs, a note under the first date after it. Nothing else changed; disclaimer untouched. **Verified:** `node scripts/build.js` → 275 pages, snapshot 2026-11-13; dist/changelog/index.html contains "Coverage: 81 daily snapshots from 2026-08-25 to 2026-11-13. No days are missing."; 81 snapshot files span exactly 81 calendar days (counted separately); disclaimer present, 0 leaked `${`. Gap path exercised by building once with the 10-15 snapshot moved out of the repo: the line read "80 daily snapshots … Missing: 2026-10-15" and the note appeared under the 10-16 heading; the file was moved back, the build rerun, and `git status` shows only scripts/build.js modified.

**Next:** next session confirms the line is live at /shortsupply/changelog/. SS-7 still needs the user.

## 2026-11-14 — Ops: cron green 11-14; three departures, one arrival; SS-28 verified live

**Crons:** 11-14 scheduled run (13:48 UTC) green; snapshot 2026-11-14 pulled. No run in progress at push time.

**Changelog (292, +4, all 11-14):** Valrubicin Solution is new on the list (status `discontinuing`); Guanfacine Hydrochloride Tablet, Extended Release, Cetrorelix Acetate Injection and Adalimumab-ryvk Kit left the list, all from `discontinuing`. List now 225 drugs, 68 in shortage.

**Ring executed: SS-28 — live confirmation, no code change.** Against mrmushu.github.io/shortsupply: the three departed drug pages each return HTTP 200, contain "Not medical advice" and "removed from the FDA shortage list 2026-11-14"; /drug/valrubicin-solution/ is HTTP 200 with the disclaimer and no removal line; /graveyard/ is HTTP 200 and names each of the three once; live sitemap.xml has 275 `<loc>`, 0 duplicates, and is the same set as a local `node scripts/build.js` (276 pages, snapshot 2026-11-14); /changelog/ reads "Coverage: 82 daily snapshots from 2026-08-25 to 2026-11-14. No days are missing." — which also closes yesterday's "confirm the SS-27 line is live". `git status` clean after the build (dist/ is ignored).

**Next:** SS-7 still needs the user. No ShortSupply ring queued.

## 2026-11-15 — Ops: cron green 11-15; no changelog entries

**Crons:** 11-15 scheduled run (14:18 UTC) green; snapshot 717cb1c pulled. No run in progress at push time. **Changelog:** 292, +0 on 11-15. No ring here today (the Canicrawl side did CC-38, digest #12). No code changed. SS-7 still needs the user.

## 2026-11-16 — Ops: cron green 11-16; no changelog entries

**Crons:** 11-16 scheduled run (16:26 UTC) green; snapshot 6b61aa4 pulled. No run in progress at push time. **Changelog:** 292, +0 on 11-16. No ring here today (the Canicrawl side did CC-42, live confirmation of digest #12). No code changed. SS-7 still needs the user.

## 2026-11-17 — Ops: cron green 11-17; five arrivals, three departures; SS-29 verified live

**Crons:** 11-17 scheduled run (16:29 UTC) green; snapshot 0d91b32 pulled. No run in progress at push time.

**Changelog (300, +8, all 11-17):** new on the list — Propranolol Hydrochloride Capsule, Extended Release; Bendamustine Hydrochloride Injection; Abacavir Sulfate Injection; Lamivudine Injection (all `discontinuing`) and Olipudase alfa-rpcp Injection (`in-shortage`). Left the list, all from `discontinuing`: Vancomycin Hydrochloride Injection, Ceftazidime Injection, Palonosetron Hydrochloride Injection. List now 227 drugs, 69 in shortage.

**Ring executed: SS-29 — live confirmation, no code change.** Against mrmushu.github.io/shortsupply: the three departed drug pages each return HTTP 200 and contain "Not medical advice" and "removed from the FDA shortage list 2026-11-17"; the five arrivals' pages are HTTP 200 with the disclaimer and no removal line; /graveyard/ is HTTP 200 and names each of the three once; live sitemap.xml has 280 `<loc>`, 0 duplicates, and is the same set as a local `node scripts/build.js` (281 pages, snapshot 2026-11-17); the live homepage is byte-identical to the local build; /changelog/ reads "Coverage: 85 daily snapshots from 2026-08-25 to 2026-11-17. No days are missing." `git status` clean after the build (dist/ is ignored). Not checked: the per-drug JSON files and a real-browser render.

**Next:** SS-7 still needs the user. No ShortSupply ring queued.

## 2026-11-18 — Ops: cron green 11-18; one departure, four availability changes; SS-30 verified live

**Crons:** 11-18 scheduled run (15:58 UTC) green; snapshot pulled. No run in progress at push time.

**Changelog (305, +5, all 11-18):** left the list — Montelukast Sodium Tablet, Chewable (from `discontinuing`). Availability changes (record counts): Amphetamine Aspartate Monohydrate/Amphetamine Sulfate/Dextroamphetamine Saccharate/Dextroamphetamine Sulfate Tablet (3), Methotrexate Sodium Injection (3), Methylphenidate Hydrochloride Tablet, Extended Release (1), Azacitidine Injection (1). List now 226 drugs, 69 in shortage.

**Ring executed: SS-30 — live confirmation, no code change.** Against mrmushu.github.io/shortsupply: `/drug/montelukast-sodium-tablet-chewable/` HTTP 200 with "Not medical advice" and "removed from the FDA shortage list 2026-11-18"; its per-drug JSON HTTP 200 with `removedOn: "2026-11-18"`; /graveyard/ HTTP 200 naming it once; live sitemap.xml 280 `<loc>`, 0 duplicates, slug present once, same set as a local `node scripts/build.js` (281 pages, snapshot 2026-11-18); live homepage byte-identical to the local build; /changelog/ reads "Coverage: 86 daily snapshots from 2026-08-25 to 2026-11-18. No days are missing." `git status` clean after the build. Not checked: the four availability-changed drugs' pages, a real-browser render.

**Next:** SS-7 still needs the user. No ShortSupply ring queued.

## 2026-11-19 — Ops: cron green 11-19; one arrival, three availability changes; no ring on this repo

**Crons:** 11-19 scheduled run (16:04 UTC) green; snapshot pulled. No run in progress at push time.

**Changelog (309, +4, all 11-19):** arrived — Demeclocycline Hydrochloride Tablet (`discontinuing`). Availability changes (record counts): Amphetamine Aspartate Monohydrate/Amphetamine Sulfate/Dextroamphetamine Saccharate/Dextroamphetamine Sulfate Tablet (1), Dexamethasone Sodium Phosphate Injection (2), Desmopressin Acetate Spray (1). No departures.

**Ring:** none here today — the session's one ring was CC-43 on Canicrawl (live deploy confirmation). No code or data changed in this repo beyond this entry.

**Next:** SS-7 still needs the user. No ShortSupply ring queued.

## 2026-11-20 — Ops: cron green 11-20; three departures, eight availability changes; SS-31 verified live

**Crons:** 11-20 scheduled run (15:45 UTC) green; snapshot pulled. No run in progress at push time.

**Changelog (320, +11, all 11-20):** left the list — Anagrelide Hydrochloride Capsule, Valsartan Tablet, Hydrochlorothiazide Capsule (all from `discontinuing`). Availability changes (record counts): Hydromorphone Hydrochloride Injection (3), Epinephrine Bitartrate/Lidocaine Hydrochloride Injection (2), and one each for Lidocaine Hydrochloride Injection, Ropivacaine Hydrochloride Injection, Bupivacaine Hydrochloride/Epinephrine Bitartrate Injection, Dexamethasone Sodium Phosphate Injection, Morphine Sulfate Injection, Olipudase alfa-rpcp Injection. List now 224 drugs, 69 in shortage.

**Ring executed: SS-31 — live confirmation, no code change.** Against mrmushu.github.io/shortsupply: each of `/drug/anagrelide-hydrochloride-capsule/`, `/drug/valsartan-tablet/`, `/drug/hydrochlorothiazide-capsule/` HTTP 200 with "Not medical advice" and "removed from the FDA shortage list 2026-11-20"; each per-drug JSON HTTP 200 with `removedOn: "2026-11-20"`; /graveyard/ names each once; live sitemap.xml 281 `<loc>`, same set as a local `node scripts/build.js` (282 pages, snapshot 2026-11-20); live homepage byte-identical to local; /changelog/ reads "Coverage: 88 daily snapshots from 2026-08-25 to 2026-11-20. No days are missing." `git status` clean after build. Not checked: the eight availability-changed drugs' pages, a real-browser render.

**Next:** SS-7 still needs the user. No ShortSupply ring queued.

## 2026-11-21 — Ops: 11-21 scheduled deploy failed (Pages artifact fault, data safe); one arrival, eleven availability changes; SS-32 redeploy check

**Crons:** 11-21 scheduled run (created 14:56 UTC, run 44916489906) **failed at "Deploy to GitHub Pages"** — Crawl, Commit snapshot, Build site and Upload Pages artifact all green; snapshot 2026-11-21 committed and pulled, no data lost. Annotation: `No artifacts named "github-pages" were found for this workflow run`. Same fault Canicrawl hit on 11-20 (first time on this repo). githubstatus.com indicator `none`. No code changed. Live site stale before this push: `/drug/oseltamivir-phosphate-powder-for-suspension/` HTTP 404 (the local build has it). This entry's push triggers the `push` workflow (build + deploy, no crawl) as the retrigger. No run in progress at push time.

**Changelog (332, +12, all 11-21):** arrived — Oseltamivir Phosphate Powder, for Suspension (`discontinuing`). Availability changes (record counts): Riluzole Oral Suspension (4), Dextrose Monohydrate 5% Injection (3), Methylprednisolone Acetate Injection (3), Lidocaine Hydrochloride Injection (2), Hydroxocobalamin Injection (2), and one each for Midazolam Hydrochloride Injection, Bupivacaine Hydrochloride Injection, Dextrose Monohydrate 10% Injection, Lorazepam Injection, Sterile Water Injection, Sterile Water Irrigant. No departures. Local `node scripts/build.js`: 283 pages, 225 drugs, 69 in shortage, snapshot 2026-11-21.

**Ring: SS-32 (live redeploy confirmation)** — result recorded in the Canicrawl journal and OPERATIONS.md after the post-push check.

**Next:** SS-7 still needs the user. If the Pages artifact fault recurs on a third day, treat it as a pattern (see Canicrawl journal 11-21).

**Addendum (same session):** SS-32 two-strike stop. The push run for 74e1553 and the empty-commit run for 4d1347c both failed at "Deploy to GitHub Pages" with the same artifact-metadata error. The live Oseltamivir page was still 404 about 10 min after each run. The site stays on the 11-20 build; data is safe. Escalated as USER-NEEDED in the Canicrawl 11-21 journal: re-run run 44916489906 from the Actions tab, and if it keeps failing, consider bumping the Pages actions. The workflow was not edited.

## 2026-11-22 — Ops: cron green 11-22; deploy fault cleared (SS-32 ticked); no changes

**Crons:** 11-22 scheduled run (14:54 UTC) green, snapshot 2026-11-22 pulled. The 11-21 16:35 UTC push run (b17cdee) was already green. Live `/drug/oseltamivir-phosphate-powder-for-suspension/` now returns HTTP 200, so the 11-21 Pages artifact fault cleared without a workflow edit. SS-32 is ticked in Canicrawl's OPERATIONS.md.

**Changelog (332, +0):** no arrivals, departures or availability changes on 11-22. Local `node scripts/build.js`: 283 pages, 225 drugs, 69 in shortage, snapshot 2026-11-22.

**Next:** SS-7 still needs the user.

## 2026-11-23 — Ops: no 11-23 scheduled run yet (16:15 UTC); 11-22 push deploy failed (Pages artifact fault)

**Crons:** no 11-23 `schedule` run yet at 16:15 UTC. Over the past 10 days runs were created 13:48–16:29 UTC, so this is still within the normal late window. If none appears today, the user must run workflow_dispatch before 23:59 UTC (escalated in the Canicrawl 11-23 journal). The 11-22 16:18 push run (6cb8f81, the journal-only commit) failed at "Deploy to GitHub Pages" with the same `No artifacts named "github-pages"` fault. Live data is unaffected: the 11-22 schedule deploy was green and the journal is not a site page. The fault ledger for both repos is in Canicrawl's OPERATIONS.md CC-46.

**Changelog (332, +0):** no 11-23 snapshot yet. Local `node scripts/build.js`: 283 pages, 225 drugs, 69 in shortage, snapshot 2026-11-22.

**Next:** SS-7 still needs the user. Confirm a 11-23 snapshot landed.

## 2026-11-24 — Ops: 11-23 snapshot landed (late, green); live parity verified

**Crons:** the 11-23 schedule run was created 18:45 UTC and succeeded (cc206a7). The 11-23 16:15 push run (journal-only) failed with the known Pages artifact fault (CC-46 ledger in Canicrawl OPERATIONS.md). No 11-24 schedule run had been created at 16:14 UTC; 11-23's arrived at 18:45, so this is still inside the late window.

**Changelog (332, +0):** no ShortSupply entries on 11-23.

**Verified (ring SS-33, logged in Canicrawl OPERATIONS.md):** local `node scripts/build.js` gives 283 pages, 225 drugs, 69 in shortage, snapshot 2026-11-23. Live `/`, `/changelog/`, `/graveyard/`, `/stats/` are each HTTP 200 and byte-identical to the local build, and live sitemap.xml is byte-identical too. The home page carries "Not medical advice". No code change.

**Next:** SS-7 still needs the user. Confirm the 11-24 snapshot lands.

## 2026-11-25 — Ops: 11-24 scheduled crawl FAILED, snapshot lost; openFDA healthy today

**USER-NEEDED (new, also in Canicrawl's journal):** the 11-24 schedule run (18:19 UTC, run 45458350722) failed at the **Crawl** step with exit code 1. Commit, build and deploy were skipped, so no 11-24 snapshot exists and the UTC day is over. The log needs auth; please open it if you want the cause. Nothing was changed in code or the workflow.

**Crons:** 11-24 schedule run failed at Crawl, as above. The 11-24 16:15 push run (journal-only) failed with the known Pages artifact fault. The live site still serves the 11-23 snapshot, which is correct. No 11-25 schedule run existed at 16:14 UTC (inside the late window).

**Diagnosis (no fix attempted, nothing to fix locally):** the crawl exits 1 only if a fetch throws, e.g. `openFDA http <status>`. One `limit=1` request to api.fda.gov/drug/shortages.json at 16:15 UTC returned HTTP 200 in 0.4 s. githubstatus indicator is `major` (degraded GitHub products). I read it as a transient upstream or runner fault. Per the playbook, two failures in a row would mean checking upstream before touching code.

**Changelog (332, +0):** no new snapshot, so no new entries. Local `node scripts/build.js` gives 283 pages, snapshot 2026-11-23, unchanged.

**Next:** SS-34 (in Canicrawl's OPERATIONS.md). When the 11-25 snapshot lands, confirm the live /changelog/ coverage line names 2026-11-24 as missing. SS-7 still needs the user.

## 2026-11-26 — Ops: 11-25 crawl succeeded, deploy failed (Pages fault); 11-24 gap shown honestly (SS-34)

**USER-NEEDED (standing):** the Pages deploy fault (CC-46 in Canicrawl OPERATIONS.md) blocked the 11-25 scheduled deploy after a successful crawl and commit (a2ae04a). This session's push is the retrigger. A workflow decision (action-version bump or deploy retry) is still needed from the user.

**Crons:** the 11-25 schedule run (17:38 UTC) passed Crawl and Commit and failed at Deploy to GitHub Pages. The crawl recovered after the 11-24 failure, so it was not two crawl failures in a row. The 11-25 16:16 push run also failed (Pages fault).

**Changelog (332 → 339, +7, all 11-25):** new "discontinuing": Abacavir Sulfate Oral Solution, Lamivudine Oral Solution, Mycophenolate Mofetil Injectable. Removed: Potassium Chloride ER Tablet, Lamivudine Injection, Verapamil Hydrochloride Injection, Abacavir Sulfate Injection. The abacavir/lamivudine pairs may be FDA re-filing presentations rather than real status changes. Check before any editorial use.

**Verified (ring SS-34):** local `node scripts/build.js` gives 286 pages, 224 drugs, 69 in shortage, snapshot 2026-11-25. /changelog/ coverage line reads "92 daily snapshots from 2026-08-25 to 2026-11-25. Missing: 2026-11-24 — the scheduled fetch did not complete…". "Not medical advice" is present on the home page. No code change.

**Next:** confirm the live site serves 11-25 data after this push. SS-7 still needs the user.

## 2026-11-27 — Ops: 11-26 crawl succeeded, scheduled deploy failed again; redeployed by empty-commit push (CC-48)

**USER-NEEDED (standing):** the Pages deploy fault (CC-46 in Canicrawl OPERATIONS.md) failed the 11-26 scheduled deploy, the second in a row here. Crawl and Commit (ebd9df7) succeeded. Push-triggered deploys still work, so live data currently depends on ops-session pushes. A workflow decision (action-version bump or deploy retry) is needed from the user.

**Crons:** the 11-26 schedule run (17:19 UTC) passed Crawl and Commit and failed at Deploy to GitHub Pages. Before pushing at 16:15 UTC on 11-27, I confirmed no 11-27 schedule run was in progress.

**Changelog:** no 11-26 entries (339 unchanged).

**Verified (ring CC-48, both products):** local `node scripts/build.js` gave 286 pages, 224 drugs, 69 in shortage, snapshot 2026-11-26. Empty commit f35bec5 was pushed to retrigger the deploy. At 16:15:41 UTC, live /shortsupply/changelog/ read "Coverage: 93 daily snapshots from 2026-08-25 to 2026-11-26. Missing: 2026-11-24 …". The live home page still contains "Not medical advice".

**Next:** confirm whether the 11-27 scheduled deploy also fails. SS-7 still needs the user.

## 2026-11-28 — Ops: scheduled deploys green 11-27 and 11-28; live parity verified without a push (CC-49)

**USER-NEEDED (standing):** the Pages deploy fault did not hit the 11-27 (16:59 UTC) or 11-28 (15:49 UTC) scheduled runs, which deployed fine. The 11-27 16:16 push run still failed with it, so the fault is intermittent. The workflow decision is still the user's. SS-7 still needs the user.

**Changelog:** no 11-27 or 11-28 entries (339 unchanged).

**Verified (ring CC-49, both products):** local `node scripts/build.js` gave 286 pages, 224 drugs, 69 in shortage, snapshot 2026-11-28. Before any push, live /shortsupply/changelog/ read "Coverage: 95 daily snapshots from 2026-08-25 to 2026-11-28. Missing: 2026-11-24 …". The live home page is byte-identical to the local build and contains "Not medical advice".

**Next:** watch whether scheduled deploys stay green. SS-7 still needs the user.

## 2026-11-29 — Ops: 11-29 scheduled run green; no changelog entries

**USER-NEEDED (standing):** the Pages deploy fault is intermittent. The 11-29 scheduled run (15:52 UTC) deployed fine, but the 11-28 17:51 push run failed with it. The workflow decision is still the user's. SS-7 still needs the user.

**Changelog:** no 11-29 entries (339 unchanged).

**Verified:** local `node scripts/build.js` gives 286 pages, 224 drugs, 69 in shortage, snapshot 2026-11-29. The home page contains "Not medical advice". This session's ring (CC-45, Canicrawl digest #14) made no ShortSupply change.

**Next:** SS-7 needs the user.

## 2026-11-30 — Ops: 11-29 runs green; 11-30 cron not yet run; live parity verified (CC-51)

**USER-NEEDED (standing):** the Pages deploy fault is intermittent (the 11-28 17:51 push run failed, and every run since has been green). The workflow decision is still the user's. SS-7 still needs the user.

**Crons:** the 11-29 schedule run (15:52 UTC) and the 11-29 16:17 push run were `success`. No 11-30 schedule run existed at 16:14 UTC, which is late but in line with the recent lag.

**Changelog:** no new entries (no 11-30 snapshot yet).

**Verified (CC-51, logged in the taro OPERATIONS.md):** local `node scripts/build.js` gives 286 pages, 224 drugs, 69 in shortage, snapshot 2026-11-29. Live `/` and `/changelog/` each returned HTTP 200, are byte-identical to the local dist/, and contain "Not medical advice". There was no code change.

**Next:** SS-7 needs the user. Confirm that the 11-30 run landed.

## 2026-12-01 — Ops: 11-30 crawl landed, scheduled deploy failed (Pages fault); redeploy via ops push (CC-52)

**USER-NEEDED (standing, recurring):** the 11-30 schedule run (19:44 UTC) crawled and committed the 11-30 snapshot, then failed at "Deploy to GitHub Pages" (the CC-46 fault, which also hit Canicrawl the same day). The workflow decision is still the user's. SS-7 still needs the user.

**Changelog:** no 11-30 entries (339 unchanged).

**Verified (CC-52, logged in the taro OPERATIONS.md):** the local `node scripts/build.js` gives 286 pages, 224 drugs, 69 in shortage, snapshot 2026-11-30. The local /changelog/ reads "97 daily snapshots from 2026-08-25 to 2026-11-30". Before the push, live /changelog/ still read "96 … to 2026-11-29". This push retriggers the deploy, and I check the live result in the addendum. There was no code change.

**Next:** SS-7 needs the user. Watch whether the scheduled deploys go green again.

**Addendum (same session):** the 16:15 ops push run also failed at the Pages deploy (strike 1). After an empty-commit retry at 16:26 UTC (strike 2), live /shortsupply/changelog/ read "Coverage: 97 daily snapshots from 2026-08-25 to 2026-11-30" at 16:27:07 UTC. The live site is current.

## 2026-12-02 — Ops: 12-01 run never created (day lost); 12-02 run green and live; 17 changelog entries (CC-53)

**USER-NEEDED:** no 12-01 schedule run was created, so the 12-01 snapshot is permanently missing (/changelog/ now lists "Missing: 2026-11-24, 2026-12-01"). Recovery would have needed a same-day workflow_dispatch by the user. Standing: the Pages deploy fault workflow decision, and SS-7.

**Crons:** the 12-02 schedule run (03:36 UTC) concluded `success`, deploy included. Both 12-01 push runs after the strike-2 retry were green.

**Changelog:** 339 → 356 (+17, all dated 12-02, covering two days because 12-01 is missing). New to the list as discontinuing: Cyclosporine Capsule and Raloxifene Hydrochloride Tablet. Removed from the list (were discontinuing): Phenoxybenzamine Hydrochloride Capsule and Nilutamide Tablet; the archive keeps them on /graveyard/. There were 13 availability-text revisions, mostly hospital injectables (furosemide, dextrose 5%/10% with 3 each, sodium bicarbonate, dexmedetomidine, midazolam, lidocaine, atropine, dopamine). That is another revision burst worth noting for SS-7, stated factually.

**Verified (CC-53, logged in the taro OPERATIONS.md):** local `node scripts/build.js` gives 288 pages, 224 drugs, 69 in shortage, snapshot 2026-12-02. Live `/` and `/changelog/` each returned HTTP 200 and are byte-identical to local dist/. "Not medical advice" is present on both. There was no code change.

**Next:** SS-7 needs the user.

## 2026-12-03 — Ops: 12-03 run green and live; 8 changelog entries (CC-54)

**USER-NEEDED (standing):** the 12-02 16:15 push run failed (Pages deploy fault, CC-46), although the 12-03 scheduled deploy was green. The Pages deploy fault workflow decision is still open, and so is SS-7.

**Crons:** the 12-03 schedule run (08:17 UTC) concluded `success`, deploy included.

**Changelog:** 356 → 364 (+8, all dated 12-03). **Removed:** Posaconazole Injection (was discontinuing); /graveyard/ keeps it. There were 7 availability-text revisions: the mixed amphetamine salts tablet had 5 presentations revised, hydromorphone injection and methotrexate injection 2 each, and methylphenidate ER tablet, sodium acetate, atropine and dextrose 50% 1 each. ADHD stimulants showed up among the revisions again. Note this factually for SS-7, with no fear framing.

**Verified (CC-54, logged in the taro OPERATIONS.md):** local `node scripts/build.js` gives 288 pages, 223 drugs, 69 in shortage, snapshot 2026-12-03. Live `/` and `/changelog/` each returned HTTP 200 and are byte-identical to local dist/. "Not medical advice" is present on both. The coverage line reads "Missing: 2026-11-24, 2026-12-01". There was no code change.

**Next:** SS-7 needs the user.

## 2026-12-04 — Ops: 12-04 run green (8.5 h late) and live; 9 changelog entries (CC-55)

**USER-NEEDED (standing):** the Pages deploy fault workflow decision, and SS-7.

**Crons:** the 12-04 schedule run was created at 15:22 UTC, about 8.5 hours after the cron time, and concluded `success`, deploy included. The 12-03 16:14 push run was green.

**Changelog:** 364 → 373 (+9, all dated 12-04). **New to the list as discontinuing:** Warfarin Sodium Tablet and Vancomycin Hydrochloride Injection. Vancomycin left the list on 2026-11-17 (see SS-29), so this is a return after 17 days; worth a factual line in SS-7. **Removed:** Sodium Chloride 0.9% Injection (was discontinuing); /graveyard/ keeps it. There were 6 availability-text revisions: the mixed amphetamine salts tablet (4 presentations), Technetium Tc-99m pyrophosphate kit (2), and methylphenidate ER tablet, lisdexamfetamine capsule, azacitidine injection and atropine injection (1 each). ADHD stimulants appear among the revisions for the third session running. Note this factually, with no fear framing.

**Verified (CC-55, logged in the taro OPERATIONS.md):** local `node scripts/build.js` gives 289 pages, 224 drugs, 69 in shortage, snapshot 2026-12-04, git clean after it. Live `/`, `/changelog/`, `/graveyard/` and `/drug/warfarin-sodium-tablet/` each returned HTTP 200 and are byte-identical to local dist/, and each carries "Not medical advice". The coverage line reads "100 daily snapshots from 2026-08-25 to 2026-12-04. Missing: 2026-11-24, 2026-12-01". /graveyard/ names Sodium Chloride 0.9% Injection once. Not checked: how the vancomycin page presents a drug that left and came back (it exists in dist/drug/; a candidate for a later check).

**Next:** SS-7 needs the user.

## 2026-12-05 — Ops: 12-05 run green (9 h late) and live; 2 changelog entries (CC-56)

**USER-NEEDED (standing):** the Pages deploy fault workflow decision, and SS-7. New evidence on the first: on 12-05 the sibling Canicrawl run was green on every step but did not publish (see the taro journal). ShortSupply was not affected today.

**Crons:** the 12-05 schedule run was created at 15:56 UTC, about 9 hours after the cron time, and concluded `success`. The 12-04 16:15 push run was green.

**Changelog:** 373 → 375 (+2, both dated 12-05). **Removed:** Calcitriol Capsule (was discontinuing); /graveyard/ keeps it. One availability-text revision: Amino Acid Injection (1 presentation). A quiet day.

**Verified (CC-56, logged in the taro OPERATIONS.md):** local `node scripts/build.js` gives 289 pages, 223 drugs, 69 in shortage, snapshot 2026-12-05, git clean after it. Live `/`, `/changelog/`, `/graveyard/` and `/drug/calcitriol-capsule/` each returned HTTP 200 and are byte-identical to local dist/, and each carries "Not medical advice". The coverage line reads "101 daily snapshots from 2026-08-25 to 2026-12-05. Missing: 2026-11-24, 2026-12-01". /graveyard/ names Calcitriol Capsule once.

**Next:** SS-7 needs the user.

## 2026-12-06 — Ops: 12-06 run green (9 h late) and live; no changelog entries

**USER-NEEDED (standing):** the Pages deploy fault workflow decision (the 12-06 05:28 UTC ops push run concluded `failure`; the 12-06 scheduled deploy after it was green and delivered), and SS-7.

**Crons:** the 12-06 schedule run was created at 15:57 UTC, about 9 hours after the cron time, and concluded `success`.

**Changelog:** 375 → 375, no entries dated 12-06. A quiet day.

**Verified (no code change):** local `node scripts/build.js` gives 289 pages, 223 drugs, 69 in shortage, snapshot 2026-12-06, git clean after it. Live `/`, `/changelog/` and `/graveyard/` each returned HTTP 200 and are byte-identical to local dist/, and each carries "Not medical advice". The coverage line reads "102 daily snapshots from 2026-08-25 to 2026-12-06. Missing: 2026-11-24, 2026-12-01". Today's ring was Canicrawl's digest #15 (CC-50, see the taro journal); nothing was built here.

**Next:** SS-7 needs the user.

## 2026-12-07 — Ops: 12-07 run not yet created at 16:15 UTC; no change here

**USER-NEEDED (standing):** the Pages deploy fault workflow decision, and SS-7.

**Crons:** at 16:14 UTC there was no 12-07 schedule run yet; the newest is 12-06 15:57 UTC, `success`. `git pull` was a no-op.

**Changelog:** 375, no new entries.

**Verified (no code change):** live `/` and `/changelog/` returned HTTP 200 and each carries "Not medical advice". No local build was run because no data changed since the 12-06 parity check. Today's ring was Canicrawl's CC-57 (see the taro journal).

**Next:** SS-7 needs the user.
