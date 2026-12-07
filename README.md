# UK Residential Construction Estimating Excel Template & Builders Quote Workbook

<img width="1116" height="790" alt="UK Residential Construction Estimating Excel Template Dashboard" src="https://github.com/user-attachments/assets/ef19083b-5749-48f9-a64e-ce3f13936127" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Format](https://img.shields.io/badge/Format-Browser%20Trial%20%7C%20Local%20Excel%20(.xlsx)-emerald.svg)](#browser-trial-vs-full-excel-workbook-at-a-glance)
[![Pricing](https://img.shields.io/badge/Model-One--Time%20Purchase%20%C2%B7%20No%20SaaS-2251FF.svg)](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)
[![Status](https://img.shields.io/badge/Maintenance-Actively%20Updated-orange.svg)](#questions-feedback--ongoing-product-updates)

**Pricing a residential building job looks straightforward—until ten linked variables collide on a Sunday night.**

Small UK builders, sole traders, and domestic contractors rarely lose money because of poor workmanship on site. They lose it at the pricing desk before work starts—when an unpriced material waste allowance, an unrecovered skip, or a rough blended square-metre rate quietly erodes weeks of margin.

This **UK residential construction estimating Excel template** and **builders costing workbook** packages practical Quantity Surveyor (QS) commercial logic into a standard offline Microsoft Excel (`.xlsx`) file. Built for house extensions, loft conversions, refurbishments, and small new builds, it separates physical measurements from subcontractor rates, applies item-level waste rules, calculates your hard breakeven floor, and generates a clean, homeowner-ready quote schedule without monthly SaaS subscriptions.

> **Try the workflow:** [Open the interactive product trial](https://hyvoid.github.io/UK-residential-construction-estimating/) — Explore a representative UK residential estimating workflow in your browser. This browser trial demonstrates the problem-solving process; it does not include the full analysis capabilities, custom rate libraries, or client quote exports of the Excel workbook.
>
> **Use the Excel workbench:** [Get the Full 8-Tab Excel Workbook on Theseus Workshop](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README) — 100% local offline `.xlsx` file with custom regional rate libraries, 3-tier waste calculations, proportional preliminaries absorption, and 6-point audit checks.

---

## Browser Trial vs. Full Excel Workbook at a Glance

This repository covers one residential estimating product system with a **browser-based trial experience** (hosted on GitHub Pages) and one **Full Local Excel Workbook (`.xlsx`)**. The browser trial lets you walk through a simplified sample sequence online so you can see how the commercial logic behaves before deciding whether the offline Excel workbook fits your live tenders.

| Capability / Component | Browser Trial (GitHub Pages) | Full Excel Workbook (`.xlsx`) |
| :--- | :--- | :--- |
| **Best For** | Exploring a representative estimating workflow in 60 seconds | Pricing unlimited live extensions, loft conversions & refurb tenders |
| **Privacy & Offline Use** | Browser session only; no signup required | 100% local offline `.xlsx` file; commercial rates stay on your device |
| **Save & Reuse Work** | Temporary session; sample inputs only | Save per-project copies and reuse custom rate libraries indefinitely |
| **Core Calculation Engine** | Simplified representative web logic | Full 8-tab dynamic spill-array engine (`LET`, `XLOOKUP`, `FILTER`) |
| **Regional Trade & Subcontractor Rate Library (`03_Rate_Library`)** | Fixed sample rates | Editable multi-contractor library across Labour, Materials, Subcontract & Plant |
| **3-Tier Item Material Waste Engine** | Basic demonstration | Full precedence (*Manual Override* > *Master Item* > *Global Default*) |
| **Preliminaries & Provisional Sums (`05_Adjustments`)** | Simplified overview | Structured schedules for skips, scaffolding, welfare & client allowances |
| **Internal Commercial Waterfall (`06_Internal_Estimate`)** | Summary preview | Full Prime Cost, Breakeven Floor, OHP, Contingency & VAT breakdown |
| **Client-Safe Homeowner Quote (`07_Customer_Estimate`)** | Summary only | Print-ready, desensitized itemized PDF schedule reconciled to £0.01 |
| **6-Point Anti-Error Audit (`08_Checks`)** | — (Excel workbook only) | Flags unregistered codes, missing rates, duplicate keys & balance gaps |
| **Access & Commercial Terms** | Free browser walkthrough | One-time purchase (no monthly SaaS fees; 30-day money-back guarantee) |

- **Preview the process online:** [Launch the Interactive Browser Trial](https://hyvoid.github.io/UK-residential-construction-estimating/)
- **Download for live residential projects:** [View Screenshots, Walkthrough & Get the Full Excel Workbook](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)

---

## What It Helps You Track

Whether you are building a Bill of Quantities (BOQ), pricing a Schedule of Works, or preparing a fixed-price house extension quote, the Excel workbook connects every cost driver to an actionable commercial decision:

| Estimating Question / Pain Point | What the Workbook Handles | Decision or Output Supported |
| :--- | :--- | :--- |
| **How do different subcontractor quotes change my total price?** | Stores Labour, Materials, Subcontract, and Plant rates separately per contractor in `03_Rate_Library` and switches profiles from `01_Setup`. | Compare backup crews or regional rate cards across the entire tender in seconds without editing measurements. |
| **How much extra material will offcuts and breakage actually cost?** | Applies a 3-tier waste rule (*Manual Override* > *Master Item Baseline* > *Global Default*) to net takeoff quantities before pricing. | Prevents under-ordering high-waste items like diagonal tiles, facing brickwork, and cut timber. |
| **Where are skips, scaffolding, and site welfare recovered?** | Captures job-specific running costs in `05_Adjustments` and proportionally absorbs them into billable trade rates in `07_Customer_Estimate`. | Recovers fixed site preliminaries transparently internally without exposing them as easy-to-cut lines on the client quote. |
| **What is my true walk-away price during negotiation?** | Builds a structured commercial waterfall in `06_Internal_Estimate` separating Prime Cost (Direct + Prelims), OHP, Contingency, Provisional Sums, and VAT. | Establishes an exact pound-value breakeven floor so you never negotiate away your net return. |
| **How do I keep client allowances from distorting my markup?** | Isolates Provisional Sums (such as kitchens, sanitaryware, or bifold doors) from trade absorption multipliers. | Presents clear client allowances alongside fixed-price works while preserving accurate margin math. |
| **Did I leave an unpriced item or break a subtotal formula?** | Runs a continuous 6-point governance board in `08_Checks` validating code mapping, missing rates, duplicate keys, and trial balance tolerance ($\le £0.01$). | Catches silent pricing errors before a fixed-price tender is issued to a homeowner. |

*Scope note: The browser trial demonstrates a simplified subset of these calculations using sample data. All multi-contractor libraries, custom Schedule of Works takeoffs, desensitized PDF schedules, and automated audit checks run inside the full Excel workbook.*

---

## Quick Start Workflow

The workbook separates data entry from calculation formulas so you only work in clean input cells while lookups, waste adjustments, absorption math, and audit checks update automatically:

1. **Configure Job Rules & Active Subcontractor (`01_Setup`)**
   Select your active contractor pricing profile from the dropdown menu. Set your target **Overhead & Profit (OHP %)**, **Contingency %**, **Preliminaries mode**, **Global Default Waste %**, and **UK VAT rate**.
2. **Enter Drawing Measurements & Takeoff Quantities (`04_Project_Estimate`)**
   Paste your `Takeoff_Item_Code` and `Measured_Quantity` from your drawing takeoff notes. The engine pulls matching trade descriptions, Labour/Material/Subcontract/Plant unit rates, and item-specific waste factors automatically.
3. **Add Site Preliminaries & Client Provisional Sums (`05_Adjustments`)**
   Record job-specific running costs (scaffolding hire weeks, muck-away skips, temporary welfare, site supervision) alongside client allowances (kitchen units, sanitaryware, bifold doors).
4. **Verify Breakeven Margin, Audit & Print Client Quote (`06` to `08`)**
   Review your Prime Cost, hard breakeven floor, and net profit cushion in `06_Internal_Estimate`. Confirm all 6 automated audit checks pass in `08_Checks`, then export `07_Customer_Estimate` to PDF as a clean, client-safe itemized quote.

> **Trying the workflow first?** The [GitHub Pages Browser Trial](https://hyvoid.github.io/UK-residential-construction-estimating/) lets you preview a representative input-to-quote flow similar to Steps 1–3 using bounded sample inputs. Custom contractor rate cards (`03_Rate_Library`), full Schedule of Works expansion (`04_Project_Estimate`), desensitized client schedules (`07_Customer_Estimate`), and the 6-point audit board (`08_Checks`) require the Excel workbook.

---

## The Business Logic & Methodology

### The Industry Logic Behind Residential Construction Estimating (and 4 Costly Blind Spots)

> **Operational Principle:** Residential estimating is not a static list of prices—it is a single commercial model governed by cross-dependent physical, operational, and financial variables. Changing one site constraint (such as tight rear access, a brick specification upgrade, or a backup groundworks crew) ripples simultaneously through material volume, plant hire, preliminaries recovery, breakeven floor, VAT, and the client's line-item schedule.

Most tradespeople and small contractors understand the basics of pricing in theory. Yet manual spreadsheets consistently trigger four recurring blind spots:

#### 1. The "All-In Rate" Blind Spot (Bundled Cost Vectors)
- **What happens in practice:** A contractor applies a familiar lump rate—such as £95 per $\text{m}^2$ for brickwork or £1,800 per $\text{m}^2$ for an extension—directly against the measured area.
- **Why the common approach fails:** Every building task is driven by four independent cost vectors: **Labour, Materials, Subcontractors, and Plant Hire**. When a client switches to handmade facing bricks (+25% material cost) *and* narrow access requires a micro-dumper or manual barrowing (+plant and +labour time), a single blended rate hides the combined increase.
- **The consequence:** Cost overruns only appear once merchant invoices and plant hire statements arrive mid-build.
- **How this workbook addresses it:** Physical measurements stay separate from `03_Rate_Library`, where every item splits into Labour, Materials, Subcontract, and Plant—so swapping a supplier or crew updates every affected line without altering your measurements.

#### 2. The "Drawing vs. Delivery" Waste Blind Spot (Geometry vs. Financial Buffer)
- **What happens in practice:** An estimator measures $100\,\text{m}^2$ of cavity walling or diagonal floor tiling straight from architect drawings and relies on a flat 5% summary contingency at the bottom to absorb offcuts.
- **Why the common approach fails:** Material waste is physical geometry, not financial contingency. Cutting around window reveals, diagonal tile layouts, and standard timber lengths routinely require ordering 7% to 12% more material than the net drawing area. Because waste happens upstream, omitting it also distorts downstream OHP, Contingency, and VAT calculations.
- **The consequence:** As an illustrative example, on a £200,000 residential build, missing item-level waste allowances can easily leak £3,000–£6,000 out of net profit and trigger costly short-batch redelivery delays.
- **How this workbook addresses it:** Applies a 3-tier waste hierarchy (*Manual Job Override* > *Master Item Standard* > *Global Default*) to each line's measured quantity *before* multiplying by unit rates.

#### 3. The Markup vs. Margin & Breakeven Floor Blind Spot
- **What happens in practice:** A builder adds a 20% markup onto direct trade costs, assumes a 20% profit margin, and agrees to knock 5% off the total quote during homeowner negotiation.
- **Why the common approach fails:** Adding a 20% markup to £100,000 of costs produces £120,000 in revenue, which is a **16.67% gross margin** ($\frac{£20,000}{£120,000}$)—*before* covering site preliminaries, business overheads, and site risk. Conceding a 5% discount on £120,000 (£6,000) removes 30% of that gross cushion ($\frac{£6,000}{£20,000}$).
- **The consequence:** A modest-looking discount can wipe out a third of actual net return or push a job near breakeven.
- **How this workbook addresses it:** Separates **Prime Cost / Hard Breakeven Floor** ($\text{Direct Costs} + \text{Site Preliminaries}$) from Overhead & Profit, Contingency, Provisional Sums, and VAT inside `06_Internal_Estimate`, showing your exact walk-away floor before you negotiate.

#### 4. The "Exposed Preliminaries" Blind Spot (Internal Cost vs. Client Presentation)
- **What happens in practice:** Scaffolding (£4,800), muck-away skips (£1,440), temporary welfare (£1,250), and builder's profit are listed as separate visible lines at the bottom of the client quote.
- **Why the common approach fails:** Homeowners understand paying for foundations, steelwork, roofs, and plastering, but often challenge separate lines for portaloos, skips, and "builder's margin"—or ask to supply their own skips while expecting you to manage site logistics.
- **The consequence:** Fixed operating costs get negotiated down even though you still have to pay them to run the site safely.
- **How this workbook addresses it:** Keeps preliminaries 100% itemized internally (`05_Adjustments` & `06_Internal_Estimate`), while mathematically absorbing them proportionally across visible physical trade rates in `07_Customer_Estimate`—excluding Provisional Sums from distortion and reconciling both totals within £0.01.

---

### Why Understanding the Principles Is Easy — But Applying Them Yourself Breaks Down

Understanding those four rules takes a few minutes. Keeping all of them synchronized in a manual spreadsheet when a client revises drawings or a subcontractor drops out is where DIY files become fragile:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Multi-Vector Subcontractor Switching** | Re-typing labour, material, and plant figures across dozens of rows risks missed lines or broken `SUM` ranges. | Changing one contractor dropdown in `01_Setup` triggers composite-key `XLOOKUP` matching across all four cost vectors in `04_Project_Estimate`. |
| **Upstream Waste Compounding** | Applying one flat percentage at the bottom underfunds high-waste finishes while inflating low-waste trades and misstating procurement volumes. | Evaluates a 3-tier item waste multiplier (*Manual* > *Master* > *Global*) per row before direct costs, OHP, and VAT are aggregated. |
| **Preliminaries & OHP Absorption** | Manually spreading skips, scaffolding, and OHP across client unit rates introduces rounding drift and accidentally inflates Provisional Sums. | Dynamically computes the non-PS absorption multiplier in `07_Customer_Estimate` and verifies total reconciliation in `08_Checks`. |
| **Dynamic Schedule of Works Expansion** | Inserting or pasting extra work rows mid-sheet often drops rows outside fixed `SUM` ranges or breaks section subtotals. | Uses modern Excel dynamic spill arrays (`LET`, `FILTER`, `UNIQUE`, `HSTACK`) so calculations and trade rollups expand automatically. |
| **Silent Data & Rate Errors** | A blank unit rate, typo in an item code, or duplicate master key goes unnoticed inside a large fixed-price tender. | Runs 6 automated boolean and variance audits in `08_Checks` flagging unmapped codes, zero rates, duplicates, and trial-balance mismatches. |

---

### Everyday DIY Spreadsheets vs. This Workbook

A well-built custom spreadsheet can handle simple lump-sum quotes, and no template removes the need for accurate site measurement or sound trade judgement. Where this workbook adds consistent structure is across recurring pre-contract tasks:

| Real-World Challenge | Common DIY Spreadsheet Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Preparing a client-safe quote** | Using "Save As" and manually deleting private cost, day-rate, and margin columns—risking accidental leaks or mismatched totals. | Generates a dedicated `07_Customer_Estimate` tab with all internal cost vectors and margin percentages hidden, reconciled to `06_Internal_Estimate` within £0.01. |
| **Testing a backup crew before tendering** | Duplicating tabs and hand-editing individual trade rates to see how a 10%–15% rate change affects profit. | Switches the active profile in `01_Setup` to re-price the entire job instantly against stored subcontractor cards in `03_Rate_Library`. |
| **Reviewing risk before signing a fixed price** | Checking only the final total without seeing how much margin remains after skips, scaffolding, and client allowances. | Presents a transparent commercial waterfall in `06_Internal_Estimate` isolating Prime Cost (breakeven), OHP, Contingency, and Provisional Sums. |
| **Maintaining a reusable trade catalogue** | Copying last year's job file and manually overwriting old quantities, which carries over outdated rates or leftover rows. | Keeps reusable WBS codes (`02_Item_Master`) and regional rates (`03_Rate_Library`) cleanly separated from job-specific takeoffs (`04_Project_Estimate`). |

---

## Who This Workbook Is Built For & Supported Scenarios

Designed for practical UK residential operators who need consistent commercial clarity without maintaining enterprise estimating software:

- **Small & Domestic UK Builders:** Hands-on business owners pricing £50k–£500k residential extensions, conversions, and renovations who want to verify profit before signing homeowner contracts (such as JCT Homeowner contracts).
- **Sole Traders Stepping Into Main Contracting:** Bricklayers, carpenters, and plumbers transitioning to full turnkey jobs who want a structured Schedule of Works workflow so indirect site costs are not overlooked.
- **Extension & Loft Conversion Contractors:** Teams quoting single-storey rear extensions, double-storey wrap-arounds, and dormer lofts who need fast, repeatable labour and material breakdowns.
- **Junior Quantity Surveyors & Freelance Estimators:** Practitioners managing multiple regional subcontractor rate cards who want an auditable, offline BOQ workbook.
- **Self-Builders & Property Renovators:** Project owners building a grounded, bottom-up construction budget to sense-check builder tenders and identify missing provisional sums.

### 3 Everyday Scenarios Where It Pays Off
1. **Turning Sunday-Night Measuring Into a Clear Monday Quote:** Paste your measured foundations, cavity walls, flat warm roof, and plasterboarding into `04_Project_Estimate` and export a clean, itemized PDF quote from `07_Customer_Estimate`.
2. **Pricing a Backup Groundworks Crew Before Committing:** Your preferred groundworks crew is booked out and the backup crew's rates are 15% higher. Switch the contractor dropdown in `01_Setup` to see the exact impact on your tender price and net profit before submitting your quote.
3. **Making a Disciplined Go / No-Go Call:** Before tying up your team on a 16-week refurbishment during peak season, check `06_Internal_Estimate` to confirm your breakeven floor and cash cushion after skips, scaffolding, and contingency.

*Supported Scope & Limitations:* Purpose-built for UK domestic construction, residential extensions, loft conversions, refurbishments, and small new-build homes in Microsoft Excel (Excel 365 / Excel 2021+ supporting `LET`, `XLOOKUP`, `FILTER`, `HSTACK`). It is **not** designed for multi-million-pound civil infrastructure contracts, multi-user cloud ERPs, or automated 3D BIM / CAD polygon takeoff.

---

## Technical Details

<details>
<summary>Expand for Workbook Architecture, Browser Trial Scope, Illustrative Case Study, Worked Hertfordshire Extension Example, Formula Reference & Validation Rules</summary>

### Workbook Architecture (8-Tab One-Way Data Flow)

The Excel workbook operates across four functional layers and eight worksheets. Data flows strictly in one direction ($\text{Configuration} \rightarrow \text{Master Data} \rightarrow \text{Calculation} \rightarrow \text{Output}$), eliminating circular references and preserving auditability:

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

#### Browser Trial Implementation Scope
The GitHub Pages trial (`https://hyvoid.github.io/UK-residential-construction-estimating/`) is a lightweight, client-side web demonstration designed solely to illustrate the problem-solving sequence using representative sample data. It intentionally omits editable multi-contractor rate tables, custom WBS expansion, 3-tier item waste overrides, desensitized itemized PDF schedules, and the 6-point Excel audit layer.

---

### Illustrative Case Study: How Two Unlinked Factors Eroded 12.6% Margin

Consider an illustrative £260,000 double-storey extension where a small contractor applies a flat 15% markup onto a single blended square-metre brickwork rate carried over from a prior job. Narrow rear access requires small-dumper hire, and handmade facing bricks generate 10% cutting waste instead of 5%. Because all cost drivers sit inside one bundled cell, £4,200 in extra brick wastage and £3,800 in extra plant hire go unbilled. The quote wins the job—but after five months on site, the contractor finishes with a 3.4% net return instead of the planned 16%.

Below are the three core mechanisms built into the Excel engine to expose these cross-factor dependencies:

#### Mechanism 1: Unbundled Multi-Vector Subcontractor Rate Matching
- **Failure Mode:** Applying a historical blended rate of £85.00/$\text{m}^2$ to $140\,\text{m}^2$ of masonry when handmade water-struck facing bricks (£1,150 per 1,000 bricks) and manual hod-carrying push actual direct cost to £110.00/$\text{m}^2$ (£62.00 material + £48.00 labour)—creating a £3,500 shortfall on a single trade line (£15,400 actual vs. £11,900 quoted).
- **Engine Mechanism:** Unbundles direct costs into four vectors (Labour, Material, Subcontract, Plant) matched via composite key (`Contractor|ItemCode`):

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
- **Failure Mode:** Measuring $100\,\text{m}^2$ of diagonal floor tiling (12% cutting waste) and $80\,\text{m}^2$ of facing brickwork (8% cutting waste) from CAD drawings while relying on a flat 5% summary contingency—causing under-orders of $7\,\text{m}^2$ of tiles and $6.4\,\text{m}^2$ of bricks, short-batch delivery fees, and site downtime.
- **Engine Mechanism:** Calculates procurement volume prior to unit pricing using tiered precedence ($\text{Manual Override \%} > \text{Master Item Baseline \%} > \text{Global Default \%}$):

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
- **Failure Mode:** Listing scaffolding (£6,500), temporary welfare (£1,800), and site supervision (£9,000) as separate lines on the client tender, prompting the client to request £8,300 be removed—cutting directly into net margin because site running costs remain fixed.
- **Engine Mechanism:** Tracks preliminaries internally in `05_Adjustments` and `06_Internal_Estimate`, then distributes them proportionally across billable physical work items in `07_Customer_Estimate` while keeping Provisional Sums undistorted:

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
\mathbf{\text{Prime Cost (Breakeven Floor)}} &= £119,940.00 \\
\text{Overhead \& Profit (15.0\% on Prime)} &= £17,991.00 \\
\text{Contingency (5.0\% on Prime)} &= £5,997.00 \\
\text{Provisional Sums} &= £20,000.00 \\
\hline
\mathbf{\text{Gross Internal Contract Sum (Net of VAT)}} &= \mathbf{£163,928.00} \\
\text{Commercial Cushion (OHP + Contingency)} &= £23,988.00 \quad \left(\frac{£23,988}{£143,928} = \mathbf{16.67\%}\text{ excl. Provisional Sums}\right)
\end{aligned}$$

#### 4. Client-Facing Translation (`07_Customer_Estimate`)
- **Proportional Absorption Multiplier:**
  $$\text{Markup Factor} = \frac{£163,928 - £20,000}{£112,450} = 1.27993$$
- **Client Line Rate:** The homeowner sees `MAS-001` priced at $£95.00 \times 1.27993 = \mathbf{£121.59/\text{m}^2}$, yielding a line total of £8,929.57.
- **Commercial Outcome:** The builder tenders at **£163,928.00 + VAT (£196,713.60 gross)** with zero exposed preliminary lines and a clearly tracked £23,988 commercial cushion (OHP + Contingency).

---

### Formula Reference

<details>
<summary>01_Setup: Dynamic Contractor Indexing</summary>

```excel
=SORT(UNIQUE(FILTER('03_Rate_Library'!A4:A500, '03_Rate_Library'!A4:A500<>"")))
```
*Purpose:* Extracts a sorted, unique vector of active contractors from the rate matrix to populate cell `$C$5` data validation dynamically.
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
*Purpose:* Executes a horizontal 5-column spill (Q through U) multiplying net quantities by four-way cost vectors and composite rates simultaneously.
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
*Purpose:* Groups all project direct expenses by construction work section dynamically without requiring preset summary rows.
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
*Purpose:* Performs strict trial balance verification between customer-facing tenders and internal bottom-line totals.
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

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical contractor use and user feedback. If you use the workbook or explore the browser trial, you can ask questions, suggest UK trade additions, report calculation issues, or follow updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions) *(measurements, Schedule of Works, subcontractor rates, prelims, quotes)*
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the UK residential estimating issue form](https://github.com/HyVoid/UK-residential-construction-estimating/issues/new?template=bug-report.yml)
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy reminder: Share anonymized or sample figures only (such as work section, unit, rate input, and expected vs. actual output). Do not upload real homeowner names, property addresses, private subcontractor quotes, or live tender documents.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [UK Residential Construction Estimating Workbook](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com/?utm_source=github&utm_medium=GitHub%20README)

### Companion Tools

These related workbooks cover adjacent stages of residential construction management, contractor profitability, and property planning:

- **[Monthly Construction CVR & Site Accruals Tracker (Free / $0+ PWYW)](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=upsell_estimating_readme)** — Stage 2 on-site companion: uses your winning estimate baseline to track actual monthly profit, unbilled site accruals, variation risk, and Estimate at Completion (EAC).
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — Identifies which contractor projects and clients are truly profitable once all actual labour, material, and overhead costs are recorded.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecasts weekly and monthly cash liquidity across active construction projects, stage payments, and supplier terms.
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** — Determines maximum viable land acquisition cost across comparables, build budgets, and profit-on-cost targets.
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Estimates finished property value across multiple valuation methods with tax and CapEx modeling.

---

## License

The repository documentation, browser trial source code, and supporting repository files are licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

The full offline `.xlsx` Excel workbook distributed via [Theseus Workshop](https://theseusworkshop.com/l/arnghy?utm_source=github&utm_medium=GitHub%20README) is a separate commercial deliverable governed by its purchase license terms.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your project planning clearer, smoother, and more rewarding.
