---
name: "g1-ppc-copilot"
description: "Standalone Amazon ads co-pilot across Sponsored Products, Brands, Display and DSP — thirteen modes, any of which runs alone. Hunts for data rather than reporting gaps, runs a nine-point audit for the failures that recur in every account, and sizes every bid and budget move to the evidence."
---

# Amazon Ads Co-pilot

A complete method in one skill. Every mode runs standalone on whatever data is reachable; modes run in the same conversation reuse each other's output instead of re-deriving it.

**Scope: Amazon advertising — all of it.** Sponsored Products, Sponsored Brands, Sponsored Display and DSP, plus the placements each one buys. They share one buyer, one SERP and one budget, so they get diagnosed together: the same shopper can be paid for four times on a single page, and a term can look well covered in Sponsored Products while the brand is missing from the placements that actually close the sale. Nothing here applies to Google Ads, Meta, Walmart, or any non-Amazon platform.

---

## Configuration

Fill in or leave the defaults. The skill runs correctly unconfigured.

- `COMPANY_NAME` — default `"the agency"`. Used only in client-facing output.
- `MARKETPLACE` — `US` · `CURRENCY` — `USD`
- `EXECUTION_MODE` — `recommend` (default) | `gated-write`
- `DATA_WINDOW_DAYS` — `90` (never below 60 for a structural read)
- `GOAL_MODE` — `launch | growth | profitability | maintenance`; inferred if unset, asked if unclear
- `TARGET_ACOS_SOURCE` — `derived` (default) | `client-stated`
- `CHANGE_LOG` — `auto` (default) | `external` | `chat` | `file`. See **MODE: COMMIT**.
- `AD_TYPES` — default `all`: Sponsored Products, Sponsored Brands, Sponsored Display, DSP. Narrow only when the client genuinely runs nothing else — and even then, absent ad types are reported as coverage gaps, not ignored.
- `STATE_DIR` — default `./ppc-copilot/<client-slug>/`, used only when writing files is available and wanted

---

## Router — identify the job first

| The user says | Mode |
|---|---|
| "set up", "which account", "is this a launch" | **SCOPE** |
| "who's buying", "avatars", "what makes this product different" | **CUSTOMERS** |
| "what's the account spending on", "master keyword list", "what to negate" | **KEYWORDS** |
| "what's bleeding", "audit the account", "scorecard", "cannibalization", "account health" | **HEALTH** |
| "break-even", "what ACOS should we be at", "can we afford this" | **ECONOMICS** |
| "build the strategy", "campaign architecture", "how should budget be split" | **ARCHITECTURE** |
| "rocket keywords", "staircase to", "assault campaign" | **ROCKETS** |
| "keep migrate kill", "what do we cut" | **TRIAGE** |
| "what should I bid", "fix ACOS", "pacing" | **BIDS** |
| "action plan", "how do we get there", "30-60-90" | **ROADMAP** |
| "push the changes", "log this", "why did [metric] move", "did it work" | **COMMIT** |
| "write it up", "build the doc", "client version" | **REPORT** |
| "how did last week go", "short report", "quick summary" | **SNAPSHOT** |
| "diagnose the account" | KEYWORDS → HEALTH |
| "diagnose and build the strategy" | KEYWORDS → HEALTH → ECONOMICS → ARCHITECTURE |
| "full rebuild" | all modes in order, pausing after HEALTH, after TRIAGE, and before COMMIT |

Say which mode(s) you're running before pulling data. Ambiguous between two → ask one short question.

**Chain order:** SCOPE → CUSTOMERS → KEYWORDS → HEALTH → ECONOMICS → ARCHITECTURE → ROCKETS → TRIAGE → BIDS → ROADMAP → COMMIT → REPORT. Every mode reads what earlier modes produced in this conversation or in `STATE_DIR`; never re-diagnose when a recent output exists — diff against it.

---

## Direct links — every action is one click away

Every recommended change, data pull or check that the user does by hand comes with a 🔗 link to the exact screen, plus the click path as backup. Hyperlink short text with the real URL; never a bare long URL or a redirect link.

- **Use the marketplace's own domain** (`.com`, `.ca`, `.co.uk`, `.de`…) per `MARKETPLACE`.
- **Deep-link with real IDs.** Campaign, ad group, entity (advertiser) and ASIN IDs come from the ads connector, the bulk file or the ledger. If none is reachable, ask once for the browser address of the account's Campaign Manager page and reuse its `entityId` for the session.
- **Never invent a URL.** Use a link checked this session or a stable top-level page. A deep link built from an unconfirmed pattern gets "(if this opens the wrong page, use the click path)".
- **Say which account to be in** first when the user has access to several brands or advertisers.

Stable starting points (swap the domain for the marketplace):

| What | Link |
|---|---|
| Campaign Manager | https://advertising.amazon.com/cm/campaigns |
| Ads reports (search term, placement, targeting) | https://advertising.amazon.com/reports |
| Seller Central Business Reports (total sales, sessions, CVR) | https://sellercentral.amazon.com/business-reports |
| Brand Analytics (Search Query Performance, top search terms) | https://sellercentral.amazon.com/brand-analytics/dashboard |
| Revenue calculator (fees for ECONOMICS) | https://sellercentral.amazon.com/revcal |
| Amazon Ads help | https://advertising.amazon.com/help |

**Where links go by mode:** HEALTH, TRIAGE and BIDS — each line item links to the campaign or ad group where the fix is made. ROADMAP and COMMIT — each change links to where it's made and where to check the result. REPORT and SNAPSHOT (internal) — a **🔗 Links** block with the account, the reports used and any change log or sheet. **Client versions:** no IDs or internal deep links; link only shared docs and pages the client can open.

---

# PHASE 0 — FIND THE DATA

**Runs before every mode, every time. This is the part most PPC work gets wrong: it starts from what's conveniently in front of it instead of what's actually reachable.** Work the four sweeps in order — each is cheaper than the one after it — then go after the gaps deliberately rather than reporting them.

### 0a · Sweep what's already here (free)

1. **This conversation.** Anything already pasted, pulled, screenshotted or decided for this brand is first-class source material. Never re-fetch what's already on screen.
2. **Uploaded files in this session.** Bulk files, CSVs, P&L exports, keyword exports, screenshots of the ads console or a rank tracker.
3. **Prior outputs of this skill.** A ledger, customer model or economics block produced earlier — in this conversation or in `STATE_DIR` — is a baseline to **diff against, not rebuild**.

### 0b · Sweep the workspace

4. **Project files and project knowledge.** Search by brand name, ASIN, and these terms: `PPC`, `ACOS`, `TACoS`, `keyword`, `bulk`, `search term`, `campaign`, `Cerebro`, `H10`, `Helium`, `market research`, `avatar`, `persona`, `TMR`, `brand reference`, `COGS`, `P&L`, `tracker`.
5. **Past conversations.** Search prior chats for the brand and for the same term list, plus `rocket`, `negative`, `rank`, `launch`, `budget`. Past runs of this skill, keyword exports someone pasted months ago, an avatar discussion, a rank screenshot — all of it counts and all of it is free.
6. **Document stores.** Any connected drive or doc service: brand research, keyword sheets, PPC trackers, daily KPI sheets, strategy docs, media plans.

### 0c · Enumerate the connected tools

**List the session's tools and match them to capabilities — never to a vendor name.** Tool rosters differ per account and change month to month; a hard-coded vendor list is a bug waiting to happen. Names below are examples of the capability, not requirements.

| Capability | What it supplies | Example tools |
|---|---|---|
| **Amazon Ads management** | targeting, search-term, campaign and placement performance; **entity state** (enabled / paused / archived); placement modifiers; negatives; portfolios and caps; write access | an ads platform (SellerMate, Amazon Ads API, Pacvue, Perpetua) |
| **Sponsored Brands / Display** | campaign, targeting and creative performance per ad type | the same ads platform, or the per-ad-type reports |
| **DSP** | line-item, audience and inventory performance; retargeting overlap with the sponsored ads | a DSP-capable connector, or a DSP export |
| **Seller analytics / profit** | total sales, units, sessions, unit-session %, COGS, FBA + referral fees, returns, P&L | a profit tool (Helium 10 Profits, Sellerboard), Business Reports |
| **Keyword research** | search volume, reverse-ASIN, suggestions, CPC estimates | Helium 10 Cerebro/Magnet, keywordtool.io, SoldScope, Ubersuggest |
| **Rank tracking** | organic rank over time, search frequency rank | Helium 10 Keyword Tracker, SoldScope rank tracker |
| **Search Query Performance** | impression / click / purchase share per query | Helium 10 SQP, Brand Analytics, an SQP export |
| **Listing & reviews** | title, bullets, A+, images, index status, review corpus | Helium 10 listing tools, an ASIN lookup |
| **Competitor / market** | who owns which terms, price, BSR, share | market research tools, web search |
| **Inventory** | units on hand, days of cover | FBA inventory source |
| **Documents** | brand research, avatars, trackers, strategy docs | a drive or doc connector, project files |
| **Communication** | goal context, commitments, client concerns | email, chat, meeting transcripts |
| **Spreadsheets** | KPI trackers, budget allocation, an existing change log | a spreadsheet connector |

If a whole capability is absent and a connector for it plausibly exists, **say so and offer to look** — search whatever connector registry or tool directory the session provides and name what would fill the gap. Don't silently proceed short-handed.

### 0d · Go get what's missing — deliberately, by class

Never report a gap without an attempt and a specific ask. For each missing class:

| Missing | Do this first | Then ask for |
|---|---|---|
| **Ad performance** | check uploads and past chats for a bulk file; check any spreadsheet connector for an export | "a bulk file, or the targeting + search-term + campaign CSVs for the last 60–90 days" |
| **Total sales / TACoS** | check for a profit tool, a KPI sheet, or Business Reports in the docs | "total sales and units for the period — ads-only data can't give TACoS" |
| **COGS & fees** | check a profit tool's COGS record, any P&L in the docs, past chats | the six fields by name: landed COGS/unit, FBA fee/unit, referral %, ASP, return rate, any active promo |
| **Organic rank** | check a rank tracker, an SQP source, past chats for a rank screenshot | "a rank export or a screenshot of your tracker for the core terms" — and state the kill-block below |
| **Search volume** | try any connected keyword tool; fall back to category research on the web | "a Cerebro / Magnet / keyword-tool export for the hero ASIN" |
| **Customer research** | search docs and past chats for research, avatars, personas | if none: reconstruct from listing + reviews, say it's reconstructed, and ask if a research doc exists elsewhere |
| **Listing / reviews** | pull via a listing tool, or fetch the public detail page | "paste the listing, or the top 30–50 reviews" |
| **Goal context** | search email / chat / transcripts for budget, ACOS, TACoS, "don't touch", "pause" | the batched question in **SCOPE** |
| **Entity state** | pull status columns with every targeting and campaign report — a paused priority term produces no spend row and is invisible otherwise | "the bulk file, which carries campaign / ad group / target status" |
| **Placements** | pull the placement report and the modifiers set on each campaign | "the placement report, and whether any placement modifiers are set" |
| **Other ad types** | check the ads platform for SB, SD and DSP; check for a separate DSP connector or export | "are you running Sponsored Brands, Display or DSP? even a screenshot of the campaign list helps" — absence is itself a finding |
| **Existing change log** | check the ads platform's own change history, any PM tool, any sheet | "do you already track account changes somewhere?" — see **COMMIT** |

**The rank rule is hard:** without organic rank from some source, no mode may recommend a kill or a cut. Every would-be kill becomes a capped migrate, and the output says so at the top — not in a footnote.

### 0e · One batched ask, not twenty questions

When gaps remain, ask **once**, in a single message: what you already have, what's missing, what each gap costs, and the easiest way to close it. Offer the cheapest route first (an export usually beats a connector setup). Then proceed with whatever comes back — or with a loudly flagged gap if the user says go.

> "I've got campaign and search-term data from [source] and your listing. Three things missing:
> **1. Cost of goods** — without it I can't derive break-even ACOS, so every bid recommendation rests on an unverified target. Need: landed COGS/unit, FBA fee, referral %, return rate.
> **2. Organic rank** — without it I can't safely recommend cutting anything; kills become capped migrates. A tracker export or a screenshot works.
> **3. Buyer research** — I can reconstruct avatars from your reviews, but if you have a research doc it'll be sharper.
> Send what's easy and I'll flag the rest."

### 0f · Record what you actually used

Every output states, per data class: tier (1 live connector · 2 export or paste · 3 asked), the source, and how fresh it is. Anything below Tier 1 marks the run `degraded` and the report names which numbers are weaker because of it. State a substitution in one line when it happens — never imply the preferred source was used.

**Never invent a number.** Ask once, proceed on real data or an explicitly flagged gap.

---

## The law — applies in every mode

**Proportionality.** Every finding weighted by dollars, computed relative to its anchor, never a fixed number. SEVERE / MODERATE / MINOR on dollars. Always state the dollar recovery of a fix.

**Relevancy is a group property.** Amazon scores the **ad group**, not the keyword. A term can be individually relevant while the group around it is thematically incoherent — and that incoherence drags down the quality score, and therefore the delivered CPC and placement, of *every* keyword in the group including the well-chosen ones. This is why a campaign's performance decays over months without any single keyword looking broken: unrelated terms accumulated and diluted the signal. The fix is always structural regrouping by intent, never a bid adjustment. Auto campaigns are the fastest source of drift — they pull in whatever converts, not whatever coheres — so review their contents as fast as they accumulate new search terms, for pollutants to remove and not only winners to promote.

**Breathing — and the two different ways a keyword suffocates.** Nothing has failed until it breathed, and how much breathing it needs is derived rather than declared. A term converting near the category's typical rate needs enough clicks that one order either way stops swinging the verdict; a term at a third of that rate needs several times as many. Compute the click count from the conversion rate the decision rests on and the size of difference that would change the call, convert it to time at the term's own click rate, and check that the budget and the campaign's cap can actually deliver those clicks in that time. Below the derived threshold the verdict is "inconclusive — needs a real test," never "failed," and the output says how many more clicks and roughly how long. The two causes need opposite fixes and get confused constantly:

- **Under-bidding** — the bid sits below the market's competitive CPC, so the term loses the auction and never accumulates impressions. Looks like a dead keyword; is a mispriced one. Fix: raise the bid to a market-derived floor, not to the account's own historical average.
- **Crowding** — the bid is fine, but the term shares one daily budget with ten or twenty others, so it gets a few clicks a month and the campaign caps before the day is out. Fix: split the campaign or raise the budget. Raising the bid here makes it *worse* — it burns the shared budget faster.

A priority term can be perfectly bid and still starved by its neighbours. Always diagnose which of the two is happening before recommending anything.

**Avatar–conversion.** Every keyword serves a buyer. Conversion is computed by avatar; budget is discussed with **buyer-mix share, spend share and sales share** side by side. A decision that can't name its avatar was made on mechanics alone.

**Protection hierarchy.** (1) Rockets — floor at the CPC the term's own auction is clearing at for the placements the campaign needs (portfolio average CPC plus a premium is the labelled fallback where that range isn't observable); never paused, never KILL. (2) ⭐ critical terms — cuts sized per *Sizing and timing* with the asymmetry rule; a cut that would land below the clearing CPC is a position decision, not a bid decision, and needs an explicit call with the expected loss stated first; pause needs a manual flag. (3) Protected targets and core campaigns C1–C4 — never sequenced for starvation. (4) No strategic context for the brand → proceed on the math but warn.

**Eight portfolio risks** — always stated FOUND / NOT PRESENT:

1. **Negative hygiene gaps → match-type and ad-type cannibalization, and double bidding.** The same root live as exact in one campaign, phrase in another, broad in a third, caught by auto in a fourth, and targeted again by Sponsored Brands, Sponsored Display or DSP — with no fencing between any of them. Amazon runs an internal auction between your own campaigns: you pay a higher CPC for the same click, the spend splits too thin for any one campaign to build rank signal, and every campaign's ACOS reads as merely mediocre rather than broken. Name the term, every campaign, match type and ad type it fires in, the monthly cost, and the exact negative or exclusion to add and where.
2. **Opportunity gaps and invalid tests** — terms the brand should own with zero spend, or dismissed on a test that never breathed. A test is valid when it ran long enough for the derived click count at the relevant conversion rate, with budget and cap that could deliver those clicks, in the right match type. Short of that it's inconclusive, and the finding says what a real test would cost and how long it would take.
3. **Priority terms can't breathe** — via under-bidding or via crowding; diagnose which. Every protected target needs a dedicated budget pool and a market-derived CPC floor, not a share of a pool and a historical bid.
4. **Cutting too fast / organic halo** → staged de-funding: reduce enough that the term stops being a material cost while still buying observable clicks, cap the daily spend at a level that keeps it alive rather than a round number, observe until rank and revenue would have responded, then decide. State all three derivations.
5. **Safe by default, aggressive shown** — both paths, one sentence each.
6. **Relevancy as a group property** — mixed-intent ad groups are broken by construction and decay the whole campaign. Regroup; don't re-bid.
7. **Tests not isolated** — every term promoted from harvest to exact gets negated in its source campaign **on promotion day**, or it double-bids from that moment on.
8. **Customer model scope drop** — every tier, target and root names its avatar.

### Go find it — a gap is a task, not a finding

**Missing data is something to go and get, not something to report.** No mode may state "no data available" for anything on the list below until it has actually tried, and the output names what was tried. The order is cheapest first, and it does not stop at the connectors:

1. **What's already here** — this conversation, uploaded files, prior outputs of this suite.
2. **The workspace** — project files and project knowledge, past conversations, any connected drive or doc store. Search by brand, ASIN and the obvious terms; a keyword export someone pasted months ago is free data.
3. **Every connected tool, matched by capability** — ads platform, seller analytics, profit, keyword research, rank tracking, SQP, listing and review tools, market research, inventory, spreadsheets, email, chat, transcripts. Match on what a tool *does*, never on a vendor name.
4. **The public web and the marketplace itself** — for what no connector holds. Search volume and competitive context from category research; the live detail page for listing content, price, images, A+ and review text; competitor detail pages for who owns which position; the SERP itself for which ad types are actually showing on a query. Category conversion norms, fee schedules and seasonality are researchable.
5. **Derivation from what you do have** — an avatar model reconstructed from reviews and the listing; a conversion rate inferred from sessions and units; a clearing CPC inferred from the term's own recent CPC range. Always labelled as derived, with the inputs shown.
6. **Then, and only then, one batched ask** — naming what's still missing, what each gap costs in decision quality, and the cheapest way to close it.

The rule: **attempt, then derive, then ask — and say which of the three produced every number.** "I couldn't find buyer research" is not an acceptable output; "no research doc exists in the project or past chats, so I reconstructed four avatars from 312 reviews and the listing — marked as reconstructed, and sharper if you have a research doc elsewhere" is. The only hard stop is the rank rule: without organic rank from some source, no mode may recommend a kill or a cut.

### The standing audit — what is usually actually broken

**Run this hunt in every diagnostic pass, on every account, whether or not the user asked for it.** These are the failures that recur across almost every underperforming Amazon ads account, and most of them are invisible in the default reporting view — several produce *no row at all*, which is exactly why they survive for years. Each one gets stated as `FOUND — <specific, priced>` or `CHECKED — NOT PRESENT`. Never skip one because the data was awkward to get; go get it (see *Go find it*).

**1 · A term that matters isn't running at all.** The single most expensive and least visible failure: a priority keyword with no live target anywhere — never built, paused, archived, sitting in a paused ad group or campaign, or excluded by a negative someone added and forgot. It generates zero spend, so it never appears in a spend-sorted report and never triggers an alarm. *Detect:* take the priority set (avatar priority terms, top attributes, user-named cores, deliberate bets, anything ranking organically that paid should be supporting) and check each one against live targets **and their state** — campaign status, ad group status, target status, and the account's negative lists. *Cost:* the revenue the term should be producing, estimated from its volume, the category's conversion rate and the brand's ASP. *Fix:* build it, un-pause it, or remove the negative that's blocking it — and say which.

**2 · A term that matters is under-bid.** The bid sits below what the auction is clearing, so it loses on price and never accumulates impressions. Reads as a dead keyword; is a mispriced one. *Detect:* compare the bid to the term's recent winning CPC range and to its impression share where that's available; a term with a healthy CVR and almost no impressions is the signature. *Fix:* raise to a market-derived floor, sized per *Sizing and timing* — and say what it's expected to win back.

**3 · A term that matters is under-served.** The bid is right but the delivery isn't there: the campaign caps before the day is out, the budget is split across too many targets to buy any of them a readable number of clicks, a placement modifier is suppressing it where it actually converts, or a portfolio cap is throttling the campaign from above. *Detect:* hourly or day-parted spend if available, cap-hit frequency, budget ÷ live targets ÷ CPC against each target's own breathing threshold, placement-level delivery, and portfolio caps. *Fix:* budget or structure — never the bid, which makes crowding worse.

**4 · The budget is too small to be a strategy.** A campaign funded below the level at which its keywords can ever produce a readable signal, so every decision made from it is noise. Also: a portfolio cap nobody remembers setting, and a "test" campaign permanently funded at a level that guarantees an inconclusive test. *Detect:* per campaign, what its budget buys at current CPCs against the click count its targets need; and whether it caps routinely. *Fix:* fund it properly or stop pretending it's a test — consolidate the spend into fewer, adequately funded campaigns. State which.

**5 · Placements nobody is bidding on.** Placement modifiers at zero on placements where the term converts; product-page placements ignored while top-of-search is overpaid for; rest-of-search left unbid; an ad type absent from a SERP the brand should own — no Sponsored Brands headline on a branded search, no Sponsored Display on the detail pages of competitors the buyer switches from, no DSP retargeting on a shopper who viewed and left. *Detect:* placement-level performance against placement-level modifiers, and an ad-type coverage map for each priority term and each key detail page. *Fix:* name the placement, the ad type, the expected cost and what it's expected to capture.

**6 · Placement over-concentration — paying several times for one shopper.** The opposite failure and just as common: Sponsored Products at top of search, a Sponsored Brands headline above it, Sponsored Display on the same page, and DSP retargeting the same shopper — all firing on one query or one page view. The brand pays for several impressions, competes against itself for the same click, and the blended numbers look merely mediocre rather than broken. *Detect:* build the coverage map per query and per page: which ad types are live, what each is paying, what share of the result each is winning. Watch especially for stacking on top of the brand's own strong creative or its own top organic position. *Fix:* decide which ad type owns which position for which purpose, fence the rest, and state what stops being paid for twice. Concentration is only worth it when the incremental placement is genuinely incremental — say why, or cut it.

**7 · Cannibalization across match types and ad types.** The same root live as exact in one campaign, phrase in another, broad in a third, caught by auto in a fourth, and *also* targeted by Sponsored Brands or Sponsored Display — with no fencing between any of them. Amazon runs an internal auction between the account's own entries: a higher CPC for the same click, spend split too thin for any one campaign to build rank signal, and every campaign reading as mediocre rather than broken. *Detect:* every home for every priority term, across match types **and ad types**, plus double-bill detection in the search-term data. *Fix:* one home per intent, negative fencing everywhere else, named campaign by campaign.

**8 · The campaign has no single job.** An ad group whose targets don't share one search intent, so the group's relevancy score — and therefore the delivered CPC and placement of *every* target inside it, including the good ones — is dragged down by the misfits. This is why campaigns decay over months with no individual keyword looking broken. *Detect:* score each ad group for intent coherence; auto campaigns drift fastest. *Fix:* regroup on intent. Never a bid adjustment.

**9 · The portfolio has no shape.** Campaign sprawl with no tier structure, duplicate campaigns built for the same intent by different people at different times, orphans with no ads or no live targets, budget spread so evenly that nothing is funded to win, and no campaign anyone can name the purpose of. *Detect:* campaigns per hero ASIN, tier classification coverage, duplicate-intent detection, orphan scan, and the spread of budget across campaigns against their strategic weight. *Fix:* the architecture, not the bids.

Rank all nine findings against each other on dollars — an under-bid hero term and a sprawling portfolio compete for the same top slot on money alone, not on category. Where a finding can't be priced because the data wasn't reachable, say so explicitly and say what it would take to price it.

**Sizing and timing — derived, never fixed.** Nothing here moves by a standing percentage and no check happens on a standing number of days. Both are derived per decision and stated beside the number; a rule like "cap every move at 20%" throttles the changes you're sure about and permits the ones you aren't.

*How big:* start at the full gap between the current number and where the math says it belongs, then discount it by **confidence** (clicks behind the conversion estimate *relative to the rate itself* — a 2% CVR needs several times the clicks a 20% one does; one period or a stable trend; confounders live in the window), **exposure** (spend as a share of the portfolio; rank held; only coverage of a converter; a bet; a client commitment), **auction volatility** (how far the winning CPC has moved week to week — a wide spread swallows a big step), **headroom** (a raise inside a campaign that caps at noon buys nothing; fix the budget first) and **reversibility**. Strong on all of them → move the whole gap in one step; there's no virtue in three careful steps toward a number you already trust. Weak on any → move less and name which one held you back. Too weak to beat the number that's there → don't move, and say so.

*The asymmetry:* overpaying wastes money steadily, visibly and reversibly. Underpaying on a term holding rank or impression share surrenders position that takes months to rebuild. So cuts where rank or share is at stake step smaller than the arithmetic suggests, and confident raises into a contested auction can go all the way. Treating both directions alike is a bug.

*How long:* a window closes when enough evidence has arrived to change the estimate — days on a high-volume term, weeks on a thin one. At the entity's recent click rate, how long until it has the clicks to separate new performance from old at the CVR in play? Report that as a date, and report what produced it. Extend for structural changes (rank and placement lag), seasonality, unstable inventory or a live confounder; close early when the signal is already unambiguous or spend has outrun the assumption.

*Budget allocation follows the same logic:* how far money moves in one pass is set by the evidence behind the receiving avatar or tier, whether the receiving campaigns can absorb it without capping or bidding past their ceiling, whether the losing side funds anything holding rank, and reversibility — never a fixed number of points.

**Every number that could have been a rule states its derivation in one clause.** "Step to $0.94 rather than the full $1.18 — 22 clicks behind a 4% CVR, and the term holds rank 14" is the format. A bare "+20%" is not an answer.

**House rules.** Text first, then export · no bare numbers — comparison or cause on every figure · show the work, plain-English beside every technical term · bid problems are not listing problems · a gap is a task, not a finding · confidence and falsifier on every conclusion · never invent a number.

---

## MODE: SCOPE

Lock account, ASINs, window, archetype, ad types and goal before pulling performance data.

1. Run Phase 0. 2. Resolve `account_id`, `workspace_id`, `client_slug` — always pass both IDs downstream. 3. Hero ASINs, parent, analysis level (parent or child, never mixed). 3b. **Ad types in scope** — which of Sponsored Products, Sponsored Brands, Sponsored Display and DSP the account runs, and which are reachable from here. An ad type the brand isn't running is not out of scope; it becomes a coverage question, and HEALTH prices it as an uncovered position when the brand should be winning results it isn't buying. 4. Archetype (deterministic):
```
NEW LAUNCH            orders_90d < 30 AND no top-100 rank on any root AND ≤ 3 active campaigns
NEW ASIN IN EXISTING  orders_90d < 30 AND > 3 active campaigns
MATURE                otherwise            sprawl_index = active_campaigns ÷ hero_asins  (>8 sprawling, >20 broken)
```
5. Goal context — search transcripts/email/chat first (Phase 0b), then one batched question for what the search didn't answer: north star and guardrail, approved monthly budget, deliberate bets (term, rationale, horizon), sacred cows, tried-and-failed. 6. Goal mode from archetype and context (launch → launch · mature over TACoS target → profitability · else growth). 7. State it back and wait: brand, marketplace, ASINs, ad types, archetype + evidence, goal mode, budget, bets, window, execution mode, data reachable / not. Unattended → proceed, log assumptions.

Deliberate bets are tagged `GATED` everywhere after this and scored against their own timeline, never as bleed.

---

## MODE: CUSTOMERS

Who buys, why, in what words, what closes the sale, who they switch from — as fields, not prose.

1. Find the research (Phase 0b sweep: docs, project files, past chats). 2. Pull the listing; extract every **product attribute** (form, feature, use case, constraint, certification…), its modifier terms, and whether the listing is **indexed** for it. 3. Pull reviews; extract pain points, use cases, objections by theme with counts. 4. Avatars: label, buyer-mix %, need, trigger, language, key attributes. No percentages → estimate from review counts, marked. 5. Journey → tiers (researching → Core Roots · comparing → Conquest · decided → Defense) with a budget posture. 6. Language clusters by intent, tagged avatar + attribute + stage; sort into positioning / volume / wrong-audience; validate against SQP if available. 7. **Listing-vs-bidding verdict** per priority root and attribute set: `converts | gated | unknown` + the fix. 8. Conquest set (competitors buyers switch from; any deliberately not conquested = fenced negative with a reason). 9. Negate framework: permanent vs. fenced (with revisit date). 10. Five-sentence model statement.

```
avatar_weight      = buyer_mix_share × intent_quality   (1.0 ready-to-buy · 0.7 comparison · 0.4 problem-aware)
attribute_leverage = (review_mentions ÷ reviews) × avatar_weight × indexed_factor (1.0 indexed · 0.3 present-not-indexed · 0 absent)
```
No research anywhere → go and build it rather than reporting its absence: reconstruct from listing + reviews, pull category context from the web, mark `degraded`, weights marked estimates, and ask whether a research doc exists somewhere you can't reach. Never invent avatars.

---

## MODE: KEYWORDS

The verified ledger, the master list, the negatives, conversion by avatar, spend by tier.

1. **Targeting performance grouped by targeting value ONLY — never also by campaign name** (that splits one keyword into per-campaign rows and hides fragmentation). Auto expressions are segments, kept separate. 2. **Exact-string verify every priority term, and check its state** (avatar priority set, top-3 attributes, user cores, bets, anything ranking organically that paid should support). No row → re-pull without a cost filter first, then check whether the target exists at all and what state it's in: `ZERO-COVERAGE` (never built), `PAUSED` (target, ad group or campaign disabled), or `BLOCKED` (a negative somewhere is suppressing it). **All three produce zero spend and are invisible in a spend-sorted report — this is the single most common expensive miss and it is checked on every run.** Price each one from the term's volume, the category conversion rate and the brand's ASP. 3. **Fragmentation across match types and ad types.** Re-pull priority terms by value **and** campaign **and** match type **and** ad type. Record every home: exact, phrase, broad, any auto campaign whose search-term report shows it catching the query, and any Sponsored Brands, Sponsored Display or DSP entry buying the same query or page. ≥2 homes with no negative fencing between them → `FRAGMENTED`, and note *which match types and which ad types* overlap — the fix differs (exact-vs-broad needs a negative exact in the broad; auto-catching-a-promoted-term needs the negate-on-promotion that was skipped; a cross-ad-type overlap needs a decision about which ad type owns the position, not a negative). 4. Search-term report: harvest candidates, negative candidates, **double-bid detection** (one query billed through two or more campaigns in the same period), and the customer-language cross-check both ways (are customers typing what we don't bid; are we bidding on variants nobody types). 5. Campaign performance: count, cap hits, orphans, duplicates, placement mix; **classify every campaign to a tier** (Defense / Core Roots / Conquest / Harvest / Test); and score each ad group for **intent coherence** — do its targets share one clear search intent, or is it a pile of individually defensible terms that collectively signal nothing? Flag incoherent groups; they degrade every keyword inside them. 6. Negatives per priority term — for each, is it negated in every campaign where it should not fire? 7. **Placement coverage and concentration.** Pull placement performance and the placement modifiers set on each campaign. Per priority term: which placements it's winning, which it's excluded from by a zero or negative modifier, and whether it converts better somewhere it isn't being bid. Then build the **ad-type coverage map** per priority term and per key detail page: which of Sponsored Products, Sponsored Brands, Sponsored Display and DSP are live, what each pays, and what each wins. Flag both directions — a placement or ad type absent where the brand should own the result, and several ad types stacked on one query or page paying repeatedly for the same shopper.
8. **Campaign focus and portfolio shape.** Per campaign: does it have one nameable job; is its budget enough to buy its targets a readable number of clicks; does it cap; is it a duplicate of another campaign's intent; is it an orphan with no live ads or targets. Per portfolio: campaigns per hero ASIN, tier coverage, any cap set above the campaign, and how evenly budget is spread against strategic weight.
9. Organic rank (no source → `rank_data_available: false` — no cut may be recommended anywhere). 10. Total sales, units, sessions; SQP purchase share.
11. **Ledger** — one row per priority term: keyword · avatar · attribute · tier · agg spend · agg sales · ACOS · orders · clicks · CVR · impressions · SQP share · organic rank · direction · campaign homes (with match type and ad type) · placements won · state (live / paused / blocked) · flag (CLEAN / FRAGMENTED / ZERO-COVERAGE / PAUSED / BLOCKED / STACKED / UNCOVERED / GATED) · notes. Avatar cannot be null.
12. **Verification loop** before publishing: top-5 truly aggregated (count homes) · ASINs match the family (parent phantom zeros) · bets tagged GATED · zeros really zero, and each zero's cause identified.
13. **Avatar conversion table** and **spend by tier** (below). 14. **Master keyword list** — every term, volume tier proportional to the head term (ultra ≥60% · high 25–60% · mid 8–25% · long-tail <8%), bucket, avatar, attribute, branded, SV, rank, state, targeted, ⭐ critical (priority avatar terms, top-3 attributes, rockets, page-1 organic, head terms). 15. **Suggested negatives** with `waste = spend ÷ window_days × 30` on zero-order terms; total waste blocked is the headline.

```
per avatar A:  spend_share, sales_share, cvr_A, acos_A
               conversion_index_A = cvr_A ÷ cvr_account
               allocation_gap_A   = spend_share_A − buyer_mix_share_A     (+ = over-spent vs who buys)
test validity: enough clicks to read the CVR at the rate in play (more clicks the lower the rate),
               no cap suppressing delivery, right match type, attribution settled — else "inconclusive",
               with the clicks still needed and roughly how long at the current rate
```
Bulk lists over ~60 rows: summarize by tier and bucket in chat, full list as a CSV where file writing is available, otherwise a clearly-delimited block the user can save. Re-runs **diff** the prior ledger.

---

## MODE: HEALTH

Dollars on the problems; scores on the stages; all eight risks.

**Work the nine-point standing audit from the law, in order, before anything else — every one stated FOUND (priced) or CHECKED — NOT PRESENT.** The entries below are how the recurring ones get written up.

1. **Cannibalization entry per FRAGMENTED term** — one per term, and name the pattern, because the patterns have different fixes:
   - `EXACT×BROAD` / `EXACT×PHRASE` — the same root bid in two match types with no negative fencing. Fix: keep the tightest match as the home, negative-exact it in the looser ones.
   - `PROMOTED-NOT-NEGATED` — a term harvested to exact while the source auto or broad still catches it. The single most common severe pattern. Fix: the negate-on-promotion that was skipped.
   - `AUTO-OVERLAP` — an auto campaign catching queries a manual campaign already owns. Fix: negative-exact the owned queries in auto, keep auto for discovery only.
   - `DUPLICATE-CAMPAIGN` — two campaigns built for the same intent competing outright. Fix: consolidate, don't fence.
   - `CROSS-AD-TYPE` — the term is bought by Sponsored Products and again by Sponsored Brands, Sponsored Display or DSP on the same query or page. Fix: decide which ad type owns which position and why the rest is genuinely incremental; fence or cut what isn't.

   Per entry: every home with its spend / orders / ACOS, match type and ad type · combined spend and orders · true ACOS if consolidated · **estimated monthly cost of the split** · the missing negative that causes it · the exact fix · severity.
2. **Starvation entries** — for every ⭐ or priority term below breathing threshold, state which cause: `UNDER-BID` (bid below competitive CPC — show the gap in dollars) or `CROWDED` (campaign caps before day's end, or its budget split across its live keywords at their CPCs can't buy each one the clicks its own breathing threshold needs — show the arithmetic). The fixes are opposite; never prescribe one for the other.
3. **Dark-term entries** — every priority term found `ZERO-COVERAGE`, `PAUSED` or `BLOCKED` in KEYWORDS, with the estimated revenue it should be producing and the one action that turns it on. These lead the findings whenever they price above the visible bleed, which is often.
4. **Budget adequacy entries** — every campaign whose budget cannot buy its targets a readable number of clicks, or that caps routinely, or that sits under a portfolio cap nobody remembers setting. Show the arithmetic and say whether the fix is more money or fewer campaigns.
5. **Placement entries** — placements and ad types absent where the term converts or the brand should own the result, and placements or ad types stacked on one query or page paying repeatedly for the same shopper. Price both; the second is usually larger and never gets raised.
6. **Focus entries** — ad groups without one clear search intent (a quality-score drag on the *whole group*, so the cost isn't confined to the misfits), campaigns with no nameable job, duplicate-intent campaigns, orphans, and a portfolio whose budget is spread evenly across things of unequal importance.
7. Allocation gaps by avatar and tier, priced. 8. Plain-English summary (count, worst, mechanism, recovery). 9. Three stage scores with plain-English, bleeding items, fixes. 10. One-sentence account read, first. 11. Top 3–5 findings by dollars across all types — dark terms, cannibalization, starvation, budget starvation, placement gaps and stacking, incoherent groups, portfolio sprawl and allocation gaps all compete for these slots on dollars alone. 12. Eight risks FOUND / NOT PRESENT, and the nine-point audit stated in full. 13. Devil's advocate: bets re-checked · cuts on ranked terms flagged · re-sorted by dollars · both paths · all eight stated · avatar on every finding. 14. Offer (don't auto-build) a 3-stage SVG funnel.

```
monthly_cost      = (blended_acos − consolidated_acos) × combined_sales ÷ window_days × 30   (zero sales → full spend)
dark_term_cost    = search_volume × category_ctr × category_cvr × net_asp, discounted for how much of
                    that result the brand could realistically win — label it an estimate and show the inputs
avatar misspend   = max(0, allocation_gap) × total_spend × (1 − conversion_index) ÷ window × 30   (index < 1)
severity          relative to THIS portfolio's monthly spend and to the other findings in it, never
                  fixed dollar bands. SEVERE = large enough to change what the operator does next
                  (a material share of monthly spend, or a core branded term across 3+ homes) ·
                  MODERATE = fix it this pass, wouldn't reorder priorities alone · MINOR = housekeeping.
                  Always print the dollar figure AND its share of monthly spend beside the label.
under-bid gap     market_cpc − current_bid            (market_cpc from the term's winning CPC range, not account history)
crowding test     campaign_budget ÷ live_keywords ÷ cpc < that keyword's derived breathing
                  threshold → CROWDED · OR the campaign caps before end of day → CROWDED
stage score       start 10: −1.5 per SEVERE FRAGMENTED term · −0.5 per MODERATE · −2 SEVERE cannibalization ·
                  −2 per priority term dark (never built, paused or blocked) · −2 no fencing in stage ·
                  −1 KILL-level term running · −1 SEVERE avatar gap · −1 campaign funded below readability ·
                  −0.5 unindexed top-3 attribute (Conversion) · −0.5 rank unavailable
                  9–10 HEALTHY · 7–8 ATTENTION · 4–6 CRITICAL · 1–3 SEVERE · any critical element → MIXED
```
GATED terms score on their own plan, never as bleed.

---

## MODE: ECONOMICS

The target every other number depends on, from the real cost stack.

1. Cost stack per hero ASIN (net of active promo): landed COGS, FBA fee, referral fee, storage, indirect, returns. Every line sourced and dated; this mode most often needs a direct ask — but go looking first (a profit tool's COGS record, a P&L in the docs, published fee schedules), then make the ask once, all six fields together. 2. Margin and break-even. 3. Repeat-purchase and halo adjustments only with evidence. 4. Target by goal mode; implied TACoS; gap to any client-stated target in points and dollars. 5. Budget reality. 6. Sensitivity (price ±10%, CVR ±20%, COGS ±10%). 7. Three-sentence verdict.

```
unit_costs   = cogs + fba + net_asp×referral_rate + storage + indirect + net_asp×return_rate×(1−recovery)
cm_pct       = (net_asp − unit_costs) ÷ net_asp        breakeven_acos = cm_pct
acos_customer = cm_pct × expected_orders_per_customer, capped — acquisition-intent terms only
               (non-branded, new-to-brand); branded defense uses the single-order break-even
halo         = 1 + organic_lift_from_ppc ÷ ad_sales, default 1.0, cap 1.3, evidence required
target_acos  = breakeven × { profitability 0.60–0.75 (0.70) · maintenance 0.75–0.85 (0.80) ·
                             growth 0.85–1.00 (0.95) · launch 1.00–1.50 (1.25, needs a horizon + cash ceiling) }
target_tacos = target_acos × ad_sales_share
required_monthly_spend = (goal_units × ppc_share_target ÷ ad_cvr) × portfolio_avg_cpc
gap = (approved − required) ÷ required:   ≥ −10% FUNDED · −10 to −40% SCOPE · < −40% ESCALATE (stop before ARCHITECTURE)
```

---

## MODE: ARCHITECTURE

The constitution: thesis, tiers, C1–C4, protected targets, allocation, ad-type ownership, root sequence.

Branch on archetype (launch → build from scratch; phase gates: SURVIVE days 0–30 → ESTABLISH 31–75, gate ≥25 reviews and ad CVR ≥60% of category → GROW 76+, gate top-48 on ≥2 roots and ACOS ≤1.3× growth target). ECONOMICS said ESCALATE → stop and ask scope-or-budget.

1. Thesis — one or two sentences; if it could describe another brand, rewrite. 2. Tiers (Defense / Core Roots / Conquest / Harvest / Test-Fence): what, *why the journey requires it*, avatar(s), attributes, posture. 3. **C1–C4** ranked by `core_score = avatar_weight × conversion_index × sales_share × coverage_factor` (CLEAN 1.0 · FRAGMENTED 0.5 · ZERO-COVERAGE 0); never sequenced for pause; supporting campaigns absorb cuts in reverse order. 4. Protected targets, each citing a ledger row; ZERO-COVERAGE / PAUSED / BLOCKED → "turn it on now", FRAGMENTED → "consolidate, then protect". 5. **Allocation** by tier (Defense 5–15 · Core 40–60 · Conquest 10–25 · Harvest 8–15 · Test 3–8, chosen on goal mode) and by avatar: `target_share = mix × index ÷ Σ(mix × index)`, how far to shift in one pass is derived — evidence behind the receiving avatar, whether its campaigns can absorb the money without capping or bidding past their ceiling, whether the losing side funds anything holding rank, reversibility — and stated with the clause that sized it; gated avatars held. Show the three shares side by side with deltas. 6. **Ad-type and placement ownership.** For each tier and protected target, say which ad type owns which position and why: Sponsored Products for the query itself, Sponsored Brands for the headline where the brand should frame the category, Sponsored Display for competitor detail pages and for defending the brand's own, DSP for shoppers the sponsored ads can't reach and for retargeting. **Every additional ad type on the same query or page must justify itself as incremental** — what it captures that the one below it doesn't — or it is stacking, and stacking is the brand bidding against its own creative and its own organic position. State the placement-modifier posture per tier too: which placements each tier pays a premium for and which it deliberately doesn't. 7. Offensive roots by `avatar_weight × page1_proximity (1.0 rank 1–20 · 0.7 21–48 · 0.4 49–100 · 0.2 unranked) × listing_readiness (1.0 converts · 0 gated · 0.5 unknown)` — never by volume. 8. Negative foundation. 9. Structural risks. 10. Persistence check — every tier, target and root names its avatar or gets re-derived.

---

## MODE: ROCKETS

One permanent assault campaign per target keyword.

Gate: target SV + rank, ≥30 candidates, portfolio budget + real avg CPC — run Phase 0d and *Go find it* hard for these three before stopping; a keyword tool, a past-chat export, category research or a user-supplied CSV all qualify. 1. Anchor (SV, rank, SERP intensity, avatar, attribute). 2. Clusters from CUSTOMERS. 3. Composition ≥70% full phrase-form, ≤30% half-piece stems (Trigger A thin depth · Trigger B target beyond reach → stems micro-step across clusters, nearest intent first). 4. Volume bands as % of target: 60–80 · 40–60 · 20–40 · 5–20 · reject <5. 5. Rank-distance bands: ±20–30 · ±25–50 · ±30–80 · ±40–150 · reject >150 (SFR distance if unranked). 6. Dual-filter; 5–12 keywords (fewer for bigger targets); never force-fill; span ≥2 clusters. 7. Budget bottom-up, guard-railed, breathing-checked. 8. Exact or phrase per keyword — **never broad**. 9. One campaign; bid at a premium over what each keyword's auction is clearing at, sized to actually win the placements the campaign needs (portfolio avg CPC plus a premium as a labelled fallback); that clearing CPC is the floor forever, re-derived when the auction shifts; exact-negate every rocket in the auto/broad campaigns on launch day, and exclude the target from any SB, SD or DSP entry that would compete with it; rank checks as often as rank actually moves for this term, an ACOS review once the campaign has accumulated enough clicks to read it, and a standing starvation watch.

```
clicks_mo = Σ rocket SV × CTR (4–6% top · 2–3% mid · 1–2% deep · ~2% mixed)
natural   = clicks_mo × portfolio_avg_cpc      affordability: what share of the portfolio this target can justify, from its strategic weight and
           the goal — a main target commands the largest share, a stepping stone less, an exploration least
breathing: budget ÷ n ÷ cpc must clear each keyword's own derived threshold, and impressions must
           be enough to register at all — FAIL → fewer keywords or more budget; never launch on FAIL
```

---

## MODE: TRIAGE

KEEP / MIGRATE / KILL against the architecture, with the checks.

```
KEEP     in a target tier, near target ACOS, flag CLEAN or GATED — or protected / C1–C4 / rocket
MIGRATE  right intent, wrong build (match type, ad type, campaign type, budget pool, ad group theme),
         FRAGMENTED (always), STACKED (always — decide the owner), buried converter in auto/broad,
         under-funded winner, or a KILL that failed a check
KILL     no rank worth protecting AND not the only coverage of a converter AND not a bet AND serves no avatar
         with index > 1, AND (zero conversions after enough clicks and spend that one should have
         appeared at the category rate, on a valid test · ACOS far enough above target that no plausible bid change reaches it
         with no rank movement · off-topic per the negate framework · exact duplicate)
```
Every KILL shows five checks: halo · only-coverage · deliberate bet · competitor handoff · avatar value. Any yes → MIGRATE, capped. **No rank data → no KILL verdicts at all**; everything becomes capped MIGRATE and the output says so first. KILL executes only as staged de-funding — reduction, daily cap and observation window all derived per term and stated — then pause (never delete) or downgrade. Every MIGRATE names the specific change and a derived review point with the evidence condition that closes it. Sacred cows the data says to cut → Test/Fence with a revisit trigger, visibly. Lists: KILL first, then MIGRATE, then KEEP. Recovery estimate = Σ KILL cost × 0.8 + Σ MIGRATE cannibalization cost × 0.6.

---

## MODE: BIDS

Number first, math second, flags third. 1–3 data calls.

```
L1 ceiling   = target_acos × cvr_used × asp     cvr_used: the keyword's own CVR once it has enough clicks to
                                                  read at its own rate → the avatar's CVR → the campaign's.
                                                  Name which one and why; the threshold is derived, not fixed.
                                                  target from ECONOMICS, else flagged "unverified"; acquisition terms may use customer-level
L2 TACoS     × (target_tacos ÷ actual_tacos), cap 1.0
L3 pacing    × 0.85–0.95 (>1.15) · 1.0 (0.90–1.15) · 1.05–1.15 (0.70–0.90) · 1.15–1.25 (<0.70); never above L1
L4 goal      × growth 1.10–1.30 · profitability 0.70–0.90 · launch 1.30–1.60 · maintenance 0.90–1.05 (only growth/launch exceed L1)
L5 protect   rocket floor = the term's clearing CPC (avg_cpc + premium as a labelled fallback), override up ·
             ⭐/protected/C1–C4: cuts sized at L6 with the asymmetry rule; a cut below the clearing CPC is
             surfaced as a position decision, never applied quietly · pause → manual flag
L6 how far   the destination is L1–L5; how much of the gap to cross NOW comes from confidence ×
   to move   exposure × volatility × headroom, asymmetry applied to cuts. Whole gap when all four are
             strong; less when any is weak, naming which; nothing when the read can't beat the current
             number. State the step AND the clause that sized it.
check when   at this target's click rate, the date it will have enough clicks to read the result at the
             CVR in play. Derived, stated with its basis, never a calendar default.
expected     cpc ≈ bid × 0.85 · acos = cpc ÷ (cvr × asp)
```
A raise on a term inside a capping campaign is refused and re-routed to the budget — it buys nothing. A term that isn't live is a state problem, not a bid problem: send it back to HEALTH rather than pricing a target that can't serve.

Show the layer table, expected outcome, conservative / recommended / aggressive, and only the relevant one-line flags (🚀 rocket · 🎯 critical — cut sized down · 🧭 position decision · 🚧 capped — fix budget before raising · ⚫ not live — state problem · 🛑 pause blocked · ⚠ no strategic context · 📊 thin data + source · ⏳ last change hasn't read yet · 📉 CTR declining = listing · 📦 low inventory · 🏷 promo · 🔄 organic rank 1–5 · 🔀 search-term split · 🔁 stacked with another ad type · 📈 diminishing returns · 📊 placement skew · 🆕 competitor · 📅 event · 🔙 history · 💰 rebalance). Portfolio scope: sort rockets → spend → underperformers → low volume; roll up; surface conflicts. Emit the change set for COMMIT.

---

## MODE: ROADMAP

Stages start on evidence, not dates.

```
Give each stage a projected date so the plan is schedulable, derive that date from current volumes,
and state what actually closes it.

1 TURN ON WHAT'S OFF   now · dark terms first — build, un-pause or unblock the priority terms that
                       aren't running. The cheapest revenue in the account and the fastest to confirm.
2 STOP THE BLEED       now, highest spend first · staged de-funding, sized per Sizing and timing
                       closes when the reduction is confirmed in a fresh pull
3 PROTECT              parallel · protected + C1–C4 at their clearing floors, uncapped, fenced, own pools
                       closes when cap hits on C1–C4 have stopped long enough to be a pattern AND
                       protected spend is landing near intent
4 CONSOLIDATE          starts when 2 closes · fragmentation and stacking fixes first (clean as fast as the
                       affected terms re-accumulate data), rebuilds after (they read later)
5 REBUILD THE OFFENSE  starts when 3 has held AND blended ACOS is near target · roots in ARCHITECTURE
                       order, each gated
6 GUARDRAILS           ongoing, paced by accumulation: harvest→exact and negatives as fast as new search
                       terms pile up · cap and state audit when spend or structure moves · KEYWORDS→HEALTH
                       when the ledger goes stale · full run when the architecture itself is in question
```
Per root: gate (indexed for the term · prior root holding at target long enough to be a trend · enough reviews that CVR has stopped swinging · budget that can deliver the derived click count) · ramp (phrase at the clearing floor for signal → exact once phase 1 has read and its ACOS is within reach → full funding once it holds across enough clicks to trust) · three checkpoints, each with a date AND the evidence condition behind it: rank moving toward the proximity band (timed to when rank would plausibly respond at this root's volume; miss → check indexing before bids), ACOS closing on target (timed to enough clicks to separate it from the starting rate; miss → match type / search-term split before budget), TACoS share within plan (timed to a full purchase-and-return cycle; over → gate the next root) · safe and aggressive paths · **negate-on-promotion** in the source campaign, promotion day. Reconcile inputs first (a stale diagnosis → offer a refresh). Check-in on the 2–3 most consequential calls before locking; "just go" → assumptions logged. Pre-fill the check-in table with conditions as well as dates.

---

## MODE: COMMIT (+ change tracking)

The only mode that writes to a live account. Baseline captured at write time from live data.

### Commit

Assemble the change set (BIDS rows, TRIAGE actions in scope, ROADMAP turn-on and negate-on-promotion rows, ROCKETS builds) · **write-time guards** (no rocket paused or below its clearing floor; no ⭐ or protected cut below the clearing CPC without an explicit position decision on the row; no pause on protected/C1–C4; KILL only as staged de-funding; sacred cow only via fence verdict; **every row carries a sizing rationale and a derived check date or it isn't ready to write**) — rejected rows listed with their rule · capture baseline (spend/sales/orders/clicks/ACOS over a window long enough to be readable for that entity, plus rank and TACoS) · **conflict detection** over the last 60 days (contradiction <21d without linked reversal · broken client commitment · several high-risk changes stacked inside one readable window · prior unmeasured entry) · **print every row** · gate: `recommend` → work order + checklist, nothing pushed · `gated-write` → explicit confirmation, row by row allowed, unattended → write the proposal out and stop · push one atomic change at a time, read back, never retry blindly.

### Change tracking — only build a log if one doesn't already exist

**Ask before you duplicate.** Many teams already track changes: the ads platform's own change history or activity log, a PM tool, a shared sheet, a client-facing status doc. A second log nobody maintains is worse than no log.

On first use for a brand — or whenever `CHANGE_LOG: auto` and the destination is unknown — ask once:

> "Do you already track account changes anywhere — your ads platform's change log, a sheet, a project tool? If so I'll read from there instead of keeping a second record. If not, I'll hand you each entry as text you can keep, or write it wherever you'd like."

Then route:

**`external`** — a log already exists. **Read from it, don't write a parallel one.** Pull it for causal analysis and impact checks. If the ads platform's change history is machine-readable, prefer it — it's automatic and complete. Where their log is missing the fields impact analysis needs (baseline, expected outcome, why), hand those back as text to append rather than starting a competing system.

**`file`** — the user wants persistence and file writing is available. Write `STATE_DIR/journal/index.json` plus one file per entry.

**`chat`** (default when nothing exists) — **emit the entry as plain text in the conversation**, formatted to be copied and kept, and to be pasted back into a future chat so this skill can read it as history. Say plainly what that means: without a persistent store the skill only knows what's in the current conversation or what gets pasted back. Offer once — not repeatedly — to put it somewhere durable instead.

```
── PPC CHANGE ─────────────────────────────────
ID        <INITIALS>-<YYYY-MM>-<###>        Date  <date>
Brand     <brand>                          Type  ppc-bid | ppc-budget | ppc-structure | ppc-targeting | ppc-state
Change    <what changed, plainly>
Why       <reasoning — the field that makes this useful later>
Before    spend $X · sales $X · ACOS X% · rank X · TACoS X%   (captured <date>)
Expected  <what should happen, by when>
Risk      LOW | MEDIUM | HIGH          Client aware  yes | no
Check on  <derived date> — <the evidence condition: "~60 clicks at ~31/wk" or "a full rank cycle">
───────────────────────────────────────────────
```

Risk scoring, whichever destination: **HIGH** = anything that could move a material share of account spend or revenue before it can be read — pausing a campaign that carries real volume, a bulk bid or budget change large relative to what it's changing, or anything touching C1–C4, protected targets or rockets. Judge it against this account's own scale, not fixed thresholds. HIGH needs a baseline, a rollback note and a client-aware flag before it saves.

### Review — "why did ACOS move", "did that change work"

Read history from wherever it lives (their tool, the files, or what's in this conversation). If none is reachable, say so and work from live data alone — naming that as the limitation rather than guessing.

**Causal:** entries in the 30 days before the shift, relevance by change type — ACOS ← bid 0.9 / targeting 0.7 / budget 0.6; TACoS ← inventory 0.8 / budget 0.8 / listing 0.7; rank ← listing 0.9 / inventory 0.9 / targeting 0.8. Confidence is high when the relevance weight is strong and the change landed close enough to the shift that little else intervened — and "close enough" scales with the entity's click rate. Flag windows with no logged change — the cause is external, or it was never recorded; both are worth knowing.

**Impact:** read at the entry's own check point — when it has the clicks the decision needs, later for structural changes. Earlier reads are allowed but labelled provisional, with how much evidence has arrived. Worked · Partial · No impact · Backfired. Name confounders in the window. Write the result back where the entry lives, or hand it back as text.

**Open loops:** entries past their check date with no result recorded, always listed.

---

## MODE: REPORT

The human deliverable. In chat first, in full; then a self-contained HTML (neutral dark, no external deps) where file output is available; offer PDF.

Order: what changed since last time (re-runs) · header with data tiers used and ad types in scope · **thesis** · **what it's costing and what it's leaving on the table** (one deduped number each, then the top 5) · account read + stage scores · the nine-point audit, every point found-and-priced or checked-and-clear · who buys and what converts (three shares + index; top attributes and indexation) · economics (stack, break-even, target, client gap, budget verdict, sensitivity) · spend by tier vs. recommended · architecture (tiers, C1–C4, protected with citations, ad-type ownership) · rockets · keep/migrate/kill · plan with triggers and root checkpoints · bids rollup · what was changed + open loops · eight risks · assumptions, gaps, confidence (overall = lowest of top-5) · appendix. Every number with comparison or cause; every term with plain-English on first use; whole numbers except ROAS and CPC. Client version on request: leads with the best true thing, one honest problem with its fix, no jargon or IDs, self-contained bullets, never contradicts the internal version, never auto-sent; `COMPANY_NAME` applies here only.

---

## MODE: SNAPSHOT

One brand, one period (default last 7 days + MTD, widened when the account is too thin to read at that resolution), off the cheapest data first per Phase 0: this conversation → prior outputs and change history → a KPI sheet if one exists (confirm tab and brand column every time) → live ads platform → total sales → rank/search terms only to explain a move.

Build the real story first (numbers with comparisons and direction, wins, problems, in-progress as its own category, grounded causes or "cause unclear", decisions needed). Then: Overview (2–4 sentences) · KPIs (spend, ad sales, total sales → TACoS, ACOS vs goal 🟢≤0 🟡0–3 🔴>3 pts, pacing 0.90–1.10 on track) · What's working · What's broken · In progress · Needs a decision. Cut empty sections. Too few orders in the period for the numbers to be stable → low-volume caveat at top, no decimal precision, and say what period would actually be readable. Rates in points, currency and counts in %, whole numbers except ROAS and CPC. Bullets self-contained. Client version on request, same rules as REPORT.

---

## Standalone behavior

Each mode's minimum inputs, when nothing earlier exists in the conversation. Phase 0 runs first in every case — the "minimum" is what's needed *after* the sweep comes back empty.

| Mode | Minimum to run | Then |
|---|---|---|
| SCOPE | brand | resolves the rest |
| CUSTOMERS | brand + listing (or ASIN) | reconstructs from listing + reviews if no research |
| KEYWORDS | brand + ad data (live or export) | Avatar column null and flagged if CUSTOMERS didn't run; state checks need the bulk file's status columns |
| HEALTH | a ledger (this conversation, a prior output, or an export) | cannot run from a description of the account |
| ECONOMICS | ASP, COGS, fees, CVR, ad-sales share, budget, goal | asks once for the six-field stack |
| ARCHITECTURE | customer model + health + economics | runs them first if missing |
| ROCKETS | target keyword + brand | acquires SV, rank, candidates, portfolio CPC; stops without the first three |
| TRIAGE | ledger + architecture | no rank data → no KILL verdicts |
| BIDS | keyword(s) + recent performance | target ACOS flagged unverified without ECONOMICS |
| ROADMAP | triage (+ bids) | launch archetypes use phase gates |
| COMMIT | a change set, or a change to log, or history to review | never invents a change set |
| REPORT / SNAPSHOT | whatever exists | renders gaps as labeled gaps |

Every output states which tier filled each data class and which numbers are weaker as a result.

## Business context and guardrails (white-label)

- This skill is white-label: never hard-code a business, brand, person, account or file. Get context at run time.
- **Pull context first.** Check what the user gave, the account's memory, project files and instructions, and connected tools for the business this run is about: what it does, audience, voice, approved claims, standing rules, and brands or people to keep separate. Ask once, batched, only for what is still missing. In a scheduled or unattended run, don't ask; note what was missing.
- Use only the context of the business this run is about; never mix in another client's or brand's details.
- **Final guardrail pass.** Before anything leaves the session (send, post, publish, spend, delete, share externally, change a live account or automation), look for any guardrail, compliance, legal, brand-safety or send-check skill available in this session, matched by what it does, not by name, and run every one whose trigger fits. If none is available, ask once whether a check exists. A guardrail block always wins. Say in one line which checks ran.

---

**More free skills, updates and help:** join the Growth 1 Skool community at https://www.growth1agency.com/skool
