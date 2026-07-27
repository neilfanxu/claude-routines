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

## Reference: Last Run Results (July 27, 2026)

> Valuations applied: **MR = Aeroplan = 1.8¢, Avion = 1.5¢, Scene+ = 1.0¢, BMO Rewards = 0.67¢, VIPorter = 1.22¢.** No change to valuations this run.
> ⚠️ This table ranks by **headline** net value (all tiers completed). See the **Offer Tier Breakdown** below for what's *realistically* achievable at ~$1,000/month — it reorders the list significantly.
>
> **Changes since June 29:** (1) **All three Amex offers (Platinum, Aeroplan Reserve, Gold) now expire tomorrow — July 28, 2026, 1 day left.** Gold's shared deadline is new information this run; it wasn't previously flagged as time-limited. (2) **CIBC Aeroplan refresh CONFIRMED**: now 50,000 pts (up from 45,000), all tiers achievable organically, AF waived yr1 — net rises $810 → $900, making it the new #1 realistic pick, overtaking Amex Gold. (3) RBC Avion's 70k/24-month record offer expired July 15 and was replaced by a simpler 55,000-pt, single-year offer (35k on approval + 20k/$5k-6mo, no anniversary tier) valid to Aug 12, 2026 — no longer a "record high" label, but now fully achievable organically end-to-end. (4) BMO Ascend increased from 100,000 to up to 115,000 pts, and the total spend bar dropped from $50k/yr to (per most sources) ~$20k/yr — still needs light manufactured spend to fully clear, but goes from "not worth attempting" to "worth considering." Exact tier split is inconsistent across sources this run — verify at bmo.com before applying. (5) Scotiabank Passport, which expired July 1, has returned with the same 60,000-pt structure, valid through **August 3, 2026 (7 days left)**. (6) **Correction:** Amex Platinum's label is downgraded from "🏆 All-time high" to "📈 Near historical high" — a source this run states 170k sits ~6% below the card's actual 180k peak from June 2025; Aeroplan Reserve's 150k does match its true all-time high (June 2021) and keeps the 🏆 label.

| Rank | Card | Welcome Bonus | Bonus Value | Annual Fee | Net Value | Spend Requirement | Timeline | Feasibility | Historical? |
|------|------|--------------|------------|-----------|-----------|------------------|----------|-------------|-------------|
| 1 | Amex Aeroplan® Reserve | 150,000 Aeroplan pts | $2,700 | $599 × 2 yrs | $1,502¹ | $7.5k/3mo + $45k/12mo + purchase mo 15–17 | 17 months | ⚠️ HIGH | 🏆 All-time high (ends Jul 28, **1 day**) |
| 2 | Amex Platinum Card | 170,000 MR pts | $3,060 | $799 × 2 yrs | $1,462¹ | $10k/3mo + $45k/12mo + purchase mo 15–17 | 17 months | ⚠️ HIGH | 📈 Near historical high — ~6% below Jun 2025's 180k peak (ends Jul 28, **1 day**) |
| 3 | CIBC Aeroplan Visa Infinite | 50,000 Aeroplan pts² | $900 | $139 (waived yr 1) | $900 | First purchase + $6k/6mo + $12k/12mo | 12 months | ✅ ACHIEVABLE | 📈 Near historical high (refreshed from 45k — confirmed this run) |
| 4 | BMO VIPorter World Elite MC | 70,000 VIPorter pts | $854 | $0 (waived yr 1) | $854³ | $5k/110d + $9k/180d + $18k/12mo | 12 months | ⚠️ HIGH (all tiers need manufactured spend) | ➖ Standard offer |
| 5 | Amex Gold Rewards Card | 60,000 MR pts | $1,080 | $250 | $830 | $1k/billing period × 12 months | 12 months | ✅ ACHIEVABLE (tight — must use as primary card) | ➖ Standard offer (**NEW: also ends Jul 28, 1 day**) |
| 6 | BMO Ascend World Elite MC | 115,000 BMO Rewards pts⁴ | $771 | $150 (waived yr 1) | $771 | ~$5k/110d + ~$10k/180d + ~$20k/12mo total | 12 months | ⚠️ MODERATE (light MS needed for full bonus) | 📈 Near historical high (100k → 115k; verify tier split) |
| 7 | TD Aeroplan Visa Infinite | 40,000 Aeroplan pts | $720 | $139 (waived yr 1) | $720 | First purchase + $3k/90 days + $12k/12mo | 12 months | ✅ ACHIEVABLE | ➖ Standard offer |
| 8 | RBC Avion Visa Infinite | 55,000 Avion pts⁵ | $825 | $120 | $705 | 35k auto on approval + $5k/6mo | 12 months | ✅ ACHIEVABLE (now fully organic) | ➖ Standard offer (structure simplified; ends Aug 12, **16 days**) |
| 9 | Scotiabank Passport VI+ | 60,000 Scene+ pts | $600 | $150 | $450 | $2k/3mo + $10k/6mo + $40k/12mo | 12 months | ⚠️ PARTIAL | ➖ Standard offer (returned after brief lapse; **ends Aug 3, 7 days**) |

¹ Net value over 17 months, deducting two annual fees. Year-1-only net: Amex Aeroplan Reserve = $661 (70k pts × 1.8¢ − $599); Amex Platinum = $821 (90k pts × 1.8¢ − $799). Unchanged this run.
² CIBC Aeroplan refresh CONFIRMED this run (was a rumor on June 29): 10,000 pts (first purchase) + 15,000 pts ($6,000/6mo) + 25,000 pts ($12,000/12mo anniversary) = 50,000 total, up from 45,000. Net = 50,000 × 1.8¢ − $0 (AF waived yr1) = **$900**.
³ BMO VIPorter unchanged from June 29 — structure and figures carried forward. Organic achievable at $1k/mo = $0; with moderate manufactured spend (PaySimply ~$1.3k for tier 1 + $3k for tier 2): 40k pts × 1.22¢ = $488 net (yr1 AF waived).
⁴ BMO Ascend: sources disagree on exact tier point-splits this run (60k vs 45k reported for tier 1). Reconciled estimate: 60,000 pts/$5,000/110 days + 20,000 pts/$10,000/180 days (cumulative) + 35,000 pts/$20,000/365 days (cumulative) = 115,000 total. Total spend requirement of ~$20,000/yr is confirmed across multiple sources (down from $50,000/yr previously). **Verify exact tier amounts at bmo.com before applying.** Valid until October 31, 2026.
⁵ RBC Avion offer STRUCTURE CHANGED: the prior 70k/24-month offer (35k approval + 20k/$5k-6mo + 15k anniversary) expired July 15 and was replaced by a simpler 55,000-pt, single-year offer (35k on approval + 20k/$5,000-6mo, no anniversary tier), valid through August 12, 2026. Net = 55,000 × 1.5¢ − $120 AF = $705. Both components are fully achievable organically — no manufactured spend or 2nd-year hold needed to hit the full headline this cycle.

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
| **CIBC Aeroplan** | 10,000 Aero | first purchase | — | ✅ |
| | 15,000 Aero | $6,000 | 6 mo | ✅ |
| | 25,000 Aero | $12,000 | 12 mo | ✅ |
| **BMO VIPorter** | 20,000 VIPorter | $5,000 | 110 days | ❌ organic (~$3,667 organic; ~$1,333 MS gap — manageable via PaySimply) |
| | 20,000 VIPorter | $9,000 | 180 days | ❌ organic (~$6,000 organic; ~$3,000 MS gap) |
| | 30,000 VIPorter | $18,000 | 12 mo | ❌ (~$6k MS gap on top of organic $12k) |
| **Amex Gold Rewards** | 5,000 MR × 12 | $1,000/billing period | each of 12 months | ✅ (must route ALL spending to this card; user holds Cobalt — can't split spend or you lose any month under $1k) |
| **BMO Ascend** (verify split) | 60,000 BMO | $5,000 | 110 days | ⚠️ (~$1,364/mo needed; ~$1,333 MS gap) |
| | 20,000 BMO | $10,000 cumulative | 180 days | ⚠️ (~$1,667/mo needed; ~$3,000 MS gap) |
| | 35,000 BMO | $20,000 cumulative | 365 days | ⚠️ (~$8,000/yr MS gap on top of $12k organic — much smaller gap than the old $50k/yr bar) |
| **TD Aeroplan** | 10,000 Aero | first purchase | — | ✅ |
| | 15,000 Aero | $3,000 | 90 days | ✅ |
| | 15,000 Aero | $12,000 (anniversary) | 12 mo | ✅ (exactly $1k/mo) |
| **RBC Avion** | 35,000 Avion | none (on approval) | — | ✅ |
| | 20,000 Avion | $5,000 | 6 mo | ✅ ($833/mo) |
| **Scotiabank Passport VI+** | 40,000 Scene+ | $2,000 | 3 mo | ✅ ($667/mo) |
| | 10,000 Scene+ | $10,000 | 6 mo | ⚠️ ($1.67k/mo) |
| | 10,000 Scene+ | $40,000/yr (annual) | 12 mo | ❌ |

> **Anniversary-tier note (TD, CIBC):** The final anniversary tier (TD 15k / CIBC 25k) requires $12,000 spend within 12 months and posts around the account anniversary — the same time the **second-year annual fee (~$139) posts**. Keep the card open through month 12 to earn it (cancelling early forfeits it), then cancel or downgrade and request a **pro-rated fee refund**. The points (~$270–450) far exceed the fee, so it's worth it either way — but don't cancel at month 11.
>
> **RBC Avion note:** the anniversary tier is gone from the current offer cycle, so this caveat no longer applies to Avion — the full 55k now posts within the first 6 months, no 2nd-year hold required.

### Realistic Achievable Ranking (organic spend only — the ranking that matters)

**Top spot changes hands this run.** CIBC Aeroplan's confirmed refresh to 50k pushes it past Amex Gold into #1. RBC Avion moves up to #4 and is now fully achievable end-to-end (previously needed a 2nd-year hold for its top tier). BMO Ascend's organic figure improves conceptually (lower total spend bar) even though it stays at $0 fully-organic.

| Rank | Card | Achievable pts | Realistic net | vs headline net |
|------|------|---------------|--------------|-----------------|
| 1 | **CIBC Aeroplan** | 50,000 (FULL — confirmed refresh) | **$900** | $810 → $900 (was #2) |
| 2 | **Amex Gold Rewards** | 60,000 MR (FULL — must consolidate all spend; can't split with Cobalt) | **$830** | unchanged (was #1; **now also expires in 1 day**) |
| 3 | **TD Aeroplan** | 40,000 (FULL) | **$720** | unchanged |
| 4 | **RBC Avion** | 55,000 (FULL — no longer needs a 2nd-year hold) | **$705** | unchanged net, but now the full headline, not a partial subset |
| 5 | **BMO Ascend** | 0 organic / 115,000 with ~$8k/yr light MS | **$0 organic / $771 with MS** | $402 → $0/$771 (total spend bar dropped from $50k to ~$20k/yr — MS now much more worthwhile) |
| 6 | **BMO VIPorter** | 0 organic / 40,000 with MS tiers 1+2 | **$0 organic / $488 with MS** | unchanged |
| 7 | Scotiabank Passport | 40,000 | $250 (below $300) | unchanged (**expires Aug 3 — 7 days**) |
| 8 | Amex Aeroplan Reserve | 40k organic only | **$121 organic** / **$782 with MS (tier 1 + tier 3)** | unchanged (**expires Jul 28 — 1 day**) |
| 9 | Amex Platinum | 40k organic only | **−$79 organic** / **$742 with MS (tier 1 + tier 3)** | unchanged (**expires Jul 28 — 1 day**) |

**Takeaway:** CIBC Aeroplan is now the single best organic pick at $900 net, no expiry pressure, no manufactured spend — apply any time. Pairing it with TD Aeroplan (different issuer, $720, also organic) still gives the strongest no-effort combo at $1,620 combined. RBC Avion's new 55k offer is fully achievable in 6 months flat with no long hold required, though it's no longer positioned as a record high. BMO Ascend is worth a second look for the first time if light manufactured spend (~$667/mo via PaySimply) is on the table — the total bar dropped from $50k to ~$20k/yr. But the headline event this run is timing: **Amex Platinum, Aeroplan Reserve, and Amex Gold all close tomorrow, July 28** — decide on any Amex application today.

### Top 3 Notes (July 27, 2026)
1. **CIBC Aeroplan** (#1 realistic, $900) — Refresh to 50,000 points CONFIRMED this run (10k first purchase + 15k/$6k-6mo + 25k anniversary/$12k-12mo), all tiers achievable at $1k/month, AF waived year 1. No expiry pressure — this is now the best single-card organic pick, overtaking Amex Gold.
2. **Amex Gold Rewards** (#2 realistic, $830) — Unchanged structure (5,000 MR/billing period on $1,000 spend, fully achievable), but **newly confirmed to expire July 28, 2026 — 1 day left**, same deadline as Platinum and Reserve. If applying to any Amex card this cycle, today is the day.
3. **Amex Platinum + Amex Aeroplan Reserve** (#1–2 headline, $1,502/$1,462) — Both close **tomorrow, July 28**. Only worth it with manufactured spend to clear tier 1 (Platinum → $742 net over 17mo; Reserve → $782 net over 17mo, via PaySimply/Plastiq). Aeroplan Reserve's 150k still matches its true all-time high; Platinum's 170k is strong but ~6% below its actual 180k peak.

### Urgent Deadlines (as of July 27, 2026)
| Deadline | Days Left | Card | Notes |
|----------|-----------|------|-------|
| July 28, 2026 | **1 day** | Amex Platinum + Amex Aeroplan Reserve + Amex Gold | **Last day to apply for any of the three.** Gold ($830, fully achievable organically, no MS needed) is the easy one to grab. Platinum/Reserve are only worthwhile with manufactured spend to clear tier 1. |
| August 3, 2026 | **7 days** | Scotiabank Passport Visa Infinite+ | Achievable net = $250 (below $300 threshold) but side perks (6 lounge passes, no-FX fee) add standalone value. Returned after a brief lapse (previously expired July 1). |
| August 12, 2026 | **16 days** | RBC Avion Visa Infinite | New simplified 55k offer, $705 net, fully achievable in 6 months with no long hold required. |

---

## Notes on How This File Works

This file is `CLAUDE.md` stored at `credit card bonus monitor/CLAUDE.md` in the `neilfanxu/claude-routines` GitHub repository. Claude Code auto-reads `CLAUDE.md` files from the **current working directory** and parent directories upward.

- **If the routine runs from `credit card bonus monitor/`:** this file is auto-read with no extra steps.
- **If the routine runs from the repo root:** add the following line to the routine's task description:

  > "Read `credit card bonus monitor/CLAUDE.md` for full instructions before beginning."

Update the **Last Run Results** section at the end of each run so the next run has a baseline for comparison.
