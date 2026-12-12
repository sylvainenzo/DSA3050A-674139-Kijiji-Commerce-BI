# Kijiji Commerce — Management BI Report

**DSA 3050A Business Intelligence & Data Visualization — End-Semester Practical Examination**
**Student:** Sylvain Enzo Biket_Nkot · **Reg. No.:** 674139 · USIU-Africa
**Repository:** https://github.com/sylvainenzo/DSA3050A-674139-Kijiji-Commerce-BI

> **Data notice:** Kijiji Commerce is a *fictional* Kenyan omnichannel retailer. All records are **synthetic teaching data** and describe no real customers, transactions or company.

---

## 1. Scenario and aims
Kijiji Commerce runs 12 stores (retail outlets and online-fulfilment hubs) in four regions and sells through four channels: In-store, Web, Mobile App and Marketplace. Management had four concerns: uneven store performance, fluctuating profit margins, rising returns, and uncertainty about whether monthly revenue targets were being met. A previous management report overstated performance because cancelled orders and returned merchandise were handled inconsistently.

This project builds a trustworthy, refreshable Power BI solution that:
1. Cleans the raw files in Power Query without changing the source CSVs.
2. Models the data as a star schema with a proper calendar.
3. Calculates every KPI as a DAX measure that counts **Completed orders only** and subtracts returns **exactly once**.
4. Keeps revenue targets at their true **store-month** grain.
5. Presents the results on four interactive management pages, with quantified insights and recommendations.

## 2. Tools and environment
| Item | Detail |
|---|---|
| BI tool | Power BI Desktop (64-bit, Windows) |
| Version control | Git + GitHub (CLI via PowerShell) |
| OS | Windows 11 |
| Licence | None required. Local PBIX only; no Power BI Service publication |

## 3. Repository structure
```
DSA3050A-674139-Kijiji-Commerce-BI/
├── README.md
├── .gitignore
├── data/raw/                       7 untouched CSVs + DATA_DICTIONARY_AND_RULES.txt
├── powerbi/
│   ├── Kijiji_Commerce_Management_Report.pbix
│   └── kijiji_theme.json           report colour theme
├── docs/
│   ├── data_profile.md             source inventory and profiling
│   ├── data_quality_log.md         issues → Power Query method → result
│   ├── model_design.md             facts, dimensions, relationships, grain safety
│   ├── dax_measures.md             full DAX catalogue
│   ├── validation_tests.md         hand-calculated spot checks vs PBIX
│   └── executive_summary.pdf       2-page management summary
└── screenshots/
    ├── PowerQuery_before_after.png
    ├── model_view.png
    ├── page_01_executive.png
    ├── page_02_sales_customers.png
    ├── page_03_returns_profit.png
    ├── page_04_targets.png
    └── validation_test1..4_*.png   PBIX evidence for the spot checks
```

## 4. Dataset inventory
| File | Rows | Grain | Key |
|---|---|---|---|
| orders.csv | 12,000 | one order | OrderID |
| order_lines.csv | 36,073 | one order line | LineID |
| products.csv | 120 | one product | ProductID |
| customers.csv | 2,200 | one customer | CustomerID |
| stores.csv | 12 | one store | StoreID |
| returns.csv | 2,353 | one return event | ReturnID (→ LineID) |
| monthly_targets.csv | 288 | one store-month | TargetID (StoreID + MonthStart) |
| DATA_DICTIONARY_AND_RULES.txt | – | business rules | – |

Order dates run from 01-Jan-2024 to 31-Dec-2025. Currency is Kenyan shillings (KES). Full profile: [docs/data_profile.md](docs/data_profile.md).

## 5. How to open and refresh
1. Clone or download this repository.
2. Open `powerbi/Kijiji_Commerce_Management_Report.pbix` in Power BI Desktop.
3. Go to **Home → Transform data → Edit parameters** and set `SourceFolder` to the full local path of the `data/raw/` folder, **ending with a backslash**, e.g.
   `C:\Users\<you>\DSA3050A-674139-Kijiji-Commerce-BI\data\raw\`
4. Click **Home → Refresh**. All tables reload from the raw CSVs.
5. Open the hidden **QA** page (right-click the page tabs → Unhide). All 16 `DQ_Checks` tests should show **PASS**.

## 6. Data preparation (Power Query)
Raw CSVs are loaded untouched into `Raw_*` staging queries (all text, not loaded to the model). Cleaned queries reference them. The main transformations:

| Issue found | Records | Fix |
|---|---|---|
| Mixed order-date formats (`yyyy-mm-dd` and `dd/mm/yyyy`) | 292 orders | split and rebuilt with `#date()`; original kept in `OrderDate_Raw` |
| Channel text with spaces/lower case (`" mobile app "`) | 226 orders | trim + lower + mapping → 4 standard values |
| Category text with spaces/lower case (`" home "`) | 3 products / 834 lines | trim + Proper case → 4 categories |
| Blank DiscountPct | 539 lines | replaced with 0, flagged in `DiscountWasBlank` |
| All columns imported as text; UTF-8 BOM | all files | explicit types; Encoding 65001 |
| Returns at a different grain from order lines | 2,353 returns | grouped per LineID before merging (no line duplication) |
| Cancelled orders | 436 orders | kept and flagged; excluded inside every sales measure |

No rows were deleted. Every anomaly is flagged, not removed. Details and evidence: [docs/data_quality_log.md](docs/data_quality_log.md), `screenshots/PowerQuery_before_after.png`.

## 7. Data model
Star schema with three fact tables and five dimensions. All relationships are one-to-many with single-direction filtering. There is no fact-to-fact relationship and no bidirectional filter.

```
                 DimProduct    DimCustomer    DimChannel
                      \            |            /
                       ▼           ▼           ▼
   DimDate ──(OrderDate)──►  FactSales  ◄──── DimStore
      │                                         │
      ├──(OrderDate, active)────► FactReturns ◄─┤   (also filtered by DimProduct,
      ├┄┄(ReturnDate, inactive)┄┄►              │    DimCustomer, DimChannel)
      │                                         │
      └──(MonthStart)──────────► FactTargets ◄──┘
```

| Table | Type | Grain | Rows |
|---|---|---|---|
| FactSales | Fact | order line | 36,073 |
| FactReturns | Fact | return event | 2,353 |
| FactTargets | Fact | store-month | 288 |
| DimDate | Dimension (DAX calendar) | day, 01-Jan-2024 → 31-Jan-2026 | 762 |
| DimStore / DimProduct / DimCustomer / DimChannel | Dimensions | one row per member | 12 / 120 / 2,200 / 4 |

**Order date drives all revenue, profit and target comparisons.** The inactive ReturnDate relationship is used only by the measure `Returns Value (Return Date)` to show return-event timing.

Grain safety:
- Returns are grouped per order line before the merge.
- Orders are counted with `DISTINCTCOUNT(OrderID)`.
- Targets are never joined to order lines. The model total of KES 1,588,090,278 equals the raw file total.

Full design: [docs/model_design.md](docs/model_design.md).

## 8. Metric definitions (Completed orders only)
| Metric | Definition |
|---|---|
| Gross Sales | Σ Quantity × UnitPriceKES |
| Discount Amount | Gross Sales − Net Sales Before Returns |
| Net Sales Before Returns | Σ Quantity × UnitPriceKES × (1 − DiscountPct/100); blank discount = 0 |
| Returns Value | Σ ReturnedQty × UnitPriceKES × (1 − DiscountPct/100) |
| Net Revenue | Net Sales Before Returns − Returns Value (shipping excluded) |
| COGS | Σ (Quantity − ReturnedQty) × UnitCostKES |
| Gross Profit | Net Revenue − COGS |
| Gross Margin % | Gross Profit ÷ Net Revenue |
| Completed Orders | distinct count of OrderID |
| Average Order Value | Net Revenue ÷ Completed Orders |
| Return Rate % | returned units ÷ units sold (units-based; see dax_measures.md) |
| Revenue Target | Σ store-month targets |
| Target Attainment % | Net Revenue ÷ Revenue Target (blank under channel/product/customer filters, which the target grain does not support) |
| Target Variance | Net Revenue − Revenue Target |

Exact DAX code: [docs/dax_measures.md](docs/dax_measures.md). Hand-checked results: [docs/validation_tests.md](docs/validation_tests.md).

## 9. Report page guide
| Page | Purpose | Main visuals |
|---|---|---|
| 1. Executive Overview | headline performance | KPI cards (Net Revenue, Gross Profit, Gross Margin %, Completed Orders, Target Attainment %, Revenue Overstatement); monthly net revenue vs target; revenue by channel and by region |
| 2. Sales & Customers | what sells and to whom | revenue vs profit by category; brand; store comparison (with store tooltip); customer segment; acquisition channel; top-10 and bottom-10 products |
| 3. Returns & Profitability | the cost of returns and weak margins | Returns Value and Return Rate cards; returns by reason; gross margin by category; product margin vs return-rate scatter; waterfall from gross sales to gross profit; returns by return date |
| 4. Target Monitoring | are stores hitting targets | net revenue vs target by month; store × month attainment matrix; target variance by store; store scorecard; store-months below target; recommendations |
| Store Detail (drill-through) | one-store view | right-click any store → Drill through |
| Store Tooltip | hover summary | appears when hovering over store bars |
| QA (hidden) | evidence | DQ_Checks table; target-row check (1 row per store-month) |

Slicers on every main page are synced: **Year**, **Sales Channel** and **Store Type**. A page navigator at the top of each page links the four main pages and the Store Detail page.

## 10. Main findings
| Area | Finding |
|---|---|
| Revenue | Net revenue KES 820.37 M (2024: 406.80 M → 2025: 413.56 M, +1.7%). In-store is the largest channel (KES 286.07 M, 34.9%) |
| Report integrity | Counting all statuses and ignoring returns gives KES 893.61 M, overstating revenue by **KES 73.24 M (8.9%)** |
| Profitability | Gross margin 27.94%. Electronics is lowest (24.0%) vs Office (30.5%). Four SKUs (P089, P047, P008, P076) earn under 9.1% |
| Returns | KES 40.90 M returned; unit return rate 4.71% (rising from 4.62% in 2024 to 4.79% in 2025). Wrong item, Late delivery and Damaged = 78% of return value |
| Targets | Attainment only 51.66%. 268 of 288 store-months below target. Central Hub 1 (S04) is lowest at 48.4% (−KES 71.5 M) |

Recommendations and full discussion: [docs/executive_summary.pdf](docs/executive_summary.pdf).

## 11. Known limitations
1. The data are synthetic; findings illustrate the method, not a real business.
2. 118 slash-format order dates are ambiguous (day ≤ 12). They are parsed as dd/mm because 174 slash dates have a first part above 12 and none has a middle part above 12.
3. Targets appear systematically about 2× actual revenue, so attainment levels are best read in relative terms (store vs store, month vs month).
4. Target Attainment % is blank when a channel, product or customer filter is applied, because targets exist only per store-month.
5. 66 returns are dated January 2026. On the order-date timeline they belong to 2025 sales; they appear in 2026 only on the return-date visual.
6. Dashboard patterns show association, not causation.

## 12. Authorship and AI-assistance disclosure
I built the Power BI report and made the screenshots and Git commits myself. **AI assistance (Claude, by Anthropic)** was used to:
- profile the raw CSVs and pre-compute reference totals for validation
- draft the Power Query M and DAX code
- draft the documentation and executive summary text.

I ran, tested and adapted all code in Power BI Desktop, confirmed that every reported figure matches my PBIX, and can explain every Power Query step, relationship, measure and conclusion.
