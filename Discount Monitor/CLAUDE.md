# Discount Monitor

## Purpose
Scheduled routine that tracks the current price of a set of desired items and alerts the user when an item is **at or below its grab-it threshold**, or when a notable drop / historical-low occurs. Each desired item is described in its own file under `items/`.

The user is in **Canada** — price everything in **CAD** and search **Canadian** retailers. Ignore US-only deals unless they ship to Canada with duties/exchange still making them cheaper than the Canadian price (rare; flag if so).

---

## How This Routine Works

1. **Read every file in `items/`.** Each file describes one desired item: the target model(s), hard requirements, acceptable alternatives, a reject list, and two price numbers — a **target price** (a normal good price) and a **grab-it threshold** (buy-now price).
2. For each item, **search current prices** across the Canadian retailers below. Use the current month and year in queries.
3. **Check price history** where possible (is this a real low, or a fake "sale" off an inflated MSRP?). For Amazon.ca use a price-history source (camelcamelcamel / Keepa). For others, compare against the item file's recorded last-run price.
4. **Compare** each item's best current price to its target / grab-it threshold.
5. **Output** the results table (below).
6. **Notify** (push notification) only when something is actionable — see Notify.
7. **Update** the "Last Run Results" section of each item file so the next run has a baseline.

### Canadian retailers to check
- Amazon.ca
- Best Buy Canada (bestbuy.ca)
- Canada Computers (canadacomputers.com)
- Newegg Canada (newegg.ca)
- Visions Electronics (visions.ca)
- Memory Express (memoryexpress.com)
- The manufacturer's own Canada store (e.g. dell.com/en-ca, lg.com/ca, asus.com/ca-en)
- Costco.ca (for TVs especially — often the lowest with extended warranty)

> Always verify the **exact model suffix** before reporting a price — within a product line, suffixes change panel type, ports, and PD wattage (see each item file).

---

## Step-by-Step Instructions

### 1 — Per item, find the best legitimate current price
For each item file, search the retailers above for the **primary target model(s)** first, then the **acceptable alternatives**. Record, for each model found: retailer, price (CAD), in-stock status, and any bundled extras.

### 2 — Validate the deal against history
A price only counts as a "deal" if it's genuinely low, not a markdown off a padded MSRP.
- Amazon.ca: check camelcamelcamel / Keepa for the 3-/12-month low.
- Others: compare against this item's **Last Run Results** and any sale-history the search surfaces.
- Label each price: 🟢 at/below grab-it threshold · 🟡 below target but above grab-it · ⚪ above target · 🔵 all-time / multi-month low.

### 3 — Respect each item's reject list and hard requirements
Do **not** surface a cheaper model that violates the item's hard requirements (e.g. wrong panel type, insufficient USB-C PD), even if it's a great price. The item files explain *why* each requirement exists — honor the reasoning, don't second-guess a settled decision.

### 4 — Output Table
One row per model worth reporting (primary targets always; alternatives only if at/below target):

| Item | Model | Retailer | Price (CAD) | vs Target | vs Grab-it | History | In stock |
|------|-------|----------|------------|-----------|-----------|---------|----------|

### 5 — Seasonal / timing awareness
Flag if a major sale window is near (Boxing Day, Black Friday, Prime Day, back-to-school) since electronics — TVs especially — drop hardest then. If an item is close to threshold and a sale window is <2 weeks away, say "consider waiting."

### 6 — Notify
Send a push notification **only when actionable**:
- Any item hits its **grab-it threshold** (🟢), OR
- Any item posts a **multi-month / all-time low** (🔵), even if above grab-it.
Summarize: item, price, retailer, and how far below target it is. If nothing is actionable, do **not** send a notification (just update the files).

---

## Notes on How This File Works

This file is `Discount Monitor/CLAUDE.md` in the `neilfanxu/claude-routines` repo. Claude Code auto-reads `CLAUDE.md` from the current working directory and parents.
- If the routine runs from `Discount Monitor/`: this file is auto-read.
- If it runs from the repo root: add to the task description — *"Read `Discount Monitor/CLAUDE.md` and every file in `Discount Monitor/items/` before beginning."*

Add new desired items by dropping a new file in `items/` (copy the structure of an existing one). Update each item's **Last Run Results** every run.

---

## Last Run Results
_(none yet — first run pending)_
