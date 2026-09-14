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

## Reference: Last Run Results (September 14, 2026)

> Valuations applied: **MR = Aeroplan = 1.8¢, Avion = 1.5¢, Scene+ = 1.0¢, BMO Rewards = 0.67¢, VIPorter = 1.22¢, WestJet = 1.0¢.** No change to valuations this run.
> ⚠️ This table ranks by **headline** net value (all tiers completed). See the **Offer Tier Breakdown** below for what's *realistically* achievable at ~$1,000/month — it reorders the list significantly.
> ⚠️ **Research note:** WebFetch direct page access was not attempted this run; findings come from ~16 targeted WebSearch passes (the five source sites, a general all-time-high sweep, plus per-card follow-up searches to pin down tier structures, annual-fee waivers, and expiry dates that the first sweep left ambiguous). This is the deepest single-card follow-up pass this monitor has run, driven by a genuinely busy three-week gap since the last run (Aug 24 → Sep 14).
>
> **Headline change this run: TD and RBC both launched (or elevated) premium "Privilege"-tier Aeroplan/Avion cards effective around Sep 1, 2026, and the standard TD Aeroplan card's anniversary tier was restored.** Specifically:
> 1. 🆕🏆 **RBC Avion Visa Infinite Privilege** — a new-to-this-monitor premium card now offering **100,000 Avion points**, explicitly reported by Rewards Canada and Flytrippers as **"the highest ever welcome bonus to ever be offered on any RBC Avion Visa card"**, eclipsing the prior 70,000-pt record. Unusually for a Privilege-tier card, **all three tiers are realistically achievable at this user's ~$1,000/month spend** (see below) — this is the standout finding of the run. **Eligibility caveat: requires $200,000+ personal/household income or $400,000+ investable assets — not confirmed against this user's actual income, which isn't tracked in the User Profile. Flag for the user to self-verify before applying.**
> 2. 🆕 **TD Aeroplan Visa Infinite Privilege** — also new to this monitor, up to **100,000 Aeroplan points**, part of TD's Sep 1 refresh of its whole Aeroplan card suite. Reported as within the card's typical historical range (75k–115k), up from 85,000 earlier in the year — a real increase but not a record. Needs ~$36,000/yr in spend to complete, far above budget without heavy manufactured spend.
> 3. 🆙 **TD Aeroplan Visa Infinite (standard)** — anniversary tier restored from 15,000 → 25,000 points effective Sep 1, 2026, bringing the total back to **50,000 points** (up from 40,000 last run, and back to the level seen before the mid-2026 cut). This makes it fully organically achievable and ties CIBC Aeroplan (standard) at $900 net.
>
> All other previously-tracked cards were independently re-confirmed **unchanged**: CIBC Aeroplan (standard, 50,000 pts), CIBC Aeroplan Privilege (100,000 pts, no yr-1 fee waiver), Amex Aeroplan Reserve (85,000 pts), RBC Avion standard (70,000 pts, still a record for that specific card), BMO VIPorter World Elite (70,000 pts), BMO Ascend (100,000 pts), Amex Gold Rewards (60,000 MR), Scotiabank Platinum Amex (100,000 Scene+, still all-time high), and Scotiabank Passport VI+ / Amex Platinum (both still excluded, below the $300 threshold).
>
> **New candidate added, below the net-value bar of the top finds:** WestJet RBC World Elite Mastercard — up to 70,000 WestJet points (30k on first purchase + 30k/$5,000 in 3mo + 10k at anniversary), $139 AF, net **$561**. Crosses the $300 threshold so it's added to the ranked table, but it doesn't come close to displacing the top picks.
>
> **Single-source conflict logged, not applied:** one Rewards Canada snippet described the RBC Avion Visa Infinite Privilege offer as only 70,000 points ending July 15, 2026 — almost certainly a stale/cached page conflating it with the standard card's figure, since four independently-dated sources (two Milesopedia offer pages, Prince of Travel, and a separate, more recent Rewards Canada page) all confirm 100,000 points on a live Aug 13 – Nov 25, 2026 window. Treating 100,000 as correct.
>
> **Unresolved from prior runs:** Amex Gold Rewards Card's window (last known Jul 29–Sep 22) still could not be reconfirmed this run, for a third run running — if accurate, this window would have already closed or be about to; treat the card as ongoing/evergreen until proven otherwise, but verify at amex.ca if applying. RBC Avion Visa Infinite Privilege's anniversary tier (45,000 pts) shows **no spend requirement in any source found** — only "account open and in good standing" — which if accurate makes it trivially achievable, but this is unusual enough for a premium tier that it's worth a direct check at rbc.com rather than fully trusting a gap in search coverage.
>
> **No offer is within 30 days of expiry among eligible cards this run** — the third consecutive quiet run on that front (Marriott Bonvoy Amex's offer ends Sep 22, 8 days out, but the user already holds this card).

| Rank | Card | Welcome Bonus | Bonus Value | Annual Fee | Net Value | Spend Requirement | Timeline | Feasibility | Historical? |
|------|------|--------------|------------|-----------|-----------|------------------|----------|-------------|-------------|
| 1 | TD Aeroplan Visa Infinite **Privilege** 🆕 | 100,000 Aeroplan pts¹ | $1,800 | $599 (confirmed no yr-1 waiver) | $1,201 | First purchase + $12k/180d + $24k/12mo (anniversary) | 12 months | ⚠️ HIGH (top two tiers need ~$3k/mo — far above budget) | ➖ Within typical range (75k–115k); up from 85k, not a record |
| 1 | CIBC Aeroplan Visa Infinite **Privilege** | 100,000 Aeroplan pts² | $1,800 | $599 (no yr-1 waiver) | $1,201 | $1k/2mo + $5k/4mo + $25k/12mo (anniversary) | 12 months | ⚠️ HIGH (top tier needs $25k/yr — far above budget) | ❔ Unconfirmed vs. ATH — verify at cibc.com |
| 3 | RBC Avion Visa Infinite **Privilege** 🆕🏆 | 100,000 Avion pts³ | $1,500 | $399 (no confirmed yr-1 waiver) | $1,101 | 35k on approval + $5k/6mo + anniversary (no spend found) | 12 months | ✅ ACHIEVABLE — unusually, ALL tiers achievable at $1k/mo (see caveat below) | 🏆 **All-time high (new record)** — "highest ever" per Rewards Canada/Flytrippers; ⚠️ requires $200k+ income/household or $400k+ assets — unconfirmed for this user |
| 4 | RBC Avion Visa Infinite | 70,000 Avion pts⁴ | $1,050 | $120 | $930 | 35k on approval + $5k/6mo | 12 months | ✅ ACHIEVABLE | 🏆 All-time high (record) for this specific card — unchanged, ends Nov 25, 72 days |
| 5 | TD Aeroplan Visa Infinite 🆙 | 50,000 Aeroplan pts⁵ | $900 | $0 (waived yr 1) | $900 | First purchase + $3k/90 days + $12k/12mo (anniversary) | 12 months | ✅ ACHIEVABLE | ➖ Restored to standard level (anniversary tier back up 15k → 25k) |
| 5 | CIBC Aeroplan Visa Infinite | 50,000 Aeroplan pts⁶ | $900 | $0 (waived yr 1) | $900 | First purchase + $6k/6mo + $12k/12mo | 12 months | ✅ ACHIEVABLE | 📈 Near historical high (unchanged) |
| 7 | BMO VIPorter World Elite MC | 70,000 VIPorter pts | $854 | $0 (waived yr 1) | $854⁷ | $5k/110d + $9k/180d + $18k/12mo | 12 months | ⚠️ HIGH (all tiers need manufactured spend) | ➖ Standard offer (unchanged) |
| 8 | Amex Gold Rewards Card | 60,000 MR pts | $1,080 | $250 | $830 | $1k/billing period × 12 months | 12 months | ✅ ACHIEVABLE (tight — must use as primary card) | ➖ Standard offer (window still not reconfirmed — 3rd run running) |
| 9 | BMO Ascend World Elite MC | 100,000 BMO Rewards pts | $670 | $0 (waived yr 1) | $670 | $5k/110d + $10k cum./180d + $20k cum./12mo | 12 months | ⚠️ MODERATE (light MS needed for full bonus) | ➖ Standard offer (unchanged) |
| 10 | Scotiabank Platinum American Express | 100,000 Scene+ pts | $1,000 | $399 | $601 | $5k/3mo + $10k/6mo (cumulative) + purchase in mo 14 | 14 months | ⚠️ HIGH (tiers 1–2 need manufactured spend) | 🏆 **All-time high** — unchanged, ends Nov 1, 48 days |
| 11 | WestJet RBC World Elite Mastercard 🆕 | 70,000 WestJet pts⁸ | $700 | $139 | $561 | First purchase + $5k/3mo + anniversary | 12 months | ⚠️ MODERATE (2nd tier needs ~$1,667/mo — a stretch above budget) | ➖ Standard offer, newly added to monitor |
| 12 | Amex Aeroplan Reserve | 85,000 Aeroplan pts | $1,530 | $599 × 2 yrs | $332 | $7.5k/3mo + purchase in mo 13 | 13 months | ❌ NOT ACHIEVABLE (tier 1 needs $2.5k/mo) | ➖ Standard offer (unchanged) |

¹ TD Aeroplan Visa Infinite Privilege (new to monitor): 20,000 pts (first purchase) + 30,000 pts ($12,000/180 days) + 50,000 pts (anniversary, $24,000/12 months) = 100,000 total. $599 AF confirmed with **no** first-year waiver (unlike the standard TD Aeroplan card). Net = 100,000 × 1.8¢ − $599 = **$1,201**. Requires $150k personal / $200k household income.
² CIBC Aeroplan Privilege — unchanged: 10,000 pts ($1,000/2 statement periods) + 40,000 pts ($5,000/4 statement periods) + 50,000 pts (anniversary, $25,000/12 statement periods) = 100,000 total. $599 AF, no yr-1 waiver.
³ RBC Avion Visa Infinite Privilege (new to monitor): 35,000 pts (on approval, no spend) + 20,000 pts ($5,000/6 months) + 45,000 pts (anniversary — sources describe this as conditional only on the account remaining open and in good standing, with **no spend threshold found**; verify at rbc.com since this is unusual for a premium tier) = 100,000 total. AF $399, no confirmed yr-1 waiver. Net = 100,000 × 1.5¢ − $399 = **$1,101**. Described by Rewards Canada and Flytrippers as the highest welcome bonus ever offered on any RBC Avion card, eclipsing the prior 70,000-pt record. **Requires $200,000+ personal/household income or $400,000+ investable assets** — this user's income isn't tracked in the profile, so eligibility is unconfirmed; flag before applying.
⁴ RBC Avion Visa Infinite (standard) — unchanged: 35,000 pts (on approval) + 35,000 pts ($5,000/6mo) = 70,000 total. AF $120. Net = 70,000 × 1.5¢ − $120 = **$930**. Still called a record-high for this specific card, though now overshadowed by its own Privilege sibling's larger, newer record.
⁵ TD Aeroplan Visa Infinite (standard) — **anniversary tier restored** as of Sep 1, 2026: 10,000 pts (first purchase) + 15,000 pts ($3,000/90 days) + 25,000 pts ($12,000/12mo anniversary, up from 15,000 last run) = 50,000 total (up from 40,000). AF $0 (waived yr1). Net = 50,000 × 1.8¢ − $0 = **$900** (up from $720 last run).
⁶ CIBC Aeroplan (standard) — unchanged: 10,000 pts (first purchase) + 15,000 pts ($6,000/6mo) + 25,000 pts ($12,000/12mo anniversary) = 50,000 total. Net = 50,000 × 1.8¢ − $0 (AF waived yr1) = **$900**.
⁷ BMO VIPorter — unchanged, structure and figures reconfirmed. Organic achievable at $1k/mo = $0; with moderate manufactured spend (PaySimply ~$1.3k for tier 1 + $3k for tier 2): 40k pts × 1.22¢ = $488 net (yr1 AF waived).
⁸ WestJet RBC World Elite Mastercard (new to monitor): 30,000 pts (first purchase) + 30,000 pts ($5,000/3 months) + 10,000 pts (first anniversary) = 70,000 total. AF $139. Net = 70,000 × 1.0¢ − $139 = **$561**. Note: starting Nov 5, 2026, WestJet will require $5,000/yr in card spend before issuing the companion voucher — a benefit separate from the welcome bonus but worth knowing before relying on it.

**Excluded from the ranked table (net value below $300):**
- *Scotiabank Passport VI+:* unchanged — 25,000 pts ($2,000/3mo) + 10,000 pts (annual bonus, $40,000/yr) = 35,000 total. Net = 35,000 × 1.0¢ − $150 = **$200** — below threshold. Window: Aug 4 – Nov 1, 2026 (48 days).
- *Amex Platinum Card:* unchanged at 100,000 MR points — 70,000 pts ($10,000/3mo) + 30,000 pts (purchase in months 15–17), $799 AF. Full-term net (both fees apply) = 100,000 × 1.8¢ − ($799 × 2) = **$202** — below threshold. Year-1-only net (tier 1 alone): 70,000 × 1.8¢ − $799 = **$461**.

### Offer Tier Breakdown & Achievability (at ~$1,000/month organic spend)

Achievability key: ✅ achievable · ⚠️ stretch · ❌ out of reach without manufactured spend

| Card | Tier reward | Spend trigger | Window | At $1k/mo |
|------|------------|--------------|--------|-----------|
| **RBC Avion Privilege** 🆕 | 35,000 Avion | none (on approval) | — | ✅ |
| | 20,000 Avion | $5,000 | 6 mo | ✅ ($833/mo) |
| | 45,000 Avion | none found (anniversary) | 12 mo | ✅ (trivial if no spend condition — verify at rbc.com) |
| **TD Aeroplan Privilege** 🆕 | 20,000 Aero | first purchase | — | ✅ |
| | 30,000 Aero | $12,000 | 180 days | ❌ (~$2,000/mo needed; ~$1,000/mo MS gap) |
| | 50,000 Aero | $24,000 | 12 mo | ❌ (~$2,000/mo needed; ~$1,000/mo MS gap) |
| **CIBC Aeroplan Privilege** | 10,000 Aero | $1,000 | 2 statement periods | ✅ |
| | 40,000 Aero | $5,000 | 4 statement periods | ⚠️ (~$1,250/mo needed — a stretch, but plausible) |
| | 50,000 Aero | $25,000 (anniversary) | 12 statement periods | ❌ (~$2,083/mo needed; ~$13,000/yr MS gap — heavy MS required) |
| **TD Aeroplan (standard)** | 10,000 Aero | first purchase | — | ✅ |
| | 15,000 Aero | $3,000 | 90 days | ✅ |
| | 25,000 Aero | $12,000 (anniversary) | 12 mo | ✅ (exactly $1k/mo; restored from 15,000 pts) |
| **CIBC Aeroplan (standard)** | 10,000 Aero | first purchase | — | ✅ |
| | 15,000 Aero | $6,000 | 6 mo | ✅ |
| | 25,000 Aero | $12,000 | 12 mo | ✅ |
| **BMO VIPorter** | 20,000 VIPorter | $5,000 | 110 days | ❌ organic (~$3,667 organic; ~$1,333 MS gap — manageable via PaySimply) |
| | 20,000 VIPorter | $9,000 | 180 days | ❌ organic (~$6,000 organic; ~$3,000 MS gap) |
| | 30,000 VIPorter | $18,000 | 12 mo | ❌ (~$6k MS gap on top of organic $12k) |
| **Amex Gold Rewards** | 5,000 MR × 12 | $1,000/billing period | each of 12 months | ✅ (must route ALL spending to this card; user holds Cobalt — can't split spend) |
| **BMO Ascend** | 45,000 BMO | $5,000 | 110 days | ⚠️ (~$1,364/mo needed; ~$1,333 MS gap) |
| | 20,000 BMO | $10,000 cumulative | 180 days | ⚠️ (~$1,667/mo needed; ~$3,000 MS gap) |
| | 35,000 BMO | $20,000 cumulative | 365 days | ⚠️ (~$8,000/yr MS gap on top of $12k organic) |
| **Scotiabank Platinum Amex** | 60,000 Scene+ | $5,000 | 3 mo | ❌ (~$1,667/mo needed; ~$2,000 MS gap) |
| | 20,000 Scene+ | $10,000 cumulative | 6 mo | ❌ (~$1,667/mo needed; ~$4,000 MS gap) |
| | 20,000 Scene+ | any purchase | month 14 | ✅ (trivial once tiers above are cleared) |
| **WestJet RBC World Elite** 🆕 | 30,000 WestJet | first purchase | — | ✅ |
| | 30,000 WestJet | $5,000 | 3 mo | ⚠️ (~$1,667/mo needed; ~$2,000 MS gap over 3mo) |
| | 10,000 WestJet | none found | anniversary | ✅ (trivial, pending confirmation of no spend condition) |
| **Amex Aeroplan Reserve** | 60,000 Aero | $7,500 | 3 mo | ❌ (needs $2.5k/mo; ~$4.5k MS in 3mo unlocks this tier) |
| | 25,000 Aero | any purchase | month 13 | ✅ (trivial once tier 1 is cleared) |

> **RBC Avion Privilege eligibility note:** unlike every other card in this table, this one gates on income/assets rather than spend — $200,000+ personal or household income, or $400,000+ investable assets. The User Profile above doesn't track the user's income, so this monitor cannot confirm eligibility. Surface this prominently: it's the best *realistic* net value found this run, but only if the user qualifies to apply in the first place.
>
> **Anniversary-tier note (TD standard, CIBC standard):** The final anniversary tier (25k on each) requires $12,000 spend within 12 months and posts around the account anniversary — the same time the **second-year annual fee (~$139) posts**. Keep the card open through month 12 to earn it (cancelling early forfeits it), then cancel or downgrade and request a **pro-rated fee refund**. The points far exceed the fee either way — but don't cancel at month 11.
>
> **CIBC Aeroplan Privilege / TD Aeroplan Privilege note:** both premium Aeroplan cards top out at 100,000 points but need $24,000–25,000 in top-tier annual spend — more than double this user's organic budget. Without manufactured spend, CIBC Privilege nets $301 (tiers 1+2 only) and TD Privilege nets a *negative* $239 (only its trivial first-purchase tier is organically achievable, and that alone doesn't cover the $599 fee). Manufactured spend via PaySimply/Plastiq changes this materially — see Realistic Ranking below.

### Realistic Achievable Ranking (organic spend only — the ranking that matters)

**A genuinely new #1 this run.** RBC Avion Visa Infinite Privilege's 100,000-point bonus is, unusually for a premium/Privilege-tier card, fully achievable at this user's ~$1,000/month organic spend (its priciest tier appears to carry no spend condition at all) — pushing its realistic net to **$1,101**, ahead of every other card including its own standard sibling. The only catch is the $200k+ income/asset eligibility gate, which this monitor cannot confirm for the user. TD Aeroplan (standard) rejoins RBC Avion (standard) and CIBC Aeroplan (standard) at the top of the fully-achievable, no-eligibility-gate tier now that its anniversary bonus is restored.

| Rank | Card | Achievable pts | Realistic net | vs. last run |
|------|------|---------------|--------------|-----------------|
| 1 | **RBC Avion Privilege** 🆕🏆 | 100,000 (FULL — if anniversary tier truly has no spend condition) | **$1,101** | new card this run — eligibility (income/assets) unconfirmed |
| 2 | **RBC Avion (standard)** | 70,000 (FULL) | **$930** | unchanged |
| 3 | **TD Aeroplan (standard)** | 50,000 (FULL — restored) | **$900** | 🆙 up from $720 (anniversary tier 15k→25k) |
| 3 | **CIBC Aeroplan (standard)** | 50,000 (FULL) | **$900** | unchanged |
| 5 | **Amex Gold Rewards** | 60,000 MR (FULL — must consolidate all spend) | **$830** | unchanged |
| 6 | **CIBC Aeroplan Privilege** | 50,000 organic (tiers 1+2) / 100,000 with ~$13k/yr MS | **$301 organic / $1,201 with MS** | unchanged |
| 7 | **BMO Ascend** | 0 organic / 100,000 with ~$8k/yr light MS | **$0 organic / $670 with MS** | unchanged |
| 8 | **BMO VIPorter** | 0 organic / 40,000 with MS tiers 1+2 | **$0 organic / $488 with MS** | unchanged |
| 9 | **WestJet RBC World Elite** 🆕 | 40,000 organic (tiers 1+3) / 70,000 with ~$2k MS | **$261 organic / $561 with MS** | new card this run |
| 10 | **Scotiabank Platinum Amex** | 20,000 organic (trivial tier only) / 100,000 with ~$6k MS | **−$199 organic / $601 with MS** | unchanged |
| 11 | **TD Aeroplan Privilege** 🆕 | 20,000 organic (first-purchase tier only) / 100,000 with ~$24k/yr heavy MS | **−$239 organic / $1,201 with heavy MS** | new card this run |
| 12 | Amex Aeroplan Reserve | 25,000 organic only (tier 2, trivial once tier 1 cleared) | **−$748 organic / $332 with MS on tier 1** | unchanged |

**Takeaway:** The busiest run in this monitor's history for genuine change. RBC's new Avion Privilege offer is the headline: an all-time-high, income-gated card whose top tier is (unusually) fully achievable without manufactured spend, making it the best realistic pick *if* the user qualifies — otherwise, RBC Avion (standard) remains the safest no-caveats #1 at $930, now joined at essentially the same value by a restored TD Aeroplan (standard) and the already-familiar CIBC Aeroplan (standard), both at $900. Two new premium Privilege-tier cards (TD's own, plus the existing CIBC one) remain spend-gated rather than genuinely useful for this profile without manufactured spend. Verify the RBC Avion Privilege's income/asset eligibility and its anniversary tier's lack of a spend condition directly at rbc.com before applying.

### Top 3 Notes (September 14, 2026)
1. **RBC Avion Visa Infinite Privilege** (#1 realistic & new all-time-high, $1,101) — A genuinely new find: 100,000 Avion points, "the highest ever" on any RBC Avion card, and unusually for a premium card, fully achievable at $1,000/month (35k on approval, 20k at $833/mo, 45k anniversary with no spend condition found). The one real caveat is eligibility — it requires $200k+ personal/household income or $400k+ assets, which this monitor can't confirm for the user, so this needs a self-check before applying. Window runs to Nov 25 (72 days), no urgency yet.
2. **RBC Avion Visa Infinite (standard)** (#2 realistic, $930) — Unchanged, no eligibility gate, no income minimums beyond the card's normal approval bar. The safest large-value pick if Avion Privilege's income requirement isn't met. Fixed-chart redemption keeps it the easiest points to actually use.
3. **TD Aeroplan Visa Infinite (standard)** (tied #3 realistic, $900) — Its anniversary tier bounced back up to 25,000 points as of Sep 1, restoring the card to its earlier, better level and putting it in a dead heat with CIBC Aeroplan (standard). AF waived year 1, fully achievable at exactly $1,000/month.

### Urgent Deadlines (as of September 14, 2026)
**None within 30 days among eligible cards this run** — the third consecutive quiet run on this front. (Marriott Bonvoy Amex's offer ends Sep 22, 2026 — 8 days out — but the user already holds this card, so it's not actionable.) Nearest eligible windows: Scotiabank Platinum Amex and Passport VI+ run to Nov 1, 2026 (48 days); BMO VIPorter and BMO Ascend both run to Oct 31, 2026 (47 days); both RBC Avion cards run to Nov 25, 2026 (72 days).

---

## Notes on How This File Works

This file is `CLAUDE.md` stored at `credit card bonus monitor/CLAUDE.md` in the `neilfanxu/claude-routines` GitHub repository. Claude Code auto-reads `CLAUDE.md` files from the **current working directory** and parent directories upward.

- **If the routine runs from `credit card bonus monitor/`:** this file is auto-read with no extra steps.
- **If the routine runs from the repo root:** add the following line to the routine's task description:

  > "Read `credit card bonus monitor/CLAUDE.md` for full instructions before beginning."

Update the **Last Run Results** section at the end of each run so the next run has a baseline for comparison.
