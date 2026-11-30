[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# UK Residential Construction Estimating Excel Template, Builders Costing Spreadsheet & Free House Extension Quote Calculator

<img width="1116" height="790" alt="UK Residential Construction Estimating Excel Template Dashboard" src="https://github.com/user-attachments/assets/ef19083b-5749-48f9-a64e-ce3f13936127" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Platform](https://img.shields.io/badge/Platform-Free%20Web%20Demo%20%7C%20Local%20Excel-emerald.svg)](#)
[![Pricing](https://img.shields.io/badge/Model-One--Time%20Purchase%20%C2%B7%20No%20SaaS-2251FF.svg)](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)
[![Status](https://img.shields.io/badge/Maintenance-Actively%20Updated%20Flagship-orange.svg)](#questions-ongoing-updates--bug-reports)

**Pricing a residential building job looks like one simple task—until ten hidden variables collide on a Sunday night.**

Small UK builders, sole traders, and first-time estimators rarely lose money because of poor craftsmanship on site. They lose it at the kitchen table before the job even starts—when a single missed waste factor, an unrecovered skip, or a rough blended rate quietly erases weeks of hard work.

Yet most commercial estimating tools leave smaller teams stuck between two bad choices: pay £100–£200 every month for bloated enterprise software built for large main contractors, or build a fragile DIY spreadsheet from scratch and hope nothing breaks when a quote changes.

We built this **UK residential construction estimating Excel template** and **free online house extension quote calculator** around a simple idea: **expert Quantity Surveyor (QS) commercial logic should not be locked behind expensive software or years of formal training.** This plug-and-play workbook packages professional estimating discipline into standard Microsoft Excel—so you can turn raw measurements into accurate cost breakdowns and a sharp, homeowner-ready quote in minutes, with complete confidence in your numbers.

> ### Start Here: Verify the Logic Free or Explore the Full Offline Workbook
>
> - **Test the estimating logic in 60 seconds (Free, No Signup):** [Launch the Free Browser-Based UK Building Quote Calculator](https://hyvoid.github.io/UK-residential-construction-estimating/) or [inspect the 8-tab layout in Google Sheets](#spreadsheet-preview).
> - **Ready for live residential tenders offline?** [View Full Walkthrough, Screenshots & Get the Complete 8-Tab Excel Workbook on Theseus Workshop](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README) — one-time purchase, zero monthly SaaS fees, 100% local offline file.

---

## Why "Knowing the Basics" Still Isn't Enough: The Hidden Multi-Factor Trap in Building Quotes

Most tradespeople, sole traders, and small contractors already understand the *theory* of pricing a job: measure the work, add material waste, include skips and scaffolding, and put a healthy markup on top.

So why do capable builders still finish a 12-week house extension or loft conversion only to find their bank balance barely moved?

**Because residential estimating is a single business decision governed by dozens of cross-dependent variables.** Change one real-world detail—a narrow driveway, a switch to handmade facing bricks, or a backup groundworks crew—and that single change ripples across material quantities, labour hours, plant hire, preliminaries recovery, breakeven floor, VAT, and the client's line-item schedule all at once.

Even when you understand every rule in theory, trying to juggle all of those moving parts manually in a blank spreadsheet almost always triggers one of these four beginner blind spots:

### 1. The "All-In Rate" Blind Spot (When Cost Drivers Move Separately)
- **What usually happens:** You apply a familiar lump rate—say £95 per sq m for brickwork or £1,800 per sq m for an extension—directly against the drawing area.
- **The industry law:** Every construction task is driven by four independent cost vectors: **Labour, Materials, Subcontractors, and Plant Hire**. If a client upgrades to handmade water-struck bricks (+25% material cost) *and* tight rear access forces manual barrowing or a micro-dumper (+plant and +labour time), a blended square-metre rate completely masks the double hit until the merchant invoices arrive.
- **What cross-checking requires:** Physical measurements must stay locked and separate from your pricing library (`03_Rate_Library`), while every line splits cleanly into Labour, Materials, Subcontract, and Plant—so swapping a supplier or subcontractor updates the whole estimate without ever disturbing your measurements.

### 2. The "Drawing vs. Delivery" Waste Blind Spot (Geometry vs. Financial Buffer)
- **What usually happens:** You measure 100 sq m of cavity walling or diagonal floor tiling from the architect's drawings, multiply by the unit rate, and hope a flat 5% contingency at the bottom absorbs offcuts.
- **The industry law:** **Material waste is physical geometry, not financial contingency.** Offcuts around window reveals, diagonal tile layouts, and timber joist lengths routinely force you to order 7% to 12% more material than the net drawing area. Worse, waste compounds *upstream*—it changes material spend, which then alters your Overhead & Profit (OHP), Contingency, and VAT downstream. On a £200,000 job, missing item-level waste silently leaks £3,000–£6,000 straight out of your take-home profit.
- **What cross-checking requires:** A tiered waste hierarchy (*Manual Job Override* > *Master Item Standard* > *Global Default*) applied to each line's net measurement *before* trade rates are multiplied.

### 3. The Markup vs. Margin & Breakeven Floor Blind Spot
- **What usually happens:** You add a 20% markup to direct trade costs and assume you are earning a 20% net profit margin—leaving room to knock 5% off if the homeowner pushes back.
- **The industry law:** Adding a 20% markup to £100,000 of costs generates £120,000 in revenue, which is only a **16.67% gross margin** ($\frac{£20,000}{£120,000}$)—*before* paying for site setup, business overheads, and unforeseen site risk. If you then concede a "small" 5% discount on the total quote during negotiation, you do not lose 5% of your profit; you can easily wipe out **a third of your actual net return**.
- **What cross-checking requires:** A structured commercial waterfall (`06_Internal_Estimate`) that clearly separates **Prime Cost / Hard Breakeven Floor** ($\text{Direct Costs} + \text{Site Preliminaries}$) from Overhead & Profit, Contingency, Provisional Sums, and VAT—so you know to the exact pound where a job stops being worth taking.

### 4. The "Exposed Preliminaries" Blind Spot (Internal Truth vs. Client Presentation)
- **What usually happens:** You list scaffolding (£4,800), muck-away skips (£1,440), temporary welfare (£1,250), and builder's profit as separate visible lines at the bottom of the client quote.
- **The industry law:** Homeowners gladly pay for foundations, structural steel, roofs, and plastering—they resent paying for portaloos, skips, and "builder's margin." Exposing preliminaries invites clients to cross lines off your tender or insist on "ordering their own skips," stripping out real operating expenses you still have to pay.
- **What cross-checking requires:** Keeping preliminaries 100% transparent inside your own cost sheet (`05_Adjustments` & `06_Internal_Estimate`), while mathematically **absorbing** them proportionally across visible trade rates in a separate client schedule (`07_Customer_Estimate`)—excluding Provisional Sums from distortion, and reconciling both totals to within £0.01.

> ### The Gap Between "Understanding the Principle" and "Executing It Under Pressure"
> Reading those four industry rules takes 3 minutes. Wiring them together reliably on a Sunday evening—so that swapping a groundworks crew automatically re-prices 40 trade rows, applies per-material waste, recalculates your breakeven floor, proportionally absorbs skips and scaffolding into client rates, protects Provisional Sums, and passes a £0.01 trial-balance audit without a single broken `SUM` formula—is where manual spreadsheets quietly break down.
>
> **That is why this workbook exists:** all of that cross-factor QS logic is already built, tested, and wired together for you. You bring your measurements and local rates; the workbook handles every interlocking calculation automatically.

---

## How It Works: Turn Complex Cross-Checks into a 4-Step Routine

Designed for busy builders, sole traders, and small teams—not Excel programmers. You only fill in clean input cells; every lookup, waste multiplier, rate swap, and audit check runs automatically:

1. **Set Your Job Rules & Active Subcontractor (`01_Setup`)**
   Select your active trade/subcontractor pricing profile from a dropdown menu. Enter your target **Overhead & Profit (OHP %)**, **Contingency %**, **Preliminaries mode**, and **UK VAT rate**.
2. **Paste Your Drawing Measurements (`04_Project_Estimate`)**
   Paste your `Takeoff_Item_Code` and `Measured_Quantity` straight from your measurement notes. The engine instantly pulls matching Labour, Material, Subcontractor, Plant, and item-specific waste rates.
3. **Add Site Preliminaries & Client Provisional Sums (`05_Adjustments`)**
   Record job-specific running costs (scaffolding hire weeks, skips, temporary welfare, site supervision) alongside client allowances (kitchen units, sanitaryware, bifold doors).
4. **Verify Your Profit Floor & Export a Professional Client PDF (`06` to `08`)**
   Check your hard breakeven floor and clear net profit in `06_Internal_Estimate`, confirm all 6 automated audit checks are green in `08_Checks`, and print `07_Customer_Estimate` directly to a sharp, client-safe PDF quote you feel proud to put your company name on.

---

## Spreadsheet Preview

Want to inspect the 8-tab architecture, rate library, internal commercial waterfall, and desensitized client quote before deciding? Browse a read-only preview in Google Sheets:

**[View Live Spreadsheet Preview on Google Sheets](https://docs.google.com/spreadsheets/d/1ZHLhSVekkB-s3p9X6T03heVHA71k5-Sp/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)**

> **Compatibility Note on Preview:** Google Sheets may show occasional `#NAME?` messages due to dynamic-array syntax differences between Google Sheets and Microsoft Excel. These are preview-only artifacts and do not occur in the downloaded `.xlsx` file. Open the local workbook in **Microsoft 365, Excel 2021/2024, or modern WPS Office** for full automated performance.

---

## Why DIY Spreadsheets Break Under Real Job Changes (Feature & Pain-Point Comparison)

Every tab in this **Bill of Quantities (BOQ) and Schedule of Works Excel template** prevents a specific cross-factor mistake that costs small contractors time, credibility, and margin:

| Estimating Bottleneck (What You Need to Decide) | What Goes Wrong in a DIY Blank Spreadsheet | How This Automated UK Estimating Workbook Solves It |
| :--- | :--- | :--- |
| **Subcontractor Quote Comparison & Rate Swapping** | Re-typing labour and material figures across dozens of rows by hand—risking missed lines or broken `SUM` formulas | Switch the contractor dropdown in `01_Setup` to re-price Labour, Materials, Subcontract, and Plant across the entire job in 1 second |
| **Brickwork, Tile & Timber Waste Calculation** | Guessing one flat percentage at the bottom, underfunding high-waste materials while inflating low-waste trades | Applies a 3-tier waste engine (*Manual Override* > *Item Master* > *Global Default*) before unit pricing every line |
| **Skips, Scaffolding & Site Preliminaries Recovery** | Leaving prelims visible at the bottom where homeowners negotiate them off, or forgetting to adjust them when scope grows | Tracks prelims cleanly internally (`05_Adjustments`) and absorbs them proportionally across billable client trade rates |
| **Builder Markup vs. Profit Margin & Breakeven** | Confusing markup with margin and negotiating blindly without knowing your true walk-away floor | Builds an automatic commercial waterfall (`06_Internal_Estimate`) separating Prime Cost (breakeven), OHP, Contingency, and Provisional Sums |
| **Client-Ready Building Quote vs. Private Cost Base** | Spending an hour manually deleting cost columns via "Save As" and risking accidental leaks of your day rates or margin | Outputs a dedicated, desensitized `07_Customer_Estimate` tab hiding all internal rates and percentages while matching internal totals to £0.01 |
| **Catching Unpriced Items & Broken Totals** | Sending out a fixed-price tender and hoping you didn't leave a rate blank or drop a row outside the total range | Runs a live **6-Point Anti-Error Audit (`08_Checks`)** catching unregistered codes, zero rates, duplicate keys, and any balance mismatch |
| **Expanding the Schedule of Works** | Inserting rows mid-sheet breaks references or silently excludes new work items from subtotals | Powered by modern dynamic spill arrays (`LET`, `XLOOKUP`, `FILTER`) that expand automatically the moment you paste new lines |

---

## Who This Is Built For & Everyday Situations Where It Pays Off

We built this toolkit for practical operators—people who do not have an in-house estimating department, yet still need to make high-stakes pricing decisions and present themselves like an established business:

- **Small & Domestic UK Builders (`Builders Quote Template UK` / `Job Costing Spreadsheet`):** Hands-on business owners pricing £50k–£500k residential extensions, conversions, and renovations who want to lock in profit before signing JCT homeowner contracts.
- **Sole Traders & Tradespeople Moving Into Main Contracting (`Beginner Construction Estimating Spreadsheet`):** Bricklayers, carpenters, and plumbers stepping up to manage full turnkey jobs who want a structured **Schedule of Works checklist** so no hidden cost gets overlooked.
- **Extension & Loft Conversion Contractors (`House Extension Cost Calculator`):** Teams quoting single-storey rear extensions, double-storey wrap-arounds, and dormer lofts who need fast, repeatable labour and material breakdowns.
- **Junior Quantity Surveyors & Freelance Estimators (`BOQ Excel Template`):** Practitioners juggling multiple regional subcontractor rate cards who want a clean, zero-maintenance workbook.
- **Self-Builders & Property Renovators (`House Building Cost Calculator`):** Project owners who want a grounded, bottom-up construction budget to sense-check builder quotes and spot missing provisional sums.

### 3 Real-World Moments Where Ready-to-Use Tools Beat Guesswork
1. **Turning Sunday-Night Stress Into a Sharp Monday Quote:** Paste your measured foundations, cavity walls, flat warm roof, and plasterboarding into `04_Project_Estimate`. Instead of sending a rough lump-sum email and worrying you missed something, you hand the homeowner a clean, itemized PDF quote that immediately builds client confidence.
2. **Testing a Backup Subcontractor in Seconds:** Your usual groundworks crew is booked out, and the backup crew's rates are 15% higher. Flip the contractor dropdown in `01_Setup` and instantly see how the new rates move your tender total and net profit—*before* you commit to a fixed price.
3. **Making a Calm Go / No-Go Decision:** Before tying up your team on a 16-week refurbishment during peak season, check `06_Internal_Estimate` to see your exact breakeven floor and cash profit after skips, scaffolding, and contingency—so you only take on work that actually pays.

*Honest Scope Note:* Purpose-built for UK domestic construction, extensions, refurbishments, and small new-build homes. It is **not** designed for multi-million-pound civil highways contracts, multi-user cloud ERPs, or 3D BIM polygon takeoff.

---

## Free Browser Demo vs. Full Offline Excel Workbook

Use the free web demo anytime to test how the underlying estimating logic behaves on a quick sample job. When you are pricing live residential projects—and want a permanent, offline tool loaded with your own regional trade rates, full waste rules, and client-safe PDF quotes without paying monthly software subscriptions—the full local Excel workbook is ready on our product page:

| Capability | Free Browser Web Demo | Full Local Excel Workbook (One-Time Purchase) |
| :--- | :--- | :--- |
| **Best For** | 60-second logic test in your browser | Unlimited live extensions, loft conversions & refurb tenders |
| **Custom Regional Trade & Subbie Rate Library** | Fixed sample rates | Save, edit, and switch unlimited regional subcontractor rate cards |
| **3-Tier Item Material Waste Engine** | Basic demo | Full hierarchy (*Manual Override* > *Master Item* > *Global Default*) |
| **Client-Safe Homeowner PDF Quote (`07_Customer_Estimate`)** | Summary only | Complete itemized schedule with prelims & OHP absorbed to £0.01 |
| **6-Point Anti-Error Audit (`08_Checks`)** | Not included | Auto-flags missing rates, unregistered codes & trial balance gaps |
| **Commercial Privacy & Ongoing Cost** | Temporary browser session | **100% offline `.xlsx` file** — pay once, reuse forever, zero monthly SaaS |

One overlooked brickwork waste allowance or haggled skip line easily costs £2,000–£5,000. On the product page, you can inspect full screenshots, walkthrough details, and get the complete reusable workbook as a one-time purchase backed by a **30-day money-back guarantee**.

**[View Full Details, Screenshots & Get the Complete Excel Workbook on Theseus Workshop](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)**

---

## Beyond Quoting: Connecting Pre-Contract Pricing to On-Site Profit Control

Winning a properly priced job is Stage 1. Protecting that margin once work starts on site—when merchant invoices lag behind actual progress and client variations creep in—is Stage 2.

These two lightweight local Excel workbooks connect into one simple end-to-end workflow for small and mid-sized builders:

| Project Stage | Theseus Workshop Toolkit | What It Protects | Access |
| :--- | :--- | :--- | :--- |
| **Stage 1: Pre-Contract Pricing & Quoting** *(This Repo)* | **UK Residential Construction Estimating & Quote Engine** | Locks in item-level waste, subcontractor comparisons, absorbed prelims, breakeven floor, and a homeowner-safe quote **before you sign**. | **[Full Workbook (One-Time Purchase)](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)** |
| **Stage 2: Monthly On-Site Cost Control** *(Free Companion)* | **Monthly Construction CVR & Site Accruals Tracker** | Uses your winning baseline from Stage 1 to track real profit, unbilled site accruals, variation risk, and Estimate at Completion (EAC) **every month on site**. | **[Free ($0+ Pay What You Want)](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=upsell_estimating_readme)** |

> **Want to experience how our offline Excel workbooks feel on your own desktop first?** You can grab our **[Free ($0+ Pay What You Want) Monthly Construction CVR & Accruals Excel Template](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=upsell_estimating_readme)** anytime—no strings attached.

---

## About Theseus Workshop — Turning Expert Industry Knowledge Into Everyday Tools

**Theseus Workshop** was founded on a straightforward mission: **take professional, specialist-level commercial frameworks and turn them into clean, affordable, plug-and-play Excel tools that everyday operators, sole traders, and small businesses can use immediately.**

You should not have to hire a full-time commercial director—or pay recurring monthly fees for complex enterprise software you only use 10% of—just to make sound business decisions. Across our store, we build modular, locally stored Excel decision toolkits spanning five core business workflows:

- **Construction & Property:** Residential estimating, job costing, monthly CVR & accruals, and development feasibility.
- **Cash Flow Management:** Rolling liquidity forecasts, dual-track business/personal budgets, and P&L reconciliation.
- **Supply Chain & E-Commerce:** Landed cost calculators, freight job costing, multi-currency trade analysis, and SKU profitability.
- **Lean Manufacturing & Operations:** Factory SKU costing, recipe & café operating control, and pricing guardrails.
- **Compliance & Cost Allocation:** Multi-entity expense allocation, audit-ready cost distributions, and NAV/loan tracking.

Every flagship toolkit is built to help small teams **achieve big-company commercial clarity at a fraction of the cost**—offline, transparent, and ready to run the minute you open the file.

**[Browse All Plug-and-Play Business Decision Toolkits at Theseus Workshop](https://theseusworkshop.com/?utm_source=github&utm_medium=GitHub%20README)**

---

## Questions, Ongoing Updates & Bug Reports

This workbook is one of our flagship products and is **actively maintained and continuously improved** based on real contractor feedback—resolving edge-case bugs, refining UK residential work sections, and keeping formulas reliable across Excel versions to earn your long-term trust.

- **Questions & estimating workflow help:** [Ask in Community Q&A Discussions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions) (measurements, Schedule of Works, rates, prelims, quotes)
- **Suggest a UK trade section or feature:** [Share ideas & improvements](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a calculation or formula bug:** [Open the UK residential costing issue form](https://github.com/HyVoid/UK-residential-construction-estimating/issues/new?template=bug-report.yml)
- **Follow maintenance & version updates:** [Read product update notes](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*When reporting a costing issue, please mention the work section, unit, rate input, and expected vs. actual result using anonymized figures (never share real client names, addresses, or live tenders).*

---

## Technical Details & Worked Commercial Example

<details>
<summary>Open for technical reviewers, Quantity Surveyors & Excel practitioners (8-Tab Architecture, Real Case Study, Mathematical Formulas, Worked Hertfordshire Extension Example & Validation Rules)</summary>

### Workbook Architecture

The workbook operates across four distinct functional layers and eight worksheets. Data flows strictly in one direction ($\text{Configuration} \rightarrow \text{Master Data} \rightarrow \text{Calculation} \rightarrow \text{Output}$), eliminating circular references and protecting audit integrity:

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

### Real-World Case Study: How Two Unlinked Factors Wiped Out 12.6% Margin

On a £260,000 double-storey extension, a small contractor applied a flat 15% markup onto a single blended square-metre brickwork rate carried over from a previous job. However, narrow rear access required small-dumper hire, and the chosen facing bricks produced 10% cutting waste instead of the standard 5%. Because the estimate bundled all cost drivers into one cell, £4,200 in extra brick wastage and £3,800 in extra plant hire were never billed. The quote won the job—but after five months on site, the builder walked away with a 3.4% net return instead of the planned 16%.

Below are the three exact mechanisms built into the engine to prevent these cross-factor failures:

#### Mechanism 1: Unbundled Multi-Vector Subcontractor Rate Matching
- **The Failure Mode:** Applying a blended historical rate of £85.00/$\text{m}^2$ to $140\,\text{m}^2$ of masonry when handmade water-struck facing bricks (£1,150/1,000 bricks) and manual hod-carrying raise actual direct cost to £110.00/$\text{m}^2$ (£62.00 material + £48.00 labour)—causing a £3,500 net cash loss on a single trade line (£15,400 actual vs. £11,900 quoted).
- **Engine Fix:** Unbundles direct costs into four vectors (Labour, Material, Subcontract, Plant) matched via composite key (`Contractor|ItemCode`):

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

#### Mechanism 2: 3-Tier Upstream Material Waste Multiplier
- **The Failure Mode:** Measuring $100\,\text{m}^2$ of diagonal floor tiling (12% real waste) and $80\,\text{m}^2$ of facing brickwork (8% real waste) from CAD drawings while relying on a flat 5% summary contingency—causing under-orders of $7\,\text{m}^2$ of tiles and $6.4\,\text{m}^2$ of bricks, emergency short-batch freight fees, and three days of site downtime.
- **Engine Fix:** Calculates true procurement volume prior to unit pricing using tiered precedence ($\text{Manual Override \%} > \text{Master Item Baseline \%} > \text{Global Default \%}$):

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

#### Mechanism 3: Proportional Preliminaries & Overhead Absorption
- **The Failure Mode:** Exposing scaffolding (£6,500), temporary site welfare (£1,800), and site supervision (£9,000) as separate client quote lines, prompting the homeowner to demand £8,300 be struck off—cutting directly into net profit because fixed site running costs do not vanish.
- **Engine Fix:** Isolates preliminaries internally in `05_Adjustments` and `06_Internal_Estimate`, then distributes them proportionally across billable physical work items in `07_Customer_Estimate` (while keeping Provisional Sums undistorted):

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
| `08_Checks` | `$C$9` | Model Balance Check | $\lvert \text{Customer Net} - \text{Internal Gross} \rvert \le 0.01$ | Displays prominent red flag: `"❌ FAIL: Imbalance detected"`. |

</details>

---

## More Offline Business Decision Toolkits from Theseus Workshop

Explore companion construction, property, and cash-flow workbooks—or browse our full library across **Construction, Supply Chain, Cash Flow Management, Lean Manufacturing, and Compliance**:

- **[Free ($0+ PWYW) Construction Monthly CVR & Accruals Excel Template](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=upsell_estimating_readme)** — *Free Companion!* Track true forecast profit, site accruals, variation risk, and EAC margin drift every month once construction starts.
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — Identify which contractor projects and clients are truly profitable after all actual job costs.
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** — Determine the maximum bankable land acquisition price across comparables, build costs, and profit-on-cost targets.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — Evaluate multifamily renovation returns under financing and operating scenarios.
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Calculate property value across multiple valuation methods with tax and CapEx modeling.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecast weekly and monthly liquidity across jobs and supplier payment terms.

<details>
<summary>Explore 20+ More Offline Toolkits Across Supply Chain, Cash Flow, Lean Manufacturing & Compliance</summary>

#### Supply Chain, Logistics & Trade
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — Measure booking-level freight profitability across mixed-currency transactions.
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — Consolidate customs clearance and fleet execution data into container-level profitability.
- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — Calculate SKU-level landed costs, cost-to-serve, and pocket-margin waterfalls.
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — Reconcile PO landed costs against actual freight, duty, FX, and retailer deductions.
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Measure multi-currency trade profitability across cross-border operations.

#### Lean Manufacturing, Production & Pricing Operations
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Allocate factory labor, utilities, overhead, and material costs to every SKU.
- **[Flora-Pastry-Coffee-Shop-Operating-Control-System](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System)** — Connect recipe costing, sales, inventory consumption, and OPEX for café profitability.
- **[custom-label-pricing-calculator](https://github.com/HyVoid/custom-label-pricing-calculator)** — Calculate parametric label pricing across quantity tiers and substrate costs.
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Govern pricing recommendations through configurable guardrails.

#### Cash Flow Management, E-Commerce & Financial Modeling
- **[shopify-cash-flow-forecast-excel-toolkit](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit)** — Connect Shopify sales, bank transactions, ad spend, and inventory purchasing into a 12-week cash flow framework.
- **[shopify-pnl-reconciliation-excel](https://github.com/HyVoid/shopify-pnl-reconciliation-excel)** — Reconcile multi-store Shopify sales against SKU COGS, OPEX, and bank statements.
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Reconcile sales payouts, shipping, payment fees, and commissions for true order-level profitability.
- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — Transform Amazon Seller Central SQP and Sellerboard exports into standardized executive reviews.
- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — Separate personal and business cash flows into independently tracked budget tracks.
- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — Forecast integrated financial statements linking revenue, expenses, working capital, and debt.
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — Track weekly cash burn pacing, MRR/ARR waterfall variance, and payroll vs. budget.
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — Forecast multi-year cash burn, runway, unit economics, and fundraising dilution.
- **[travel-agency-accounting-excel-template](https://github.com/HyVoid/travel-agency-accounting-excel-template)** — Calculate per-booking tour job costs, gross margins, and multi-currency cash flow.

#### Compliance, Governance & Cost Allocation
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — Distribute shared supplier invoices across multiple legal entities and operating assets.
- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — Allocate shared corporate expenses across operating buildings while preserving audit trails.
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — Track investment pool ownership continuously using NAV-based unit accounting.
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — Compare lending scenarios using risk-adjusted borrower and collateral assumptions.
- **[family-loan-tracker-excel](https://github.com/HyVoid/family-loan-tracker-excel)** — Reconcile long-term fund transfers and interest accruals into a current outstanding balance.

</details>

---

## License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.
