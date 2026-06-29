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

## Reference: Last Run Results (June 29, 2026)

> Valuations applied: **MR = Aeroplan = 1.8¢, Avion = 1.5¢, Scene+ = 1.0¢, BMO Rewards = 0.67¢, VIPorter = 1.22¢.**
> ⚠️ This table ranks by **headline** net value (all tiers completed). See the **Offer Tier Breakdown** below for what's *realistically* achievable at ~$1,000/month — it reorders the list significantly.
>
> **Changes since June 22:** (1) Amex Platinum + Reserve are NOW within the 30-day expiry window (29 days to July 28) — both at all-time highs; action window closing. (2) Scotiabank Passport expires in **2 days** (July 1) — final alert, apply today or tomorrow. (3) RBC Avion record-high offer now 16 days left (July 15). (4) New entrant: BMO VIPorter World Elite MC evaluated for first time — up to $854 headline / $488 realistic with moderate manufactured spend. (5) CIBC Aeroplan: multiple sources now show a possible refreshed offer of 50k pts (10k first purchase + 20k for $6k/6mo + 20k anniversary); CIBC's own site still shows 45k — verify at cibc.com before applying.

| Rank | Card | Welcome Bonus | Bonus Value | Annual Fee | Net Value | Spend Requirement | Timeline | Feasibility | Historical? |
|------|------|--------------|------------|-----------|-----------|------------------|----------|-------------|-------------|
| 1 | Amex Aeroplan® Reserve | 150,000 Aeroplan pts | $2,700 | $599 × 2 yrs | $1,502¹ | $7.5k/3mo + $45k/12mo + purchase mo 15–17 | 17 months | ⚠️ HIGH | 🏆 All-time high (ends Jul 28, **29 days**) |
| 2 | Amex Platinum Card | 170,000 MR pts | $3,060 | $799 × 2 yrs | $1,462¹ | $10k/3mo + $45k/12mo + purchase mo 15–17 | 17 months | ⚠️ HIGH | 🏆 All-time high (ends Jul 28, **29 days**) |
| 3 | BMO VIPorter World Elite MC | 70,000 VIPorter pts | $854 | $0 (waived yr 1) | $854² | $5k/110d + $9k/180d + $18k/12mo | 12 months | ⚠️ HIGH (all tiers need manufactured spend) | ➖ Standard offer |
| 4 | Amex Gold Rewards Card | 60,000 MR pts | $1,080 | $250 | $830 | $1k/billing period × 12 months | 12 months | ✅ ACHIEVABLE (tight — must use as primary card) | ➖ Standard offer |
| 5 | CIBC Aeroplan Visa Infinite | 45,000 Aeroplan pts³ | $810 | $139 (waived yr 1) | $810 | First purchase + $6k/6mo + $12k/12mo | 12 months | ✅ ACHIEVABLE | ➖ Standard offer |
| 6 | RBC Avion Visa Infinite | 70,000 Avion pts | $1,050 | $120 × 2 yrs | $810⁴ | 35k auto on approval + $5k/6mo + 15k anniversary | 24 months | ✅ ACHIEVABLE | 🏆 Record high (ends Jul 15, **16 days**) |
| 7 | TD Aeroplan Visa Infinite | 40,000 Aeroplan pts | $720 | $139 (waived yr 1) | $720 | First purchase + $3k/90 days + $12k/12mo | 12 months | ✅ ACHIEVABLE | ➖ Standard offer |
| 8 | BMO Ascend World Elite MC | 100,000 BMO Rewards pts | $670 | $150 (waived yr 1) | $670 | $3k/3mo + $50k/12mo⁵ | 12 months | ⚠️ MODERATE (yr1 tier achievable) | ➖ Standard offer |
| 9 | Scotiabank Passport VI+ | 60,000 Scene+ pts | $600 | $150 | $450 | $2k/3mo + $10k/6mo + $40k/12mo | 12 months | ⚠️ PARTIAL | ➖ Standard offer (**expires Jul 1, 2 DAYS**) |

¹ Net value over 17 months, deducting two annual fees. Year-1-only net: Amex Aeroplan Reserve = $661 (70k pts × 1.8¢ − $599); Amex Platinum = $821 (90k pts × 1.8¢ − $799).
² BMO VIPorter headline net assumes all three tiers completed with manufactured spend. Organic achievable at $1k/mo = $0 (can't hit $5k/110d organically; ~$3,667 organic in that window). With moderate manufactured spend (PaySimply ~$1.3k for tier 1 + $3k for tier 2): 40k pts × 1.22¢ = **$488 net** (yr1 AF waived). VIPorter points have full value only on Porter Airlines routes; value may be lower if not a Porter flyer.
³ Possible refresh to 50k (10k first purchase + 20k for $6k/6mo + 20k anniversary) per Prince of Travel and Milesopedia; CIBC's own site still shows 45k. Net if confirmed 50k: **$900** (50k × 1.8¢ − $0 AF yr1). Verify at cibc.com before applying.
⁴ Net value over 24 months, deducting two annual fees. Year-1-only net = $705 (55k pts × 1.5¢ − $120 AF).
⁵ BMO Ascend offer structure (confirmed June 2026): 60k pts for $3k/3mo (achievable) + 40k pts for $50k/12mo (unreachable). Valid until October 31, 2026.

### Offer Tier Breakdown & Achievability (at ~$1,000/month organic spend)

Achievability key: ✅ achievable · ⚠️ stretch · ❌ out of reach without manufactured spend

| Card | Tier reward | Spend trigger | Window | At $1k/mo |
|------|------------|--------------|--------|-----------|
| **Amex Platinum** | 90,000 MR | $10,000 | 3 mo | ❌ (needs $3.3k/mo; ~$7k MS in 3mo via PaySimply/Plastiq unlocks this tier — $742 net over 17mo with tiers 1+3) |
| | 40,000 MR | $45,000 total | 12 mo | ❌ |
| | 40,000 MR | one purchase | mo 15–17 | ✅ |
| **Amex Aeroplan Reserve** | 70,000 Aero | $7,500 | 3 mo | ❌ (needs $2.5k/mo; ~$4.5k MS in 3mo unlocks this tier — $782 net over 17mo with tiers 1+3) |
| | 40,000 Aero | $45,000 total | 12 mo | ❌ |
| | 40,000 Aero | one purchase | mo 15–17 | ✅ |
| **BMO VIPorter** | 20,000 VIPorter | $5,000 | 110 days | ❌ organic (~$3,667 organic; ~$1,333 MS gap — manageable via PaySimply) |
| | 20,000 VIPorter | $9,000 | 180 days | ❌ organic (~$6,000 organic; ~$3,000 MS gap) |
| | 30,000 VIPorter | $18,000 | 12 mo | ❌ (~$6k MS gap on top of organic $12k) |
| **Amex Gold Rewards** | 5,000 MR × 12 | $1,000/billing period | each of 12 months | ✅ (must route ALL spending to this card; user holds Cobalt — can't split spend or you lose any month under $1k) |
| **CIBC Aeroplan** | 10,000 Aero | first purchase | — | ✅ |
| | 10,000 Aero | $6,000 | 6 mo | ✅ |
| | 25,000 Aero | $12,000 | 12 mo | ✅ |
| **RBC Avion** | 35,000 Avion | none (on approval) | — | ✅ |
| | 20,000 Avion | $5,000 | 6 mo | ✅ ($833/mo) |
| | 15,000 Avion | year-2 anniversary | mo 12+ | ⚠️ (must keep card open yr 2, then cancel + request pro-rated refund) |
| **TD Aeroplan** | 10,000 Aero | first purchase | — | ✅ |
| | 15,000 Aero | $3,000 | 90 days | ✅ |
| | 15,000 Aero | $12,000 (anniversary) | 12 mo | ✅ (exactly $1k/mo) |
| **BMO Ascend** | 60,000 BMO | $3,000 | 3 mo | ✅ ($1k/mo exactly) |
| | 40,000 BMO | $50,000 | 12 mo | ❌ |
| **Scotiabank Passport VI+** | 40,000 Scene+ | $2,000 | 3 mo | ✅ ($667/mo) |
| | 10,000 Scene+ | $10,000 | 6 mo | ⚠️ ($1.67k/mo) |
| | 10,000 Scene+ | $40,000/yr (annual) | 12 mo | ❌ |

> **Anniversary-tier note (TD, CIBC):** The final anniversary tier (TD 15k / CIBC 25k) requires $12,000 spend within 12 months and posts around the account anniversary — the same time the **second-year annual fee (~$139) posts**. Keep the card open through month 12 to earn it (cancelling early forfeits it), then cancel or downgrade and request a **pro-rated fee refund**. The points (~$270–450) far exceed the fee, so it's worth it either way — but don't cancel at month 11.

### Realistic Achievable Ranking (organic spend only — the ranking that matters)

**No change in top 4 this run.** BMO VIPorter added as new entrant — $0 organic, $488 with moderate manufactured spend. Amex Platinum/Reserve MS-assisted net values recalculated for clarity. Scotiabank Passport expires in 2 days.

| Rank | Card | Achievable pts | Realistic net | vs headline net |
|------|------|---------------|--------------|-----------------|
| 1 | **Amex Gold Rewards** | 60,000 MR (FULL — must consolidate all spend; can't split with Cobalt) | **$830** | unchanged |
| 2 | **CIBC Aeroplan** | 45,000 (FULL; possibly 50k — verify) | **$810** (→ $900 if 50k confirmed) | unchanged |
| 3 | **TD Aeroplan** | 40,000 (FULL) | **$720** | unchanged |
| 4 | **RBC Avion** | 55,000 yr 1 | **$705** | unchanged |
| 5 | **BMO Ascend** | 60,000 (first tier only) | **$402** | unchanged |
| 6 | **BMO VIPorter** | 0 organic / 40,000 with MS tiers 1+2 | **$0 organic / $488 with MS** | NEW entrant |
| 7 | Scotiabank Passport | 40,000 | $250 (below $300) | $450 → $250 (**expires Jul 1 — 2 days**) |
| 8 | Amex Aeroplan Reserve | 40k organic only | **$121 organic** / **$782 with MS (tier 1 + tier 3)** | $1,502 → $121 organic ⚠️ |
| 9 | Amex Platinum | 40k organic only | **−$79 organic** / **$742 with MS (tier 1 + tier 3)** | $1,462 → −$79 organic ⚠️ |

**Takeaway:** Rankings unchanged at the top. CIBC + TD Aeroplan pair ($1,530 combined organic net, AF waived year 1 on both) remains the strongest no-effort diversified strategy — apply to both simultaneously since they're different issuers. Amex Gold ($830, no expiry pressure) is still the best single-card organic pick. The Amex Platinum and Reserve are only worth it **with manufactured spend** (PaySimply/Plastiq to clear tier 1): Platinum → 130k pts = **$742 net over 17mo**; Reserve → 110k pts = **$782 net over 17mo**. Both expire July 28 — **29 days left**, now in the urgent window. BMO VIPorter ($488 with ~$4.3k MS over 6 months, AF waived) is a new option if comfortable with manufactured spend and Porter Airlines routes.

### Top 3 Notes (June 29, 2026)
1. **Amex Gold Rewards** (#1 realistic, $830) — Earns 5,000 MR/billing period on $1,000 spend; fully achievable at $1k/month over 12 months. Caveat: must consolidate all spend on Gold, forgoing Cobalt's category bonuses for a year. Standard offer, no expiry pressure — no urgency to rush.
2. **CIBC Aeroplan** (#2, $810) & **TD Aeroplan** (#3, $720) — Best pair play: AF waived year 1 on both, all tiers achievable organically at $1k/mo, different issuers so both holdable at once for ~$1,530 combined net. Hold each through month 12 to capture the anniversary tier before cancelling. CIBC offer may have been refreshed to 50k — verify before applying.
3. **RBC Avion Visa Infinite** (#4 realistic, $705 yr-1) — Easiest entry: 35k pts on approval with no spending required; fixed redemption chart means no award-seat hunting. **Record-high 70k offer ends July 15 — only 16 days left.** Apply this week to lock it in.

### Urgent Deadlines (as of June 29, 2026)
| Deadline | Days Left | Card | Notes |
|----------|-----------|------|-------|
| July 1, 2026 | **2 days** | Scotiabank Passport Visa Infinite+ | Achievable net = $250 (below $300 threshold) but side perks (6 lounge passes, no-FX fee) add standalone value. **Expires tomorrow — apply today or don't.** |
| July 15, 2026 | **16 days** | RBC Avion Visa Infinite | Top low-effort achievable pick at $705 yr-1 net; record-high 70k offer. Apply within the next week to leave processing buffer. |
| July 28, 2026 | **29 days** | Amex Platinum + Amex Aeroplan Reserve | Both at all-time highs. **Now inside the 30-day window.** Only worth it with manufactured spend (PaySimply/Plastiq for tier 1). Amex Platinum nets $742 / Reserve nets $782 over 17mo if tier 1 completed. |

---

## Notes on How This File Works

This file is `CLAUDE.md` stored at `credit card bonus monitor/CLAUDE.md` in the `neilfanxu/claude-routines` GitHub repository. Claude Code auto-reads `CLAUDE.md` files from the **current working directory** and parent directories upward.

- **If the routine runs from `credit card bonus monitor/`:** this file is auto-read with no extra steps.
- **If the routine runs from the repo root:** add the following line to the routine's task description:

  > "Read `credit card bonus monitor/CLAUDE.md` for full instructions before beginning."

Update the **Last Run Results** section at the end of each run so the next run has a baseline for comparison.
