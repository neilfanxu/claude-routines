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
Use these conservative CAD valuations. Update them if you find more current data from the sources above.

| Program | Value per Point |
|---------|----------------|
| Amex Membership Rewards (MR) | 2.0¢ CAD |
| Aeroplan | 1.5¢ CAD |
| RBC Avion | 1.5¢ CAD |
| Scene+ | 1.0¢ CAD (fixed) |
| BMO Rewards | 0.67¢ CAD |
| WestJet Dollars | 1.0¢ CAD |
| TD Rewards | 0.5¢ CAD |
| VIPorter | 1.22¢ CAD |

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

### 8 — Top 3 Notes
For the three highest net-value cards, add a one-sentence note covering:
- Why it suits a ~$1,000/month spender (or a key caveat)
- Any urgency (offer expiry)
- Manufactured-spend options if spending requirement is HIGH

---

### 9 — Urgent Deadlines
Surface any offer expiring within **30 days** prominently at the top of the report with exact days remaining.

---

### 10 — Notify
Send a push notification summarising:
- The top opportunity by net value
- Any urgent deadlines (offers expiring within 30 days)
- Whether any current offer is at an all-time high

---

## Reference: Last Run Results (June 19, 2026)

### Ranked Table

| Rank | Card | Welcome Bonus | Bonus Value | Annual Fee | Net Value | Spend Requirement | Timeline | Feasibility | Historical? |
|------|------|--------------|------------|-----------|-----------|------------------|----------|-------------|-------------|
| 1 | Amex Platinum Card | 170,000 MR pts | $3,400 | $799 × 2 yrs | $1,802¹ | $10k/3mo + $45k/12mo + purchase mo 15–17 | 17 months | ⚠️ HIGH | 🏆 All-time high (tied Jun 2025) |
| 2 | Amex Aeroplan® Reserve | 150,000 Aeroplan pts | $2,250 | $599 × 2 yrs | $1,052¹ | $7.5k/3mo + $45k/12mo + purchase mo 15–17 | 17 months | ⚠️ HIGH | 🏆 All-time high |
| 3 | RBC Avion Visa Infinite | 70,000 Avion pts | $1,050 | $120 × 2 yrs | $810² | 35k auto on approval + $5k/6mo | 24 months | ✅ ACHIEVABLE | 🏆 Record high (ends Jul 15, 2026) |
| 4 | TD Aeroplan Visa Infinite | 45,000 Aeroplan pts | $675 | $139 (waived yr 1) | $675 | $3k/90 days + $12k/12mo | 12 months | ✅ ACHIEVABLE | ➖ Standard offer |
| 5 | CIBC Aeroplan Visa Infinite | 45,000 Aeroplan pts | $675 | $139 (waived yr 1) | $675 | $6k/6mo + $12k/12mo | 12 months | ✅ ACHIEVABLE | ➖ Standard offer |
| 6 | BMO Ascend World Elite MC | 100,000 BMO Rewards pts | $670 | $150 (waived yr 1) | $670 | $5k/110d + $10k/180d + $20k/365d | 12 months | ⚠️ MODERATE | ➖ Standard offer |
| 7 | Scotiabank Passport VI+ | 60,000 Scene+ pts | $600 | $150 | $450 | $2k/3mo + $10k/6mo + $40k/12mo | 12 months | ⚠️ PARTIAL | ➖ Standard offer |

¹ Net value over 17 months, deducting two annual fees. Year-1-only net: Amex Platinum = $1,001 (90k pts − $799); Amex Aeroplan Reserve = $451 (70k pts − $599).
² Net value over 24 months, deducting two annual fees. Year-1-only net = $705 (55k pts − $120 AF).

### Top 3 Notes (June 19, 2026)
1. **Amex Platinum** — Rare all-time-high tied with June 2025; travel credits and lounge access partially offset the $799 AF, but the $10k/3-month hurdle requires manufactured spend (PaySimply, Plastiq) at a $1k/month budget. Offer ends July 28.
2. **Amex Aeroplan Reserve** — All-time-high bonus with elite Air Canada perks (Maple Leaf Lounge, SQMs, 50K fast-track); $7.5k/3-month requirement is 2.5× budget but more reachable than the Platinum's threshold. Offer ends July 28.
3. **RBC Avion Visa Infinite** — Best fully achievable deal: 35,000 points land on approval with zero spend required, remaining 20,000 pts need only $833/month over 6 months; modest $120 AF and multiple transfer partners. Offer ends July 15 — apply within 26 days.

### Urgent Deadlines (as of June 19, 2026)
| Deadline | Days Left | Card | Notes |
|----------|-----------|------|-------|
| July 1, 2026 | 12 days | Scotiabank Passport Visa Infinite+ | Achievable first-tier net = $250 (below $300 threshold); 6 lounge passes + no-FX fee add side value |
| July 15, 2026 | 26 days | RBC Avion Visa Infinite | Top achievable pick — record-high offer |
| July 28, 2026 | 39 days | Amex Platinum + Amex Aeroplan Reserve | Both at all-time highs |

---

## Notes on How This File Works

This file is `CLAUDE.md` stored at `credit card bonus monitor/CLAUDE.md` in the `neilfanxu/claude-routines` GitHub repository. Claude Code auto-reads `CLAUDE.md` files from the **current working directory** and parent directories upward.

- **If the routine runs from `credit card bonus monitor/`:** this file is auto-read with no extra steps.
- **If the routine runs from the repo root:** add the following line to the routine's task description:

  > "Read `credit card bonus monitor/CLAUDE.md` for full instructions before beginning."

Update the **Last Run Results** section at the end of each run so the next run has a baseline for comparison.
