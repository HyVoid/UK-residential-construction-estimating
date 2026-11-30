[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# UK Residential Construction Estimating Excel Template, Builders Costing Spreadsheet & Free House Extension Quote Calculator

<img width="1116" height="790" alt="UK Residential Construction Estimating Excel Template Dashboard" src="https://github.com/user-attachments/assets/ef19083b-5749-48f9-a64e-ce3f13936127" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Platform](https://img.shields.io/badge/Platform-Free%20Web%20Demo%20%7C%20Offline%20Excel-emerald.svg)](#free-web-demo-vs-full-offline-excel-workbook)
[![Model](https://img.shields.io/badge/Model-One--Time%20Purchase%20%C2%B7%20No%20SaaS-2251FF.svg)](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)
[![Actively Maintained](https://img.shields.io/badge/Status-Actively%20Maintained%20for%20UK%20Builders-orange.svg)](#questions-bug-reports--ongoing-updates)

**Most small building firms do not lose money because of poor workmanship—they lose it on Sunday night when pricing the job.**

If you are pricing UK house extensions, loft conversions, or full refurbishments, you usually face two frustrating options: pay £100–£200 every month for bloated estimating software that takes weeks to learn, or wrestle with a fragile DIY spreadsheet where one missed waste percentage or unrecovered skip wipes out your take-home profit.

This **UK residential construction estimating Excel template** and **free online house extension quote calculator** gives small builders, trades moving into main contracting, and first-time estimators a **Quantity Surveyor-grade pricing system** inside standard Microsoft Excel—ready to use out of the box, with zero formula setup and zero monthly subscriptions.

> ### Start Here: Try the Logic Free or Get the Full Local Workbook
>
> - **Want to test the estimating logic in 60 seconds?** [Launch the Free Browser-Based UK Building Quote Calculator](https://hyvoid.github.io/UK-residential-construction-estimating/) (no signup required) or [inspect the layout via Google Sheets Preview](#spreadsheet-preview).
> - **Ready to price live residential jobs offline?** [View Full Walkthrough & Get the Complete 8-Tab Excel Workbook on Theseus Workshop](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README) — one-time purchase, reusable on unlimited tenders, 100% offline for commercial privacy.

---

## Why Most DIY Building Quotes Quietly Lose Money (4 Industry Blind Spots)

Before choosing any estimating spreadsheet, it helps to understand **how commercial building pricing actually works**—and why even skilled tradespeople accidentally underprice fixed-price domestic jobs.

If you have ever finished a 12-week extension feeling busy the whole time, only to look at your bank account and wonder where the profit went, one of these four blind spots is almost always the culprit:

### 1. The "All-In Rate" Trap (Mixing Measurements with Blended Prices)
- **What beginners usually do:** Type a single rough figure—such as £95 per sq m for brickwork or £1,800 per sq m for an extension—directly alongside drawing measurements.
- **The industry reality:** Construction costs move in four independent buckets: **Labour, Materials, Subcontractors, and Plant Hire**. When brick prices jump 12% or a tight driveway forces you to hire a micro-dumper instead of a standard digger, an all-in rate hides the hit until the invoices land.
- **How this workbook fixes it:** Physical measurements stay completely separate from your trade price library (`03_Rate_Library`). Update a material price or switch to a backup subcontractor once, and the entire job re-prices automatically without touching a single measurement row.

### 2. The "Drawing vs. Delivery" Waste Blind Spot
- **What beginners usually do:** Measure 100 sq m of facing brickwork or roof tiling from the architect's drawings, multiply by the supplier rate, and hope a flat 5% contingency at the bottom covers offcuts.
- **The industry reality:** **Material waste is physical geometry, not financial contingency.** Diagonal porcelain tiles, staggered brick openings, and C24 timber joists routinely require 7% to 12% more material ordered than the net drawing area. On a £200,000 residential job, forgetting item-level waste silently drains £3,000 to £6,000 straight out of your net profit.
- **How this workbook fixes it:** Every work item carries its own waste allowance (using a 3-tier rule: *Manual Job Override > Master Item Default > Global Default*). You paste the clean drawing measurement; the workbook calculates the true purchase quantity automatically.

### 3. The Markup vs. Margin Illusion
- **What beginners usually do:** Add 15% or 20% to their direct trade costs and assume they are making a 20% net profit margin.
- **The industry reality:** Adding a 20% markup to £100,000 of costs produces £120,000 in revenue—which is only a **16.67% gross margin** ($\frac{£20,000}{£120,000}$), *before* accounting for site setup costs, business overheads, and risk contingency. Without seeing your exact **breakeven floor** in pounds (£), a small discount during negotiation can push a job into a cash loss before day one.
- **How this workbook fixes it:** `06_Internal_Estimate` builds a clean commercial waterfall (**Direct Costs + Site Preliminaries = Prime Cost / Breakeven Floor**, followed by Overhead & Profit, Contingency, Provisional Sums, and VAT) so you always know the exact pound figure you cannot drop below.

### 4. The "Exposed Preliminaries" Negotiation Trap
- **What beginners usually do:** List scaffolding (£4,800), muck-away skips (£1,440), portable toilets (£1,250), and builder's profit as separate visible lines at the bottom of the client quote.
- **The industry reality:** Homeowners gladly pay for walls, roofs, steel beams, and plastering—they hate paying for skips, portaloos, and "builder's margin." Exposing preliminaries invites clients to cross lines off your quote or insist on "ordering their own skips," stripping away your hard operating costs.
- **How this workbook fixes it:** Established contractors track preliminaries strictly inside their internal cost sheet (`05_Adjustments` and `06_Internal_Estimate`), then **proportionally absorb** those site running costs and target profit into the client's billable work sections (`07_Customer_Estimate`). Your homeowner gets a clean, itemized, professional schedule that reconciles to £0.01—while your trade rates and profit stay completely private.

> **Why this matters for you:** You do not need to memorize Quantity Surveying textbooks or build complex formulas from scratch. All four commercial guardrails are already wired into this workbook so you can walk into every client meeting confident in your numbers.

---

## How It Works: From Architect Drawings to a Client-Ready Quote in 4 Steps

Built specifically for busy builders and first-time estimators—not Excel power users. You only enter data in clean input cells; every lookup, waste multiplier, and summary updates automatically:

1. **Set Your Job Rules & Active Subcontractor (`01_Setup`)**
   Choose your active trade/subcontractor pricing profile from a dropdown menu. Set your target **Overhead & Profit (OHP %)**, **Contingency %**, **Preliminaries mode**, and **UK VAT rate**.
2. **Paste Your Drawing Measurements (`04_Project_Estimate`)**
   Paste your `Takeoff_Item_Code` and `Measured_Quantity` straight from your takeoff notes. The engine immediately matches each item to its Labour, Material, Subcontractor, Plant, and item-specific waste rates.
3. **Add Site Preliminaries & Client Provisional Sums (`05_Adjustments`)**
   Enter job-specific running costs (scaffolding hire weeks, skips, temporary welfare, site supervision) alongside homeowner allowances (kitchen units, sanitaryware, bifold doors).
4. **Verify Your Profit Floor & Export the Client PDF (`06` to `08`)**
   Review your exact breakeven floor and cash profit in `06_Internal_Estimate`, confirm all 6 automated audit lights are green in `08_Checks`, and print `07_Customer_Estimate` straight to a sharp, client-safe PDF quote.

---

## Spreadsheet Preview

Want to inspect the 8-tab structure, rate library, internal profit waterfall, and client-safe quote schedule before deciding? Browse a read-only preview in Google Sheets:

**[View Live Spreadsheet Preview on Google Sheets](https://docs.google.com/spreadsheets/d/1ZHLhSVekkB-s3p9X6T03heVHA71k5-Sp/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)**

> **Preview Compatibility Note:** Google Sheets may display occasional `#NAME?` warnings because of dynamic-array syntax differences between Google Sheets and Microsoft Excel. These are preview-only artifacts and do not occur in the downloaded `.xlsx` file. Open the local workbook in **Microsoft 365, Excel 2021/2024, or modern WPS** for full automated performance.

---

## Pain-Point Breakdown: Manual Spreadsheets vs. This Automated Estimating Engine

Every feature in this **Bill of Quantities (BOQ) and Schedule of Works Excel template** solves a specific quoting bottleneck that costs small contractors time and margin:

| Estimating Challenge (What You Are Trying to Do) | Standard Blank Spreadsheet (The Risk) | Automated UK Builders Costing Workbook (The Solution) |
| :--- | :--- | :--- |
| **Comparing Subcontractor Quotes** | Retyping dozens of labour and material rows by hand and hoping no `SUM` range breaks | Switch the active contractor dropdown in `01_Setup` to re-price the entire tender across Labour, Materials, Subcontract, and Plant in 1 second |
| **Calculating Brick, Tile & Timber Waste** | Guessing a flat percentage at the bottom, underfunding high-waste materials | Applies item-level waste multipliers to drawing quantities before calculating material spend (with per-line manual override) |
| **Recovering Skips, Scaffolding & Welfare** | Listing prelims at the bottom where homeowners haggle them off | Tracks prelims transparently internally while mathematically absorbing them across client-facing work rates |
| **Knowing Your True Profit vs. Breakeven** | Confusing markup with margin and losing sight of net cash profit | Auto-builds a full commercial waterfall separating Prime Cost (breakeven), OHP, Contingency, and Provisional Sums |
| **Sending a Professional Homeowner Quote** | Manually deleting secret margin columns via "Save As" and risking accidental cost leaks | Auto-generates a separate, desensitized `07_Customer_Estimate` tab that hides your day rates and profit % while matching internal totals to £0.01 |
| **Catching Broken Formulas & Missing Prices** | Sending a fixed-price quote and praying you didn't miss a row or leave a rate blank | Runs a continuous **6-Point Anti-Error Audit (`08_Checks`)** flagging unpriced codes, zero-value rates, and any balance gap before you send |
| **Adding New Schedule of Works Lines** | Inserting rows mid-sheet breaks cell references or drops lines outside the total | Uses modern Excel dynamic spill arrays (`LET`, `XLOOKUP`, `FILTER`) that expand automatically the moment you paste new items |

---

## Who This Is Built For & Real-World Scenarios

This toolkit is designed for hands-on people in construction who want **clear commercial numbers and a professional quote without enterprise software bloat**:

- **Small & Domestic UK Builders (`Builders Quote Template UK` / `Job Costing Spreadsheet`):** Hands-on builders pricing £50k–£500k extensions, conversions, and renovations who want to lock in net profit before signing JCT homeowner contracts.
- **Tradespeople Stepping Into Main Contracting (`Beginner Construction Estimating Spreadsheet`):** Bricklayers, carpenters, and plumbers taking on their first full turnkey builds who need a structured **Schedule of Works framework** so hidden costs never slip through the cracks.
- **Extension & Loft Conversion Specialists (`House Extension Cost Calculator`):** Contractors quoting single-storey rear extensions, double-storey wrap-arounds, and dormer lofts who need repeatable labour and material breakdowns.
- **Junior Quantity Surveyors & Freelance Estimators (`BOQ Excel Template`):** Professionals managing multiple regional subcontractor rate cards who want a clean, zero-maintenance workbook.
- **Self-Builders & Property Renovators (`House Building Cost Calculator`):** Project owners who want a bottom-up construction budget to sense-check builder tenders and spot missing provisional sums.

### 3 Everyday Situations Where This Workbook Pays for Itself Immediately
1. **Sunday-Night Extension Quote in Under 15 Minutes:** Paste measured foundations, cavity walls, flat warm roof, and plasterboarding into `04_Project_Estimate`. Walk into Monday's client meeting with a clean, itemized PDF quote instead of a rough lump-sum email.
2. **Backup Subcontractor Reality Check:** Your regular groundworks crew is booked out and the backup crew is 15% pricier. Switch the contractor profile in `01_Setup` and see the exact impact on your net margin in seconds—*before* you commit to a fixed price.
3. **Go / No-Go Margin Check:** Before tying up your team for 16 weeks during peak season, check `06_Internal_Estimate` to verify your exact cash profit after skips, scaffolding, and contingency—so you only take jobs worth building.

*Honest Scope Note:* Purpose-built for UK domestic construction, extensions, refurbishments, and small new builds. It is **not** intended for multi-million-pound civil highways contracts, multi-user cloud ERPs, or 3D BIM polygon takeoff.

---

## Free Web Demo vs. Full Offline Excel Workbook

Use the free browser demo to verify the logic on a quick test job. When you are quoting live residential projects—and want to save your own regional trade rates, protect your commercial data offline, and export homeowner-ready quotes without paying monthly SaaS fees—step up to the full local Excel workbook:

| Capability | Free Online Web Demo | Full Local Excel Workbook (One-Time Purchase) |
| :--- | :--- | :--- |
| **Best For** | 60-second logic test in your browser | Unlimited live extensions, loft conversions & refurb tenders |
| **Custom Regional Trade & Subbie Rate Library** | Fixed sample rates | Save, edit, and switch unlimited regional subcontractor rate cards |
| **3-Tier Item Material Waste Engine** | Basic demo | Full hierarchy: Manual Override > Master Item Default > Global Default |
| **Client-Safe Homeowner PDF Quote (`07_Customer_Estimate`)** | Summary only | Full itemized schedule with prelims & OHP absorbed automatically to £0.01 |
| **6-Point Anti-Error Audit (`08_Checks`)** | Not included | Auto-flags missing rates, unregistered codes & balance mismatches |
| **Commercial Privacy & Ongoing Cost** | Temporary browser session | **100% offline `.xlsx` file** — pay once, own forever, zero monthly fees |

One missed brickwork waste allowance or haggled skip line easily costs £2,000–£5,000. You get a complete, reusable estimating system for a single one-time payment—backed by a **30-day money-back guarantee** on the product page.

**[View Full Screenshots, Details & Download the Complete Excel Workbook on Theseus Workshop](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)**

---

## Beyond Quoting: Protect Your Margin After You Win the Job

Winning a well-priced job is Step 1. Protecting that profit once site work begins—when supplier invoices lag behind actual progress and client variations creep in—is Step 2.

At **Theseus Workshop**, our goal is to give small and mid-sized contractors a modular, cost-friendly set of offline Excel decision tools so you never have to overpay for complex enterprise ERP suites:

| Project Stage | Theseus Workshop Toolkit | What It Protects | Access |
| :--- | :--- | :--- | :--- |
| **Stage 1: Pre-Contract Pricing & Quoting** *(This Repo)* | **UK Residential Construction Estimating & Quote Engine** | Locks in accurate item-level waste, subcontractor rate swaps, absorbed prelims, breakeven floor, and a homeowner-safe quote **before you sign**. | **[Full Workbook (One-Time Purchase)](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)** |
| **Stage 2: Monthly On-Site Cost Control** *(Free Companion)* | **Monthly Construction CVR & Site Accruals Tracker** | Takes your winning baseline budget from Stage 1 and tracks real profit, unbilled site accruals, variation risk, and Estimate at Completion (EAC) **every month on site**. | **[Free ($0+ Pay What You Want)](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=upsell_estimating_readme)** |

> **New to Theseus Workshop?** You can also grab our **[Free ($0+ Pay What You Want) Monthly Construction CVR & Accruals Excel Template](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=upsell_estimating_readme)** anytime to experience how clean and practical our local Excel workbooks feel on your own desktop.

---

## Questions, Bug Reports & Ongoing Updates

This estimating workbook is a core flagship product at Theseus Workshop. It is **actively maintained and continuously refined** based on real builder feedback—fixing edge-case bugs, expanding UK residential work sections, and keeping formulas rock-solid across Excel updates.

- **Ask a workflow or estimating question:** [Join Q&A Discussions (Schedule of Works, rates, prelims, quotes)](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Request a work section or feature:** [Suggest improvements & ideas](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or formula edge case:** [Open the UK residential costing issue form](https://github.com/HyVoid/UK-residential-construction-estimating/issues/new?template=bug-report.yml)
- **Follow version improvements:** [View product updates & maintenance notes](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*When reporting a costing issue, please include the work section, unit, rate input, and expected vs. actual result using anonymized figures (never share live client names or addresses).*

---

## Technical Details & Worked Commercial Example

<details>
<summary>For technical reviewers, Quantity Surveyors, and Excel practitioners (Architecture, 3 Detailed Estimating Traps, Worked Hertfordshire Example, Dynamic Formulas & Validation Rules)</summary>

### Workbook Architecture

The workbook operates across four functional layers and eight worksheets. Data flows strictly in one direction ($\text{Configuration} \rightarrow \text{Master Data} \rightarrow \text{Calculation} \rightarrow \text{Output}$), eliminating circular references and protecting audit integrity:

```text
[01_Setup] (Global Parameters & Contractor Switcher)
   │
   ├── Controls currency, contractor selection, waste defaults, prelims mode, and margin targets
   ▼
[02_Item_Master] ─────────────▶ [03_Rate_Library]
(WBS Taxonomy & Descriptions)    (Subcontractor Rate Matrix: Labour / Material / Plant)
   │                               │
   └──────────────┬────────────────┘
                  ▼
       [04_Project_Estimate] ◀────── [05_Adjustments]
       (Dynamic Calculation Engine)   (Prelims, Provisional Sums, Site Allowances)
                  │
         ┌────────┴────────────────────────┐
         ▼                                 ▼
[06_Internal_Estimate]           [07_Customer_Estimate]
(Detailed Commercial Bottom-Line) (Clean Desensitized Client Tender)
         │                                 │
         └────────────────┬────────────────┘
                          ▼
                     [08_Checks]
         (Data Integrity, Code Mapping, Margin Audit)
```

| Layer | Worksheet Name | Operational Responsibility | Input / Formula Type |
| :--- | :--- | :--- | :--- |
| **01. Control** | `01_Setup` | Holds global configuration variables, company metadata, target margins, and contractor dropdown triggers. | User Inputs & Dynamic Lists |
| **02. Master Data** | `02_Item_Master` | Establishes standard WBS, trade codes (`GW`, `MAS`, `CAR`, etc.), units of measure, and default material waste. | Master Taxonomy (Static / Append) |
| **02. Master Data** | `03_Rate_Library` | Maintains multi-contractor cost vectors across Labour, Material, Subcontract, and Plant. | Relational Pricing Tables |
| **03. Calculation** | `04_Project_Estimate` | Primary workspace. Ingests takeoff quantities, evaluates effective waste, matches contractor rates, and aggregates direct cost lines. | Single-Point Dynamic Spill Arrays |
| **03. Calculation** | `05_Adjustments` | Isolates site preliminaries, scaffold/skip durations, and client provisional allowances. | Structured Item Schedules |
| **04. Reporting** | `06_Internal_Estimate` | Builds complete commercial waterfall: $\text{Direct Costs} + \text{Prelims} = \text{Prime Cost} \rightarrow \text{OHP} \rightarrow \text{Contingency} \rightarrow \text{Breakeven}$. | Dynamic Section Aggregation |
| **04. Reporting** | `07_Customer_Estimate` | Synthesizes an auditable, desensitized client quote schedule, blending overheads into item rates. | Desensitized Spill Arrays |
| **04. Governance** | `08_Checks` | Runs continuous 6-point data integrity, unmapped code detection, missing rate alerts, and trial balance reconciliation. | Automated Boolean & Variance Audits |

---

### Real-World Case Study: How One Missed Waste & Access Shift Wiped Out 12.6% Margin

On a £260,000 double-storey extension, a small contractor applied a flat 15% markup onto a single blended square-metre brickwork rate from a previous job. However, narrow rear access required small-dumper hire, and the client's chosen facing bricks produced 10% cutting waste instead of the standard 5%. Because the quote used one blended rate, £4,200 in extra brick wastage and £3,800 in extra plant hire were never captured. The quote won the job—but after five months on site, the builder walked away with a 3.4% net return instead of the planned 16%.

Below are the exact mathematical mechanisms built into the workbook to prevent these three core traps:

#### Trap 1: Blended Subcontractor Rate Compression
- **Flawed Decision:** Applying a historical blended rate of £85.00/$\text{m}^2$ to $140\,\text{m}^2$ of masonry when handmade water-struck facing bricks (£1,150/1,000 bricks) and manual hod-carrying push actual direct cost to £110.00/$\text{m}^2$ (£62.00 material + £48.00 labour).
- **Financial Impact:** £3,500 net cash loss on a single trade line (£15,400 actual vs. £11,900 priced).
- **Workbook Fix:** Unbundles direct costs into four vectors (Labour, Material, Subcontract, Plant) mapped by composite key (`Contractor|ItemCode`).

<details>
<summary>View Multi-Vector Rate Matching Logic</summary>

```excel
=LET(
    target_contractor, '01_Setup'!$C$5,
    input_codes, A4:A500,
    rate_contractors, '03_Rate_Library'!A4:A1000,
    rate_codes, '03_Rate_Library'!B4:B1000,
    rate_matrix, '03_Rate_Library'!D4:G1000,
    composite_keys, rate_contractors & "|" & rate_codes,
    lookup_keys, target_contractor & "|" & input_codes,
    IF(input_codes="", "", 
        XLOOKUP(lookup_keys, composite_keys, rate_matrix, 0, 0)
    )
)
```
</details>

#### Trap 2: Uncompounded Waste on Net Quantities
- **Flawed Decision:** Measuring $100\,\text{m}^2$ of diagonal floor tiling (12% real waste) and $80\,\text{m}^2$ of facing brickwork (8% real waste) from CAD drawings, relying on a flat 5% tender contingency.
- **Financial Impact:** Under-ordering by $7\,\text{m}^2$ of tiles and $6.4\,\text{m}^2$ of bricks, causing emergency short-batch freight fees and three days of site downtime.
- **Workbook Fix:** Applies tiered item-level waste before unit pricing: $\text{Manual Override \%} > \text{Master Item Baseline \%} > \text{Global Default \%}$.

<details>
<summary>View Effective Waste Determination Logic</summary>

```excel
=LET(
    codes, A4:A500,
    manual_waste, G4:G500,
    master_codes, '02_Item_Master'!A4:A500,
    master_waste, '02_Item_Master'!F4:F500,
    global_default, '01_Setup'!$C$6,
    looked_up_waste, XLOOKUP(codes, master_codes, master_waste, global_default, 0),
    IF(codes="", "", 
        IF(manual_waste<>"", manual_waste, 
            IF(looked_up_waste<>"", looked_up_waste, global_default)
        )
    )
)
```
</details>

#### Trap 3: Transparent Preliminary Items Negotiated Away by Clients
- **Flawed Decision:** Exposing scaffolding (£6,500), temporary welfare (£1,800), and supervision (£9,000) as separate client quote lines, prompting the homeowner to demand £8,300 be removed to win the contract.
- **Financial Impact:** Operating expenses do not disappear when crossed off a quote—striking them cuts straight out of take-home profit.
- **Workbook Fix:** Isolates preliminaries internally in `05_Adjustments` and `06_Internal_Estimate`, then absorbs them proportionally across physical work sections in `07_Customer_Estimate`.

<details>
<summary>View Proportional Markup Absorption Logic</summary>

```excel
=LET(
    codes, '04_Project_Estimate'!A4:A500,
    base_rates, '04_Project_Estimate'!P4:P500,
    direct_total, '06_Internal_Estimate'!$C$22,
    internal_gross, '06_Internal_Estimate'!$C$28,
    ps_total, '06_Internal_Estimate'!$C$27,
    markup_factor, IF(direct_total>0, (internal_gross - ps_total) / direct_total, 1),
    filtered_rates, FILTER(base_rates, codes<>""),
    filtered_rates * markup_factor
)
```
</details>

---

### Worked Example: Hertfordshire Extension & Loft Conversion

#### 1. Raw Inputs (`01_Setup` & `04_Project_Estimate`)
- **Project:** $45\,\text{m}^2$ Ground-Floor Wrap-Around Extension + Rear Dormer Loft Conversion.
- **Contractor Selected:** `Apex_Builders_Herts`
- **Global Parameters:** Default Waste = $5.0\%$, Prelims Mode = Fixed (`05_Adjustments`), OHP = $15.0\%$, Contingency = $5.0\%$, VAT = $20.0\%$.
- **Key Measured Takeoffs:**
  - `GW-001` (Strip foundation excavation): $24.0\,\text{m}^3$
  - `GW-002` (Ready-mix concrete C20/25 poured): $16.5\,\text{m}^3$ (Standard waste $5.0\%$)
  - `MAS-001` (Facing brickwork 102.5mm skin): $68.0\,\text{m}^2$ (Manual override waste: $8.0\%$)
  - `STL-001` (Structural Steel Universal Beams fabricated & hoisted): $1.85\,\text{t}$
  - `ROO-001` (Concrete interlocking roof tiles): $52.0\,\text{m}^2$ (Standard waste $8.0\%$)
- **Adjustments Entered (`05_Adjustments`):**
  - Independent Scaffolding (10-week rental): £4,800.00
  - Site Waste Clearance (4x 8-yard skips): £1,440.00
  - Temporary Site Welfare & Secure Storage: £1,250.00
  - Provisional Sum (Kitchen cabinetry & appliances allowance): £20,000.00

#### 2. Intermediate Engine Calculations (`04_Project_Estimate`)
- `MAS-001` Net Calculated Qty: $68.0 \times (1 + 0.08) = 73.44\,\text{m}^2$
- `MAS-001` Contractor Rates: Labour £42.00, Material £48.50, Subcontract £0.00, Plant £4.50 $\rightarrow$ Composite Rate = £95.00/$\text{m}^2$
- `MAS-001` Direct Line Cost: $73.44\,\text{m}^2 \times £95.00 = £6,976.80$
- Aggregated Project Direct Costs ($\sum \text{Direct Cost}$ across all trades): **£112,450.00**

#### 3. Commercial Waterfall (`06_Internal_Estimate`)
$$\begin{aligned}
\text{Total Direct Cost} &= £112,450.00 \\
\text{Total Preliminaries} &= £7,490.00 \\
\hline
\mathbf{\text{Prime Cost}} &= £119,940.00 \\
\text{Overhead \& Profit (15.0\% on Prime)} &= £17,991.00 \\
\text{Contingency (5.0\% on Prime)} &= £5,997.00 \\
\text{Provisional Sums} &= £20,000.00 \\
\hline
\mathbf{\text{Gross Internal Contract Sum (Net of VAT)}} &= \mathbf{£163,928.00} \\
\text{Breakeven Floor (Direct + Prelims)} &= £119,940.00 \\
\text{Project Target Gross Margin} &= \frac{£163,928 - £119,940}{£163,928} = \mathbf{26.83\%} \quad (\text{includes Provisional Sums})
\end{aligned}$$

#### 4. Client-Facing Translation (`07_Customer_Estimate`)
- **Proportional Absorption Multiplier:**
  $$\text{Markup Factor} = \frac{£163,928 - £20,000}{£112,450} = 1.27993$$
- **Client Line Rate:** The homeowner sees `MAS-001` priced at $£95.00 \times 1.27993 = \mathbf{£121.59/\text{m}^2}$, yielding a line total of £8,929.57.
- **Commercial Outcome:** The builder tenders at **£163,928.00 + VAT (£196,713.60 gross)** with zero exposed preliminary lines and a fully protected £23,988 commercial cushion (OHP + Contingency).

---

### Formula Reference

<details>
<summary>01_Setup: Dynamic Contractor Indexing</summary>

```excel
=SORT(UNIQUE(FILTER('03_Rate_Library'!A4:A500, '03_Rate_Library'!A4:A500<>"")))
```
*Purpose*: Extracts a sorted, unique vector of active contractors from the rate matrix to populate cell `$C$5` data validation dynamically.
</details>

<details>
<summary>04_Project_Estimate: Direct Cost Full-Vector Multiplication</summary>

```excel
=LET(
    codes, A4:A500,
    net_qty, I4:I500,
    labour_r, J4:J500,
    mat_r, K4:K500,
    subc_r, L4:L500,
    plant_r, M4:M500,
    tot_rate, P4:P500,
    IF(codes="", "",
        HSTACK(
            net_qty * labour_r,
            net_qty * mat_r,
            net_qty * subc_r,
            net_qty * plant_r,
            net_qty * tot_rate
        )
    )
)
```
*Purpose*: Executes horizontal 5-column spill (Q through U) multiplying net quantities by four-way cost vectors and composite rates simultaneously.
</details>

<details>
<summary>06_Internal_Estimate: Dynamic Work Section Aggregation</summary>

```excel
=LET(
    active_sections, SORT(UNIQUE(FILTER('04_Project_Estimate'!D4:D500, '04_Project_Estimate'!D4:D500<>""))),
    labour_col, SUMIFS('04_Project_Estimate'!Q$4:Q$500, '04_Project_Estimate'!$D$4:$D$500, active_sections),
    mat_col, SUMIFS('04_Project_Estimate'!R$4:R$500, '04_Project_Estimate'!$D$4:$D$500, active_sections),
    subc_col, SUMIFS('04_Project_Estimate'!S$4:S$500, '04_Project_Estimate'!$D$4:$D$500, active_sections),
    plant_col, SUMIFS('04_Project_Estimate'!T$4:T$500, '04_Project_Estimate'!$D$4:$D$500, active_sections),
    total_col, labour_col + mat_col + subc_col + plant_col,
    HSTACK(active_sections, labour_col, mat_col, subc_col, plant_col, total_col)
)
```
*Purpose*: Groups all project direct expenses by their respective construction trades dynamically without requiring preset rows.
</details>

<details>
<summary>08_Checks: Mathematical Balance Reconciliation</summary>

```excel
=LET(
    customer_net, SUM('07_Customer_Estimate'!F4:F500) + '06_Internal_Estimate'!$C$27,
    internal_gross, '06_Internal_Estimate'!$C$28,
    tolerance, '01_Setup'!$C$12,
    IF(ABS(customer_net - internal_gross) <= tolerance, 
        "✅ PASS: Trial balance reconciled within tolerance", 
        "❌ FAIL: Imbalance detected [" & TEXT(customer_net - internal_gross, "£#,##0.00") & "]"
    )
)
```
*Purpose*: Performs strict trial balance verification between customer-facing tenders and internal bottom-line costs.
</details>

---

### Validation Rules

| Worksheet | Cell / Range | Rule Target | Validation Rule | Error Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `01_Setup` | `$C$5` | Active Contractor | Dropdown list bound to `='01_Setup'!$F$4#` | Rejects unregistered contractor names. |
| `01_Setup` | `$C$6:$C$11` | Financial Percentages | Number validation: $\ge 0.0\%$ and $\le 100.0\%$ | Prevents negative or invalid tax/markup inputs. |
| `02_Item_Master` | `A4:A500` | Master Item Code | Unique text string; duplicates audited in `08_Checks` | Flags warning in governance board if master key is duplicated. |
| `04_Project_Estimate` | `A4:A500` | Takeoff Item Code | Must exist in `02_Item_Master!A4:A500` | Displays `"⚠️ Unregistered Code"` in description and triggers audit failure in `08_Checks`. |
| `04_Project_Estimate` | `B4:B500` | Measured Quantity | Numeric value $\ge 0$ | Formula suppresses calculations if quantity is omitted or non-numeric. |
| `04_Project_Estimate` | `N4:N500` | Rate Override | Numeric value $> 0$ | Requires mandatory explanation text in column O (`Override_Reason`). |
| `08_Checks` | `$C$9` | Model Balance Check | $|\text{Customer Net} - \text{Internal Gross}| \le 0.01$ | Displays prominent red flag: `"❌ FAIL: Imbalance detected"`. |

</details>

---

## More Offline Construction & Business Decision Toolkits from Theseus Workshop

**Theseus Workshop** builds lightweight, affordable, locally stored Excel decision toolkits for SME contractors and business operators who want **executive-level commercial clarity in minutes**—without paying recurring monthly fees for bloated enterprise software.

- **[Browse All Plug-and-Play Construction & Business Toolkits at Theseus Workshop](https://theseusworkshop.com/?utm_source=github&utm_medium=GitHub%20README)**
- **[Free ($0+ PWYW) Construction Monthly CVR & Accruals Excel Template](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=upsell_estimating_readme)** — Track true forecast profit, site accruals, variation risk, and EAC margin drift every month once construction starts.
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — Identify which contractor projects and clients are truly profitable after all actual job costs.
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** — Determine the maximum bankable land acquisition price across comparables, build costs, and profit-on-cost targets.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — Evaluate multifamily renovation returns under financing and operating scenarios.
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Calculate property value across multiple valuation methods with tax and CapEx modeling.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecast weekly and monthly liquidity across jobs and supplier payment terms.

<details>
<summary>Explore 20+ More Business, E-Commerce & Finance Excel Decision Toolkits</summary>

- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Measure multi-currency trade profitability across cross-border operations.
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — Compare lending scenarios using risk-adjusted borrower and collateral assumptions.
- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — Separate personal and business cash flows into independently tracked budget tracks.
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — Distribute shared supplier invoices across multiple legal entities and operating assets.
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — Track investment pool ownership continuously using NAV-based unit accounting.
- **[shopify-cash-flow-forecast-excel-toolkit](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit)** — Connect Shopify sales, bank transactions, ad spend, and inventory purchasing into a 12-week cash flow framework.
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Govern pricing recommendations through configurable guardrails.
- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — Transform Amazon Seller Central SQP and Sellerboard exports into standardized executive reviews.
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Allocate factory labor, utilities, overhead, and material costs to every SKU.
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Reconcile sales payouts, shipping, payment fees, and commissions for true order-level profitability.
- **[Flora-Pastry-Coffee-Shop-Operating-Control-System](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System)** — Connect recipe costing, sales, inventory consumption, and OPEX for café profitability.
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — Measure booking-level freight profitability across mixed-currency transactions.
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — Consolidate customs clearance and fleet execution data into container-level profitability.
- **[family-loan-tracker-excel](https://github.com/HyVoid/family-loan-tracker-excel)** — Reconcile long-term fund transfers and interest accruals into a current outstanding balance.
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — Forecast integrated financial statements linking revenue, expenses, working capital, and debt.
- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — Allocate shared corporate expenses across operating buildings while preserving audit trails.
- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — Calculate SKU-level landed costs, cost-to-serve, and pocket-margin waterfalls.
- **[custom-label-pricing-calculator](https://github.com/HyVoid/custom-label-pricing-calculator)** — Calculate parametric label pricing across quantity tiers and substrate costs.
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — Reconcile PO landed costs against actual freight, duty, FX, and retailer deductions.
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — Track weekly cash burn pacing, MRR/ARR waterfall variance, and payroll vs. budget.
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — Forecast multi-year cash burn, runway, unit economics, and fundraising dilution.
- **[shopify-pnl-reconciliation-excel](https://github.com/HyVoid/shopify-pnl-reconciliation-excel)** — Reconcile multi-store Shopify sales against SKU COGS, OPEX, and bank statements.
- **[travel-agency-accounting-excel-template](https://github.com/HyVoid/travel-agency-accounting-excel-template)** — Calculate per-booking tour job costs, gross margins, and multi-currency cash flow.

</details>

---

## License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.
