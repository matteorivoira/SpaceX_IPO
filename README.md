# SpaceX IPO Valuation & Investment Analysis

## Project Overview

This portfolio project evaluates SpaceX's completed June 2026 IPO using the uploaded preliminary S-1 and annual financial statement files, refreshed with final terms from SpaceX investor relations, SEC filings, Nasdaq, and dated market data. It combines financial statement analysis, IPO deal review, valuation frameworks, segment analysis, scenario modeling, risk assessment, and an analyst-style investment conclusion.

The model deliberately separates disclosed facts, calculated outputs, market data, and analyst assumptions. Comparable-company fields that were not refreshed on a consistent as-of-date basis remain labeled **Manual input**.

## Key Takeaways

- 2025 revenue was **$18.674 billion** and filing Adjusted EBITDA was **$6.584 billion**.
- 2025 capital expenditures were **$20.906 billion**, producing free cash flow of **$(14.121) billion**.
- Connectivity was the largest disclosed 2025 revenue and profit contributor.
- SpaceX priced at **$135.00 per share** and issued **638,888,888 shares** after full exercise of the overallotment option.
- The post-greenshoe share count implies approximately **$1.776 trillion** of IPO equity value.
- SPCX opened at **$150.00**, closed its first day at **$160.95**, and closed June 17, 2026 at **$191.82**.
- The June 17 price implied approximately **$2.524 trillion** of equity value and a gain of **42.1%** from the IPO price.
- Illustrative valuation scenarios are driven by clearly labeled analyst assumptions.
- Final analyst view: **Overvalued** based on the disclosed financial base and stated scenario framework.

## Tools Used

- Excel financial modeling
- Python
- Pandas
- Pillow
- ReportLab
- Financial statement analysis
- IPO valuation
- Comparable company analysis
- Sum-of-the-parts valuation
- Scenario analysis

## Files Included

- `SpaceX_IPO_Valuation_Analysis.xlsx` - Formula-driven Excel workbook with dashboard, financials, ratios, IPO terms, segments, comps, valuation, scenarios, risks, assumptions, checks, and sources.
- `SpaceX_IPO_Valuation_Report.pdf` - Eight-page analyst-style IPO report.
- `charts/` - Presentation-ready chart exports used in the report.
- `source_files/` - Copies of the uploaded source documents used for the analysis.

## Workbook Structure

1. Dashboard
2. IPO Terms
3. Financials
4. Ratios
5. Segments
6. Comps
7. Valuation
8. Scenario Analysis
9. Risks
10. Assumptions
11. Checks
12. Sources

## Methodology

The project applies three valuation frameworks:

- Revenue multiple valuation
- EV / Adjusted EBITDA valuation
- Sum-of-the-parts valuation across Space, Connectivity, and AI

Because current comparable-company market data was not included in the uploaded files, the comps sheet is structured for manual input. Valuation multiples are explicit, editable analyst assumptions and should not be interpreted as sourced market observations.

## Data Quality and Limitations

- Income statement and cash flow data cover 2023-2025 plus a trailing period ending around March 31, 2026.
- Balance sheet data cover 2024-2025.
- CSV values are stored in full U.S. dollars; the model presents financial statements in $ millions.
- The CSVs contain alternative metric definitions. Reported operating income and filing Adjusted EBITDA are kept separate from other CSV-derived lines.
- Final offer terms were refreshed from SpaceX investor relations, SEC filings, and Nasdaq.
- Market pricing is dated through the June 17, 2026 close and will become stale.
- The company closing release states approximately $85.7 billion of gross proceeds, while 638,888,888 shares multiplied by $135.00 equals $86.25 billion; both figures are disclosed rather than silently reconciled.
- Comparable-company market data remain manual inputs pending a consistent peer-data refresh.

## Skills Demonstrated

- IPO analysis
- Valuation modeling
- Financial statement analysis
- Comparable company framework design
- Scenario analysis
- Risk assessment
- Dashboard design
- Source traceability and model checks
- Investment research writing

## Disclaimer

“This project is for educational and portfolio purposes only. It is not investment advice. All analysis is based on publicly available or uploaded source documents and stated assumptions.”
