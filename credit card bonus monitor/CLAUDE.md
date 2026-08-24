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

## Reference: Last Run Results (August 17, 2026)

> Valuations applied: **MR = Aeroplan = 1.8¢, Avion = 1.5¢, Scene+ = 1.0¢, BMO Rewards = 0.67¢, VIPorter = 1.22¢.** No change to valuations this run.
> ⚠️ This table ranks by **headline** net value (all tiers completed). See the **Offer Tier Breakdown** below for what's *realistically* achievable at ~$1,000/month — it reorders the list significantly.
> ⚠️ **Research note:** direct page fetches (WebFetch) were blocked for all source domains this run; findings below come from WebSearch result snippets, cross-checked against 2–3 independent queries per fact. Points where corroboration was thin are flagged individually — spot-check those against the issuer's site before applying.
>
> **Changes since August 3:** (1) **RBC Avion Visa Infinite jumped to a confirmed record-high 70,000 Avion points** (up from 55,000) in a new Aug 13 – Nov 25, 2026 window — net rises from $705 to $930, and it becomes the new #1 realistic pick *if* its (unconfirmed) second-tier spend threshold carried over unchanged from the prior offer — verify at rbc.com. (2) **Scotiabank Passport VI+'s record 60,000-point offer expired Aug 3 as scheduled** and was replaced Aug 4 by a much smaller 35,000-point offer — net falls to $200, below this monitor's $300 threshold, so it **drops out of the ranked table entirely**. (3) **TD Aeroplan's anniversary tier was quietly cut from 20,000 to 15,000 points** (total 45k → 40k) — net falls from $810 to $720. (4) **Amex Platinum's post-promo offer is now confirmed at 100,000 MR points** (down from its 170k all-time-high) — but with two annual fees required across its 15–17 month structure, full-term net is only ~$202 (using the commonly cited $799 AF, not reconfirmed this run), so it **stays excluded** from the ranked table; year-1-only net is ~$461. (5) **NEW CARD ADDED to monitor: Scotiabank Platinum American Express** — 100,000 Scene+ points, explicitly labelled an **all-time-high** offer by Prince of Travel/Milesopedia, $601 net, though tiers 1–2 need manufactured spend to be worthwhile organically. (6) CIBC Aeroplan (standard & Privilege), BMO VIPorter, Amex Gold, BMO Ascend, and Amex Aeroplan Reserve are all **unchanged** from the Aug 3 baseline. (7) **No offers are within 30 days of expiry this run** — a first for this monitor. (8) Noted but not added: BMO Eclipse Visa Infinite Privilege (up to 200,000 BMO pts) requires ~$75,000/yr cumulative spend — far beyond this profile even with manufactured spend; RBC Avion Visa Infinite Privilege (100,000 Avion pts, same Aug 13–Nov 25 window) targets a higher income bracket than this user's profile establishes.

| Rank | Card | Welcome Bonus | Bonus Value | Annual Fee | Net Value | Spend Requirement | Timeline | Feasibility | Historical? |
|------|------|--------------|------------|-----------|-----------|------------------|----------|-------------|-------------|
| 1 | CIBC Aeroplan Visa Infinite **Privilege** | 100,000 Aeroplan pts¹ | $1,800 | $599 (no yr-1 waiver confirmed) | $1,201 | $1k/2mo + $5k/4mo + $25k/12mo (anniversary) | 12 months | ⚠️ HIGH (top tier needs $25k/yr — far above budget) | ❔ Unconfirmed vs. ATH — verify at cibc.com |
| 2 | RBC Avion Visa Infinite 🆙 | 70,000 Avion pts² | $1,050 | $120 | $930 | 35k on approval + $5k/6mo (assumed) | 12 months | ✅ ACHIEVABLE (2nd-tier threshold assumed, unconfirmed) | 🏆 **All-time high (record)** — up from 55k, ends Nov 25, 100 days |
| 3 | CIBC Aeroplan Visa Infinite | 50,000 Aeroplan pts³ | $900 | $139 (waived yr 1) | $900 | First purchase + $6k/6mo + $12k/12mo | 12 months | ✅ ACHIEVABLE | 📈 Near historical high (unchanged) |
| 4 | BMO VIPorter World Elite MC | 70,000 VIPorter pts | $854 | $0 (waived yr 1) | $854⁴ | $5k/110d + $9k/180d + $18k/12mo | 12 months | ⚠️ HIGH (all tiers need manufactured spend) | ➖ Standard offer |
| 5 | Amex Gold Rewards Card | 60,000 MR pts | $1,080 | $250 | $830 | $1k/billing period × 12 months | 12 months | ✅ ACHIEVABLE (tight — must use as primary card) | ➖ Standard offer (window not reconfirmed — last known Jul 29–Sep 22) |
| 6 | TD Aeroplan Visa Infinite 🔻 | 40,000 Aeroplan pts⁵ | $720 | $0 (waived yr 1) | $720 | First purchase + $3k/90 days + $12k/12mo | 12 months | ✅ ACHIEVABLE | 📉 Below average (anniversary tier cut 20k → 15k; down from its own 2026 peak) |
| 7 | BMO Ascend World Elite MC | 100,000 BMO Rewards pts⁶ | $670 | $0 (waived yr 1) | $670 | ~$5k/110d + ~$10k/180d + ~$20k/12mo total | 12 months | ⚠️ MODERATE (light MS needed for full bonus) | ➖ Standard offer (a 115k sighting could not be corroborated — verify at bmo.com) |
| 8 | Scotiabank Platinum American Express 🆕 | 100,000 Scene+ pts⁷ | $1,000 | $399 | $601 | $5k/3mo + $10k/6mo (cumulative) + purchase in mo 14 | 14 months | ⚠️ HIGH (tiers 1–2 need manufactured spend) | 🏆 **All-time high** — ends Nov 1, 76 days |
| 9 | Amex Aeroplan Reserve | 85,000 Aeroplan pts⁸ | $1,530 | $599 × 2 yrs | $332 | $7.5k/3mo + purchase in mo 13 | 13 months | ❌ NOT ACHIEVABLE (tier 1 needs $2.5k/mo) | ➖ Standard offer (reverted from 150k ATH promo) |

¹ CIBC Aeroplan Privilege — unchanged this run: 10,000 pts ($1,000/2 statement periods) + 40,000 pts ($5,000/4 statement periods) + 50,000 pts (anniversary, $25,000/12 statement periods) = 100,000 total. $599 AF, no confirmed yr-1 waiver. **No confirmed offer-expiry date found — verify at cibc.com.**
² RBC Avion Visa Infinite — jumped this run: 35,000 pts (on approval, no spend, confirmed unchanged) + 35,000 pts (assumed $5,000/6mo — up from 20,000 pts on the same threshold in the prior 55k offer; **the new tier split could not be confirmed this run, verify at rbc.com**) = 70,000 total, up from 55,000. Called a "record-high" by Prince of Travel, Milesopedia, and Frugal Flyer. AF confirmed $120 (not $399 — that figure belongs to the separate Avion Visa Infinite *Privilege* card, which also jumped, to 100,000 pts, on the same Aug 13–Nov 25 window). Net = 70,000 × 1.5¢ − $120 = **$930**.
³ CIBC Aeroplan (standard) unchanged this run: 10,000 pts (first purchase) + 15,000 pts ($6,000/6mo) + 25,000 pts ($12,000/12mo anniversary) = 50,000 total. Net = 50,000 × 1.8¢ − $0 (AF waived yr1) = **$900**.
⁴ BMO VIPorter unchanged from last run — structure and figures carried forward. Organic achievable at $1k/mo = $0; with moderate manufactured spend (PaySimply ~$1.3k for tier 1 + $3k for tier 2): 40k pts × 1.22¢ = $488 net (yr1 AF waived).
⁵ TD Aeroplan decreased this run: 10,000 pts (first purchase) + 15,000 pts ($3,000/90 days) + 15,000 pts ($12,000/12mo anniversary, **down from 20,000**) = 40,000 total, down from 45,000. Net = 40,000 × 1.8¢ − $0 (AF waived yr1) = **$720**.
⁶ BMO Ascend unchanged from the Aug 3 baseline: 45,000 pts ($5,000/110 days) + 20,000 pts ($10,000 cumulative/180 days) + 35,000 pts ($20,000 cumulative/365 days) = 100,000 total. One promo source this run cited 115,000 pts, but a second check could not corroborate it as the standard public offer — **treat 100,000 as reliable; verify any higher figure at bmo.com.** Valid until October 31, 2026 (75 days).
⁷ Scotiabank Platinum American Express — new addition to the monitor this run. 60,000 pts ($5,000/3mo) + 20,000 pts ($10,000 cumulative/6mo) + 20,000 pts (any purchase in month 14) = 100,000 total. Explicitly labelled an all-time-high offer by Prince of Travel and Milesopedia. $399 AF (no waiver found). Net = 100,000 × 1.0¢ − $399 = **$601**. Window: Jul 2 – Nov 1, 2026 (76 days).
⁸ Amex Aeroplan Reserve unchanged from the Aug 3 baseline: 60,000 pts ($7,500/3mo) + 25,000 pts (a purchase in month 13) = 85,000 total. One source described the month-13 tier as requiring a "$2,500 purchase" rather than "any purchase" — a minor detail worth confirming, but it doesn't change the math since it's trivially cleared once tier 1 is done. Net over 13 months (both annual fees apply) = 85,000 × 1.8¢ − ($599 × 2) = **$332**. Year-1-only net (tier 1 alone): 60,000 × 1.8¢ − $599 = **$481**.

**Excluded from the ranked table (net value below $300):**
- *Scotiabank Passport VI+:* its 60,000-pt all-time-high offer expired Aug 3 as flagged last run. Replaced Aug 4 by a much smaller offer — 25,000 pts ($2,000/3mo) + 10,000 pts (annual bonus, $40,000/yr) = 35,000 total. Net = 35,000 × 1.0¢ − $150 = **$200** — below threshold. Window: Aug 4 – Nov 1, 2026.
- *Amex Platinum Card:* confirmed this run at 100,000 MR points (down from the 170k all-time-high that ended Jul 28), effective Jul 29, 2026 — 70,000 pts ($10,000/3mo) + 30,000 pts (purchase in months 15–17). Because the month-15–17 tier falls after the year-2 fee posts, both annual fees apply. Using the commonly cited $799 AF (**not reconfirmed this run — verify at amex.ca**): full-term net = 100,000 × 1.8¢ − ($799 × 2) = **$202** — below threshold. Year-1-only net (tier 1 alone): 70,000 × 1.8¢ − $799 = **$461**.

### Offer Tier Breakdown & Achievability (at ~$1,000/month organic spend)

Achievability key: ✅ achievable · ⚠️ stretch · ❌ out of reach without manufactured spend

| Card | Tier reward | Spend trigger | Window | At $1k/mo |
|------|------------|--------------|--------|-----------|
| **CIBC Aeroplan Privilege** | 10,000 Aero | $1,000 | 2 statement periods | ✅ |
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
| | 15,000 Aero | $12,000 (anniversary) | 12 mo | ✅ (exactly $1k/mo; down from 20,000 pts) |
| **RBC Avion** | 35,000 Avion | none (on approval) | — | ✅ |
| | 35,000 Avion | $5,000 (assumed) | 6 mo | ✅ ($833/mo) — up from 20,000 pts on the same assumed threshold; **unconfirmed this run** |
| **BMO Ascend** (verify split) | 45,000 BMO | $5,000 | 110 days | ⚠️ (~$1,364/mo needed; ~$1,333 MS gap) |
| | 20,000 BMO | $10,000 cumulative | 180 days | ⚠️ (~$1,667/mo needed; ~$3,000 MS gap) |
| | 35,000 BMO | $20,000 cumulative | 365 days | ⚠️ (~$8,000/yr MS gap on top of $12k organic) |
| **Scotiabank Platinum Amex** 🆕 | 60,000 Scene+ | $5,000 | 3 mo | ❌ (~$1,667/mo needed; ~$2,000 MS gap) |
| | 20,000 Scene+ | $10,000 cumulative | 6 mo | ❌ (~$1,667/mo needed; ~$4,000 MS gap) |
| | 20,000 Scene+ | any purchase | month 14 | ✅ (trivial once tiers above are cleared) |
| **Amex Aeroplan Reserve** | 60,000 Aero | $7,500 | 3 mo | ❌ (needs $2.5k/mo; ~$4.5k MS in 3mo unlocks this tier) |
| | 25,000 Aero | any purchase | month 13 | ✅ (trivial once tier 1 is cleared) |

> **Anniversary-tier note (TD, CIBC standard):** The final anniversary tier (TD 15k / CIBC standard 25k) requires $12,000 spend within 12 months and posts around the account anniversary — the same time the **second-year annual fee (~$139) posts**. Keep the card open through month 12 to earn it (cancelling early forfeits it), then cancel or downgrade and request a **pro-rated fee refund**. The points far exceed the fee either way — but don't cancel at month 11.
>
> **CIBC Aeroplan Privilege note:** unlike the standard CIBC Aeroplan card, this card's $599 annual fee has no confirmed year-1 waiver, and its anniversary tier requires $25,000/12mo — more than double this user's annual budget. Without manufactured spend, only tiers 1+2 (50,000 pts) are realistically achievable, for a modest $301 net after the $599 fee.
>
> **RBC Avion caveat:** the 70,000-pt headline assumes the second tier's $5,000/6mo spend threshold carried over unchanged from the prior 55k offer — this specific detail could not be confirmed this run (search snippets only reconfirmed the totals and the $120 AF). Treat the ✅ achievability flag as provisional until verified at rbc.com.

### Realistic Achievable Ranking (organic spend only — the ranking that matters)

**New #1, with a caveat.** RBC Avion's record-high jump makes it the top realistic pick at $930 — *if* its assumed tier-2 spend threshold holds — dethroning CIBC Aeroplan (standard) after two runs at #1. CIBC remains the safer bet since every one of its tiers is confirmed. TD Aeroplan slips from #3 to #4 after its anniversary-tier cut. Scotiabank Passport falls off the list entirely after its record offer expired and was replaced by a much smaller one.

| Rank | Card | Achievable pts | Realistic net | vs. last run |
|------|------|---------------|--------------|-----------------|
| 1 | **RBC Avion** 🆙 | 70,000 (FULL, if 2nd-tier threshold unchanged — unconfirmed) | **$930** | $705 → $930 (was #4; record-high jump 55k → 70k) |
| 2 | **CIBC Aeroplan (standard)** | 50,000 (FULL) | **$900** | unchanged (was #1 for 2 runs; now #2 pending RBC Avion confirmation) |
| 3 | **Amex Gold Rewards** | 60,000 MR (FULL — must consolidate all spend; can't split with Cobalt) | **$830** | unchanged |
| 4 | **TD Aeroplan** | 40,000 (FULL) | **$720** | $810 → $720 (anniversary tier cut 20k → 15k) |
| 5 | **CIBC Aeroplan Privilege** | 50,000 organic (tiers 1+2) / 100,000 with ~$13k/yr MS | **$301 organic / $1,201 with MS** | unchanged |
| 6 | **BMO Ascend** | 0 organic / 100,000 with ~$8k/yr light MS | **$0 organic / $670 with MS** | unchanged |
| 7 | **BMO VIPorter** | 0 organic / 40,000 with MS tiers 1+2 | **$0 organic / $488 with MS** | unchanged |
| 8 | **Scotiabank Platinum Amex** 🆕 | 20,000 organic (trivial tier only) / 100,000 with ~$6k MS | **−$199 organic / $601 with MS** | new to monitor |
| 9 | Amex Aeroplan Reserve | 25,000 organic only (tier 2, trivial once tier 1 cleared) | **−$748 organic / $332 with MS on tier 1** | unchanged |

**Takeaway:** RBC Avion's jump to a record 70,000-point offer — fully achievable organically at $833/month for the second tier — makes it the new #1 realistic pick at $930 net, unseating CIBC Aeroplan (standard) after two runs atop the ranking. Treat this with one caveat: RBC Avion's tier-2 spend threshold is an assumption carried forward from the prior offer, not a confirmed figure this run, so CIBC remains the "sure thing" until it's verified. TD Aeroplan's anniversary tier was quietly cut from 20k to 15k, trimming $90 off its net value. **The headline reversal this run is Scotiabank Passport:** its record-high 60k offer expired as scheduled and was replaced by a much smaller 35k offer that falls below this monitor's $300 threshold — it drops out of the ranked table entirely. A new all-time-high offer, Scotiabank Platinum Amex (100k Scene+, $601 net), joins the monitor, though it needs meaningful manufactured spend (~$6,000 over 6 months) to clear its first two tiers.

### Top 3 Notes (August 17, 2026)
1. **RBC Avion Visa Infinite** (#1 realistic & confirmed all-time-high, $930) — Jumped from 55,000 to a record-high 70,000 Avion points; 35,000 posts on approval with zero spend, and the remaining 35,000 is achievable well within the $1,000/month budget (~$833/mo) *if* the prior $5,000/6-month threshold carried over unchanged — verify at rbc.com before applying. Fixed-chart redemption (no award-seat hunting) makes this the easiest points to actually use. No urgency (window runs to Nov 25), but no reason to wait either.
2. **CIBC Aeroplan (standard)** (#2 realistic, $900) — Unchanged, fully achievable, AF waived year 1, no expiry pressure. Still the safest fully-organic pick since every tier is confirmed, unlike RBC Avion's tier-2 assumption above.
3. **Amex Gold Rewards** (#3 realistic, $830) — Unchanged 60,000 MR structure; fully achievable but only if ALL monthly spend routes to this card (can't split with an existing Cobalt). Its Jul 29–Sep 22 window couldn't be reconfirmed this run — if still accurate, ~36 days remain; verify before counting on it.

### Urgent Deadlines (as of August 17, 2026)
**None within 30 days this run** — a first for this monitor. For reference, the nearest windows: RBC Avion's new record offer runs to Nov 25, 2026 (100 days); Scotiabank Platinum Amex's all-time-high offer runs to Nov 1, 2026 (76 days); BMO VIPorter and BMO Ascend both run to Oct 31, 2026 (75 days).

---

## Notes on How This File Works

This file is `CLAUDE.md` stored at `credit card bonus monitor/CLAUDE.md` in the `neilfanxu/claude-routines` GitHub repository. Claude Code auto-reads `CLAUDE.md` files from the **current working directory** and parent directories upward.

- **If the routine runs from `credit card bonus monitor/`:** this file is auto-read with no extra steps.
- **If the routine runs from the repo root:** add the following line to the routine's task description:

  > "Read `credit card bonus monitor/CLAUDE.md` for full instructions before beginning."

Update the **Last Run Results** section at the end of each run so the next run has a baseline for comparison.
