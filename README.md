# ESG-NEXUS

ESG performance analysis and a 5-page Power BI dashboard covering 12 companies over 2022-2024 (36 company-year records, 16 ESG metrics). The notebook cleans and audits the raw ESG data, engineers derived metrics, and exports a Power BI-ready dataset; the Power BI project visualises the results.

## Why this project?

ESG (Environmental, Social and Governance) data is rarely analysis-ready. In this dataset alone, missing values were hidden as `?` characters, percentages were stored as text (`"45%"`), emissions figures carried commas and units (`"1,250 t"`), one company's 2022 revenue was entered as 0, and several records broke basic consistency rules (for example, an ethics score above the 0-10 scale). Any dashboard built directly on data like this would quietly show wrong numbers.

ESG-NEXUS tackles that problem end to end:

- **It makes messy ESG data trustworthy.** Every cleaning decision is explicit and reproducible, instead of a one-off manual fix in a spreadsheet.
- **It shows where the data itself is suspect.** A rule-based audit flag (Green / Amber / Red) marks records that need checking before anyone acts on them.
- **It turns raw disclosures into comparable metrics.** Carbon intensity, revenue per employee, gender diversity score, composite ESG score and year-on-year changes let companies of very different sizes be compared fairly.
- **It separates preparation from presentation.** Python does the cleaning and feature engineering; Power BI does the storytelling, so either layer can be changed without breaking the other.

## How it helps

- **Analysts and sustainability teams** can see, per company and year, which ESG metrics are improving, which are slipping, and which figures should not be trusted yet.
- **Decision-makers** get a 5-page dashboard instead of 36 rows of raw disclosures, with audit flags drawing attention to the records that need a second look.
- **Anyone learning data analytics** can follow a complete, realistic pipeline: load, inspect, clean, validate, engineer features, analyse, export, visualise.

## Highlights

- 12 companies x 3 years (2022-2024) = 36 records, 16 ESG metrics across environmental, social and governance dimensions
- Full data-quality audit: missing values, invalid entries, outliers and consistency checks, summarised in a Green / Amber / Red flag per record
- Derived metrics: carbon intensity (tCO2e per $M revenue), revenue per employee, gender diversity score, composite ESG score (average of E, S and G scores), employee growth rate and year-on-year ESG score change
- Sector and year-on-year analysis, correlation analysis and visualisations in the notebook
- Cleaned, Power BI-ready Excel export (`ESG_Cleaned_Data.xlsx`) produced by the notebook
- 5-page Power BI dashboard (`ESG_NEXUS.pbip`)

## Findings

From the notebook's cleaned data (36 records):

| Metric | Mean | Range |
| --- | --- | --- |
| Carbon emissions (tCO2e) | 10,458 | 2,100-42,500 |
| Energy usage (MWh) | 18,889 | 3,100-68,000 |
| Renewable energy share | 17.4% | 5-38% |
| Water usage (ML) | 6,861 | 1,200-18,500 |
| Waste recycled | 42.1% | 25-68% |
| Employee count | 9,917 | 2,000-25,000 |
| Women in workforce | 31.1% | 18-48% |
| Board diversity | 28.6% | 12-45% |
| Ethics score (0-10) | 7.0 | 4.5-9.5 |
| Revenue ($M) | 1,250 | 180-4,200 |

Key observations:

- **Renewable energy is rising.** The average renewable share increased from about 14.3% to about 19.8% across the period, the clearest positive trend in the data.
- **Data quality needed real work.** 4.5% of all values were missing before cleaning (Renewable % and Ethics Score 11.1% each; Water Usage and Waste Recycled 5.6% each), on top of invalid entries such as a revenue of 0 and an ethics score of 12.5 on a 0-10 scale.
- **Scale dominates raw emissions.** Emissions range from 2,100 to 42,500 tCO2e, which is why carbon intensity (emissions per $M of revenue) is used for fair cross-company comparison instead of raw totals.
- **Diversity is uneven.** Women in the workforce range from 18% to 48% and board diversity from 12% to 45%, so averages hide large company-to-company differences.
- **Some records should be treated with caution.** The audit flag combines missing values, invalid entries, outlier counts (IQR method) and consistency violations, so Red/Amber records can be excluded or verified before drawing conclusions.

## How the notebook works

`ESG.ipynb` runs in stages:

1. **Load and inspect** - read `ESG_Data_Raw.xlsx` (36 rows x 19 columns), check shape, types, missing values and summary statistics.
2. **Clean** - replace `?` with NaN, strip `%`, commas and unit suffixes, convert text columns to numeric, trim company/sector names and standardise sector capitalisation, remove duplicates.
3. **Handle missing and invalid values** - median imputation for numeric columns; values outside valid ranges (for example ethics score > 10, percentages > 100, revenue = 0) are set to NaN and imputed.
4. **Audit** - count missing/invalid values and IQR outliers per record, apply consistency checks (renewable share cannot exceed 100, board diversity cannot exceed 100, ethics score must be within 0-10, revenue must be positive), and assign a Green / Amber / Red audit flag.
5. **Engineer features** - carbon intensity, revenue per employee, gender diversity score, composite ESG score, employee growth rate and year-on-year ESG change.
6. **Analyse** - sector comparisons, year-on-year trends, correlations and charts.
7. **Export** - write the cleaned dataset to `ESG_Cleaned_Data.xlsx` for Power BI.

## Repository structure

```
ESG-NEXUS/
├── ESG.ipynb            # Cleaning, audit, feature engineering, analysis and export
├── ESG_NEXUS.pbip       # Power BI project file (5-page dashboard)
├── requirements.txt     # Python dependencies for the notebook
└── README.md
```

Note: `ESG_NEXUS.pbip` is the Power BI project entry point and references an `ESG_NEXUS.Report` folder, as in the Power BI project format. Keep that folder alongside the `.pbip` file when opening the project in Power BI Desktop.

## Running it

```bash
git clone https://github.com/tanuj0803/ESG-NEXUS.git
cd ESG-NEXUS
pip install -r requirements.txt
```

Then open `ESG.ipynb` in Jupyter and run the cells in order. The notebook expects the raw workbook `ESG_Data_Raw.xlsx` in the working directory and writes `ESG_Cleaned_Data.xlsx`, which feeds the Power BI dashboard. Open `ESG_NEXUS.pbip` in Power BI Desktop to view the 5-page dashboard.

## Tech stack

- Python, pandas, openpyxl (Excel read/write)
- Jupyter Notebook
- Microsoft Power BI (project format, `.pbip`)

## Limitations

- Small dataset (12 companies, 3 years), so findings are indicative rather than statistically robust.
- Median imputation fills gaps but can mask genuine company differences; the audit flag shows which records were affected.
- The composite ESG score weights E, S and G equally, which is a simplification.

## Author

**Tanuj Chhillar** - BTech, Electronics & Communication Engineering (AI & ML specialisation), Bharati Vidyapeeth's College of Engineering (BVCOE), 2024-2027

- GitHub: [@tanuj0803](https://github.com/tanuj0803)
