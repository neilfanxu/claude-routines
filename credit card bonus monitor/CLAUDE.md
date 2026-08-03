# Credit Card Bonus Monitor

## Purpose
Scheduled routine to search Canadian credit card welcome bonus offers and surface the best opportunities for this user based on their spending profile.

---

## User Profile

| Field | Value |
|-------|-------|
| Monthly spending | ~$1,000 CAD |
| Already held (ineligible) | Amex Cobalt, Amex Marriott Bonvoy, TD First Class Travel Visa Infinite, Scotiabank Momentum Visa Infinite+ |

> Before each run, check whether the user has acquired any new cards and update the ineligible list accordingly.

---

## Step-by-Step Instructions

### 1 — Search Sources (run in parallel)
Search all five sites for current welcome bonus offers. Use the current month and year in queries.

| Site | Example query |
|------|--------------|
| pointswise.ca | `best Canadian credit card welcome bonus [month year] site:pointswise.ca` |
| princeoftravel.com | `best Canadian credit card offers [month year] site:princeoftravel.com` |
| milesopedia.com | `best credit card welcome bonus Canada [year] site:milesopedia.com` |
| rewardscanada.ca | `best Canadian credit card sign-up bonus [year] site:rewardscanada.ca` |
| frugalflyer.ca | `top Canadian credit card welcome bonus [month year] site:frugalflyer.ca` |

Also run a general search: `Canada credit card welcome bonus historical high [year]` to check for elevated or all-time-high offers.

---

### 2 — Filter Eligible Cards
Exclude any card the user already holds (see User Profile above). Note: some issuers restrict the welcome bonus to new cardholders who have not held that specific card within the past 12–24 months — flag if uncertain.

---

### 3 — Calculate Net Value
**Net Value = Full Bonus Value (CAD) − Annual Fee**

Rules:
- If annual fee is waived in year 1, use **$0** for the fee in the net value calculation.
- If the full bonus spans multiple years (e.g., a 17-month structure requiring two annual fees), subtract **both** annual fees from the total bonus value.
- **Include only cards where net value exceeds $300 CAD.**
- Show year-1-only net value as a footnote where the bonus structure spans multiple years.

---

### 4 — Point Valuations
Use these CAD valuations (tuned to this user's redemption style — a deliberate redeemer who will use alert tools and the RBC fixed chart). Update them if you find more current data from the sources above.

| Program | Value per Point | Basis |
|---------|----------------|-------|
| Amex Membership Rewards (MR) | 1.8¢ CAD | = Aeroplan; MR transfers 1:1 to Aeroplan, so it can't be worth less. Slight optionality premium (Flying Blue, Avios, Virgin) ignored for simplicity. |
| Aeroplan | 1.8¢ CAD | Above published "recommended" (1.4–1.6¢) but matches real achieved redemptions (AwardWallet ~1.86¢) when seats are found deliberately. |
| RBC Avion | 1.5¢ CAD | Driven by the **Air Travel Redemption Schedule** (fixed chart), not transfer gymnastics. 1.3¢ lazy → 2.0¢+ strategic; 1.5¢ is the fair planning midpoint. |
| Scene+ | 1.0¢ CAD (fixed) | Flat redemption rate. |
| BMO Rewards | 0.67¢ CAD | Travel redemption. |
| WestJet Dollars | 1.0¢ CAD | Capped value. |
| TD Rewards | 0.5¢ CAD | — |
| VIPorter | 1.22¢ CAD | — |

**Key principle (MR = Aeroplan):** Amex MR's dominant exit is a 1:1 transfer to Aeroplan, so the two currencies are valued equally. Never set MR above Aeroplan by more than a token optionality premium.

**Redemption notes (carry forward each run):**
- **Aeroplan / MR need award availability** — there must be an award seat for the points to work. Hitting the 1.8¢ figure consistently means hunting availability. The user is a beginner at this; recommend an award-alert tool: **[seats.aero](https://seats.aero/aeroplan)** ($9.99/mo) tracks Aeroplan natively and sends SMS/email alerts. These tools *alert*, they do **not** auto-book — the user still books manually when pinged.
- **RBC Avion's edge is the fixed chart** — the Air Travel Redemption Schedule needs **no award availability**: if a paid seat exists on any airline, points can buy it (no blackouts). Best value comes from booking near the top of each price band (e.g., 15k pts for a ~$340 flight ≈ 2.27¢). For a beginner this is often the *easier* path than Aeroplan award hunting.
- **RBC → American Airlines AAdvantage** is a niche power-play: RBC is the only way to earn AAdvantage in Canada (no AA co-brand cards here), unlocking oneworld premium cabins with no fuel surcharges — but the ratio is poor (1,000 Avion → 750 AA, Elite/Privilege tier only). Scarcity value, not raw cpp.

---

### 5 — Spending Feasibility
Assess each card's spending requirement against the ~$1,000/month budget:

| Label | Threshold |
|-------|-----------|
| ✅ ACHIEVABLE | $3,000–$6,000 in 3–6 months |
| ⚠️ MODERATE | Slightly above budget but manageable with effort (e.g., $5,000 in 3 months) |
| ⚠️ HIGH | Significantly above budget (e.g., $7,500+ in 3 months) — flag but do NOT exclude |
| ❌ NOT ACHIEVABLE | Far beyond $12,000/year budget (e.g., $45,000/year tiers) |

Tip: mention manufactured-spend options (PaySimply for taxes, Plastiq for rent) for HIGH-tier cards.

---

### 6 — Historical High Check
For each card, research whether the current offer is elevated compared to its history. Check:
- pointswise.ca (especially `/amex-canada-history-changelog/` for Amex cards)
- princeoftravel.com deal history pages
- Search: `[card name] historical welcome bonus all-time high Canada`

Label each card with one of:

| Label | Meaning |
|-------|---------|
| 🏆 All-time high | Matches or exceeds the card's all-time best offer |
| 📈 Near historical high | Within ~15% of the all-time high |
| ➖ Standard offer | The card's typical baseline welcome bonus |
| 📉 Below average | Below the card's usual offer — worth waiting for a better offer |

---

### 7 — Output Table
Rank cards by **net value** (highest first). Include all columns below:

| Rank | Card | Welcome Bonus | Bonus Value | Annual Fee | Net Value | Spend Requirement | Timeline | Feasibility | Historical? |
|------|------|--------------|------------|-----------|-----------|------------------|----------|-------------|-------------|

---

### 8 — Offer Tier Breakdown & Achievability
The headline bonus number is often misleading, because most welcome offers are **tiered** — you earn a chunk for each spending milestone, and you keep whatever tiers you complete even if you don't hit them all. Big headline numbers frequently hide a final tier requiring far more spend than this user does (e.g., $45,000/year), which is unreachable at ~$1,000/month.

In a **separate section** (not the main table — too much to cram in), break down each card's tiers. For each tier list:
- **Reward** (points/cash for that tier)
- **Spend trigger** (e.g., "$3,000 in first 90 days")
- **Deadline** (the window for that tier)
- **Achievability flag** at ~$1,000/month organic spend: ✅ achievable / ⚠️ stretch / ❌ out of reach (needs manufactured spend)

Then state, per card:
- **Headline points** (sum of all tiers) vs **Realistically achievable points** (sum of only ✅/⚠️ tiers at organic spend)
- A **"realistic net value"** computed on achievable points only — this is the number that actually matters for this user, and it can reorder the rankings dramatically (boring fully-achievable cards often beat flashy cards whose top tiers are unreachable).

Note manufactured-spend options (PaySimply for taxes/bills, Plastiq for rent) where they would unlock an otherwise-unreachable tier, so the user can decide if the effort is worth it.

**Watch "anniversary" / 12-month-spend tiers:** a tier like "15,000 points when you spend $12,000 within 12 months" only posts around the **account anniversary**, and the **second-year annual fee typically posts at the same time**. Always flag this:
- The cardholder must keep the account open through month 12 to trigger it — cancelling early forfeits the tier.
- They can usually cancel or downgrade right after the points post and request a **pro-rated annual-fee refund**.
- The tier's points almost always outweigh the year-2 fee, but surface the timing so it isn't a surprise.

---

### 9 — Top 3 Notes
For the three highest net-value cards, add a one-sentence note covering:
- Why it suits a ~$1,000/month spender (or a key caveat)
- Any urgency (offer expiry)
- Manufactured-spend options if spending requirement is HIGH

---

### 10 — Urgent Deadlines
Surface any offer expiring within **30 days** prominently at the top of the report with exact days remaining.

---

### 11 — Notify
Send a push notification summarising:
- The top opportunity by net value
- Any urgent deadlines (offers expiring within 30 days)
- Whether any current offer is at an all-time high

---

## Reference: Last Run Results (August 3, 2026)

> Valuations applied: **MR = Aeroplan = 1.8¢, Avion = 1.5¢, Scene+ = 1.0¢, BMO Rewards = 0.67¢, VIPorter = 1.22¢.** No change to valuations this run.
> ⚠️ This table ranks by **headline** net value (all tiers completed). See the **Offer Tier Breakdown** below for what's *realistically* achievable at ~$1,000/month — it reorders the list significantly.
>
> **Changes since July 27:** (1) **The Amex Platinum / Aeroplan Reserve / Gold July 28 deadline has now passed.** Platinum's 170k and Reserve's 150k promos are confirmed expired; Amex's own site shows Aeroplan Reserve reverted to a standard **85,000-point** offer (60k/$7,500-3mo + 25k on a purchase in month 13) — a steep drop from its 150k all-time-high promo, now dropped out of the top of the ranking entirely. Platinum's replacement offer could not be confirmed with a reliable figure this run (sources only note it "reverted to something lower"); **excluded from the ranked table — verify at amex.ca before applying.** Amex Gold's 60,000-point structure survived unchanged and simply reopened under a **new offer window (Jul 29 – Sep 22, 2026)** — no longer time-pressured. (2) **NEW CARD ADDED to monitor: CIBC Aeroplan Visa Infinite *Privilege*** — a higher tier than the standard CIBC Aeroplan card already tracked, offering up to **100,000 Aeroplan points** ($599 AF, no confirmed yr-1 waiver). Headline net ($1,201) is the highest in the table, but the $25,000/12-month anniversary tier (60% of the points) is far beyond this user's budget — realistic organic net is only $301, barely above threshold. (3) **TD Aeroplan increased 40,000 → 45,000 points** (anniversary tier 15k → 20k, still exactly $1,000/mo), pushing its realistic net from $720 → $810 — now the #3 realistic pick. (4) **BMO Ascend decreased 115,000 → 100,000 points** (total spend bar unchanged at ~$20k/yr) — realistic net with light MS drops $771 → $670. (5) **Scotiabank Passport's 60,000-point offer, previously labelled a standard offer, is confirmed by Prince of Travel as a "record" (all-time-high) offer** — label upgraded to 🏆 this run — **and it expires TODAY, August 3, 2026 (0 days left).** This is the single most time-critical item this run. (6) RBC Avion's 55,000-point offer is unchanged, now 9 days from its August 12 deadline.

| Rank | Card | Welcome Bonus | Bonus Value | Annual Fee | Net Value | Spend Requirement | Timeline | Feasibility | Historical? |
|------|------|--------------|------------|-----------|-----------|------------------|----------|-------------|-------------|
| 1 | CIBC Aeroplan Visa Infinite **Privilege** 🆕 | 100,000 Aeroplan pts¹ | $1,800 | $599 (no yr-1 waiver confirmed) | $1,201 | $1k/2mo + $5k/4mo + $25k/12mo (anniversary) | 12 months | ⚠️ HIGH (top tier needs $25k/yr — far above budget) | ❔ Unconfirmed vs. ATH — new to monitor, verify at cibc.com |
| 2 | CIBC Aeroplan Visa Infinite | 50,000 Aeroplan pts² | $900 | $139 (waived yr 1) | $900 | First purchase + $6k/6mo + $12k/12mo | 12 months | ✅ ACHIEVABLE | 📈 Near historical high (unchanged this run) |
| 3 | BMO VIPorter World Elite MC | 70,000 VIPorter pts | $854 | $0 (waived yr 1) | $854³ | $5k/110d + $9k/180d + $18k/12mo | 12 months | ⚠️ HIGH (all tiers need manufactured spend) | ➖ Standard offer |
| 4 | Amex Gold Rewards Card | 60,000 MR pts | $1,080 | $250 | $830 | $1k/billing period × 12 months | 12 months | ✅ ACHIEVABLE (tight — must use as primary card) | ➖ Standard offer (fresh window, no longer urgent — ends Sep 22, 50 days) |
| 5 | TD Aeroplan Visa Infinite | 45,000 Aeroplan pts⁴ | $810 | $139 (waived yr 1) | $810 | First purchase + $3k/90 days + $12k/12mo | 12 months | ✅ ACHIEVABLE | 📈 Near historical high (up from 40k; "highest in 1 year" per Flytrippers) |
| 6 | RBC Avion Visa Infinite | 55,000 Avion pts | $825 | $120 | $705 | 35k auto on approval + $5k/6mo | 12 months | ✅ ACHIEVABLE | ➖ Standard offer (unchanged; ends Aug 12, **9 days**) |
| 7 | BMO Ascend World Elite MC | 100,000 BMO Rewards pts⁵ | $670 | $0 (waived yr 1) | $670 | ~$5k/110d + ~$10k/180d + ~$20k/12mo total | 12 months | ⚠️ MODERATE (light MS needed for full bonus) | ➖ Standard offer (down from 115k — verify tier split at bmo.com) |
| 8 | Scotiabank Passport VI+ | 60,000 Scene+ pts | $600 | $150 | $450 | $2k/3mo + $10k/6mo + $40k/12mo | 12 months | ⚠️ PARTIAL | 🏆 All-time high ("record" per Prince of Travel) — **ends TODAY, Aug 3, 0 days left** |
| 9 | Amex Aeroplan Reserve | 85,000 Aeroplan pts⁶ | $1,530 | $599 × 2 yrs | $332 | $7.5k/3mo + spend in mo 13 | 13 months | ❌ NOT ACHIEVABLE (tier 1 needs $2.5k/mo) | 📉 Below average — reverted from 150k all-time-high promo (ended Jul 28) |

¹ CIBC Aeroplan Visa Infinite Privilege — new addition to the monitor this run (a distinct, higher-tier card from the standard CIBC Aeroplan Visa Infinite already tracked below). 10,000 pts ($1,000/2 statement periods) + 40,000 pts ($5,000/4 statement periods) + 50,000 pts (anniversary bonus, $25,000 net purchases/12 statement periods) = 100,000 total. No first-year fee waiver was found in sources — treat the full $599 as applying in year 1. **No confirmed offer-expiry date found — verify current status and terms at cibc.com before applying.**
² CIBC Aeroplan (standard) unchanged this run: 10,000 pts (first purchase) + 15,000 pts ($6,000/6mo) + 25,000 pts ($12,000/12mo anniversary) = 50,000 total. Net = 50,000 × 1.8¢ − $0 (AF waived yr1) = **$900**.
³ BMO VIPorter unchanged from last run — structure and figures carried forward. Organic achievable at $1k/mo = $0; with moderate manufactured spend (PaySimply ~$1.3k for tier 1 + $3k for tier 2): 40k pts × 1.22¢ = $488 net (yr1 AF waived).
⁴ TD Aeroplan increased this run: 10,000 pts (first purchase) + 15,000 pts ($3,000/90 days) + 20,000 pts ($12,000/12mo anniversary, up from 15,000) = 45,000 total, up from 40,000. Net = 45,000 × 1.8¢ − $0 (AF waived yr1) = **$810**.
⁵ BMO Ascend decreased this run: 45,000 pts ($5,000/110 days) + 20,000 pts ($10,000 cumulative/180 days) + 35,000 pts ($20,000 cumulative/365 days) = 100,000 total, down from 115,000. Total spend requirement of ~$20,000/yr unchanged. **Verify exact tier amounts at bmo.com before applying.** Valid until October 31, 2026.
⁶ Amex Aeroplan Reserve's 150,000-point all-time-high promo (tracked last run) expired July 28, 2026 as scheduled. Amex's official site now shows a reverted standard offer: 60,000 pts ($7,500/3mo) + 25,000 pts (a purchase in month 13) = 85,000 total. Net over 13 months (both annual fees apply, since the account must stay open past the year-1 renewal to reach month 13) = 85,000 × 1.8¢ − ($599 × 2) = **$332**. Year-1-only net (tier 1 alone): 60,000 × 1.8¢ − $599 = **$481**.

*Amex Platinum Card:* its 170,000-point all-time-high promo also expired July 28, 2026. Sources confirm the offer reverted to something lower but disagree on the exact new figure and tier structure — **excluded from the ranked table this run; check amex.ca directly for the current live offer** before drawing conclusions about its value.

### Offer Tier Breakdown & Achievability (at ~$1,000/month organic spend)

Achievability key: ✅ achievable · ⚠️ stretch · ❌ out of reach without manufactured spend

| Card | Tier reward | Spend trigger | Window | At $1k/mo |
|------|------------|--------------|--------|-----------|
| **CIBC Aeroplan Privilege** 🆕 | 10,000 Aero | $1,000 | 2 statement periods | ✅ |
| | 40,000 Aero | $5,000 | 4 statement periods | ⚠️ (~$1,250/mo needed — a stretch, but plausible) |
| | 50,000 Aero | $25,000 (anniversary) | 12 statement periods | ❌ (~$2,083/mo needed; ~$13,000/yr MS gap — heavy MS required) |
| **CIBC Aeroplan (standard)** | 10,000 Aero | first purchase | — | ✅ |
| | 15,000 Aero | $6,000 | 6 mo | ✅ |
| | 25,000 Aero | $12,000 | 12 mo | ✅ |
| **BMO VIPorter** | 20,000 VIPorter | $5,000 | 110 days | ❌ organic (~$3,667 organic; ~$1,333 MS gap — manageable via PaySimply) |
| | 20,000 VIPorter | $9,000 | 180 days | ❌ organic (~$6,000 organic; ~$3,000 MS gap) |
| | 30,000 VIPorter | $18,000 | 12 mo | ❌ (~$6k MS gap on top of organic $12k) |
| **Amex Gold Rewards** | 5,000 MR × 12 | $1,000/billing period | each of 12 months | ✅ (must route ALL spending to this card; user holds Cobalt — can't split spend or you lose any month under $1k) |
| **TD Aeroplan** | 10,000 Aero | first purchase | — | ✅ |
| | 15,000 Aero | $3,000 | 90 days | ✅ |
| | 20,000 Aero | $12,000 (anniversary) | 12 mo | ✅ (exactly $1k/mo) |
| **RBC Avion** | 35,000 Avion | none (on approval) | — | ✅ |
| | 20,000 Avion | $5,000 | 6 mo | ✅ ($833/mo) |
| **BMO Ascend** (verify split) | 45,000 BMO | $5,000 | 110 days | ⚠️ (~$1,364/mo needed; ~$1,333 MS gap) |
| | 20,000 BMO | $10,000 cumulative | 180 days | ⚠️ (~$1,667/mo needed; ~$3,000 MS gap) |
| | 35,000 BMO | $20,000 cumulative | 365 days | ⚠️ (~$8,000/yr MS gap on top of $12k organic) |
| **Scotiabank Passport VI+** | 40,000 Scene+ | $2,000 | 3 mo | ✅ ($667/mo) |
| | 10,000 Scene+ | $10,000 | 6 mo | ⚠️ ($1.67k/mo) |
| | 10,000 Scene+ | $40,000/yr (annual) | 12 mo | ❌ |
| **Amex Aeroplan Reserve** (reverted) | 60,000 Aero | $7,500 | 3 mo | ❌ (needs $2.5k/mo; ~$4.5k MS in 3mo unlocks this tier) |
| | 25,000 Aero | any purchase | month 13 | ✅ (trivial once tier 1 is cleared) |

> **Anniversary-tier note (TD, CIBC standard):** The final anniversary tier (TD 20k / CIBC standard 25k) requires $12,000 spend within 12 months and posts around the account anniversary — the same time the **second-year annual fee (~$139) posts**. Keep the card open through month 12 to earn it (cancelling early forfeits it), then cancel or downgrade and request a **pro-rated fee refund**. The points far exceed the fee either way — but don't cancel at month 11.
>
> **CIBC Aeroplan Privilege note:** unlike the standard CIBC Aeroplan card, this card's $599 annual fee has no confirmed year-1 waiver, and its anniversary tier requires $25,000/12mo — more than double this user's annual budget. Without manufactured spend, only tiers 1+2 (50,000 pts) are realistically achievable, for a modest $301 net after the $599 fee. Not recommended over the standard CIBC Aeroplan card unless manufactured spend is genuinely on the table for the anniversary tier.

### Realistic Achievable Ranking (organic spend only — the ranking that matters)

**No change at the top.** CIBC Aeroplan (standard) holds #1 for a second run, unchanged at $900. TD Aeroplan's point bump moves it up to #3, edging past RBC Avion. The new CIBC Privilege card lands mid-table — its headline net is the highest of any card this run, but its realistic (organic) net is modest because the anniversary tier requires far more spend than this user's budget allows. Amex Aeroplan Reserve falls to dead last after its all-time-high promo expired.

| Rank | Card | Achievable pts | Realistic net | vs. last run |
|------|------|---------------|--------------|-----------------|
| 1 | **CIBC Aeroplan (standard)** | 50,000 (FULL) | **$900** | unchanged |
| 2 | **Amex Gold Rewards** | 60,000 MR (FULL — must consolidate all spend; can't split with Cobalt) | **$830** | unchanged (no longer expiring — new window to Sep 22) |
| 3 | **TD Aeroplan** | 45,000 (FULL) | **$810** | $720 → $810 (points bumped 40k → 45k; moves up from #3 same rank, wider lead) |
| 4 | **RBC Avion** | 55,000 (FULL) | **$705** | unchanged (**expires Aug 12 — 9 days**) |
| 5 | **CIBC Aeroplan Privilege** 🆕 | 50,000 organic (tiers 1+2) / 100,000 with ~$13k/yr MS | **$301 organic / $1,201 with MS** | new to monitor |
| 6 | **BMO Ascend** | 0 organic / 100,000 with ~$8k/yr light MS | **$0 organic / $670 with MS** | $771 → $670 with MS (points dropped 115k → 100k) |
| 7 | **BMO VIPorter** | 0 organic / 40,000 with MS tiers 1+2 | **$0 organic / $488 with MS** | unchanged |
| 8 | Scotiabank Passport | 40,000 organic | $250 (below $300) | unchanged (**expires TODAY, Aug 3 — 0 days left**) |
| 9 | Amex Aeroplan Reserve | 25,000 organic only (tier 2, trivial once tier 1 cleared) | **−$748 organic** / **$332 with MS on tier 1** | was #8 at $121 organic / $782 with MS — dropped sharply after its 150k promo expired and reverted to 85k |

**Takeaway:** CIBC Aeroplan (standard) remains the best fully-organic pick at $900 net with no expiry pressure. TD Aeroplan's bump to 45k tightens its case as the best no-effort pairing alongside CIBC ($900 + $810 = $1,710 combined, both organic, different issuers). The new CIBC Aeroplan Privilege card looks dramatic on paper ($1,201 headline) but its $25k/12mo anniversary tier is out of reach without meaningful manufactured spend — treat it as a $301-net card unless MS is genuinely on the table. **The headline event this run is Scotiabank Passport: its 60,000-point offer is a confirmed all-time-high ("record") and expires today, August 3** — the deadline previously flagged with a week's notice has now arrived.

### Top 3 Notes (August 3, 2026)
1. **CIBC Aeroplan (standard)** (#1 realistic, $900) — Unchanged structure (10k first purchase + 15k/$6k-6mo + 25k anniversary/$12k-12mo), all tiers achievable at $1k/month, AF waived year 1. No expiry pressure — still the best single-card organic pick.
2. **Amex Gold Rewards** (#2 realistic, $830) — Unchanged structure (5,000 MR/billing period on $1,000 spend, fully achievable), now under a fresh offer window through September 22, 2026 — no immediate urgency, but still the strongest fully-organic Amex pick available.
3. **Scotiabank Passport VI+** (urgent, not a top realistic pick at $450 headline / $250 organic) — flagged here instead of by net value because its 60,000-point offer is confirmed by Prince of Travel to be an **all-time-high ("record")** offer, and it **expires today, August 3, 2026**. Side perks (6 lounge passes, no-FX fee) add value beyond the net-value figure. Last chance to apply is today.

### Urgent Deadlines (as of August 3, 2026)
| Deadline | Days Left | Card | Notes |
|----------|-----------|------|-------|
| **August 3, 2026** | **0 days — TODAY** | Scotiabank Passport Visa Infinite+ | **Last day to apply.** Confirmed all-time-high ("record") 60,000-point offer per Prince of Travel. Achievable net = $250 organic (below $300 threshold) but a 🏆 historic offer plus lounge/no-FX perks may justify it regardless. |
| August 12, 2026 | **9 days** | RBC Avion Visa Infinite | Unchanged 55k offer, $705 net, fully achievable in 6 months with no long hold required. |

---

## Notes on How This File Works

This file is `CLAUDE.md` stored at `credit card bonus monitor/CLAUDE.md` in the `neilfanxu/claude-routines` GitHub repository. Claude Code auto-reads `CLAUDE.md` files from the **current working directory** and parent directories upward.

- **If the routine runs from `credit card bonus monitor/`:** this file is auto-read with no extra steps.
- **If the routine runs from the repo root:** add the following line to the routine's task description:

  > "Read `credit card bonus monitor/CLAUDE.md` for full instructions before beginning."

Update the **Last Run Results** section at the end of each run so the next run has a baseline for comparison.
