# IT Client Performance Analysis

A group project exploring which clients drive revenue, how costs affect profitability and where an IT solutions integrator can improve its service. Three interactive Dash dashboards bring together client profiles, financial records and survey responses from 2021 to 2025.

**Technologies:** Python, pandas, NumPy, SciPy, Plotly, Dash, Dash Bootstrap Components, CSS

**Academic module:** Data Visualisation — Singapore Polytechnic (group project)

## Approach

- Clean the three source tables, check duplicate records and merge the data by client and year.
- Compare revenue contributions, service ratings and resource requirements across client segments using dumbbell, heatmap and ternary charts.
- Examine how hardware, software and manpower costs affect gross profit and margins.
- Track changes in service ratings and Net Promoter Score across clients and years.

## Findings

The merged dataset contains 402 annual records for 143 clients. In 2025, Info Tech and Healthcare accounted for 45.6% of total revenue.

| Service area | 2024 mean rating | 2025 mean rating |
| --- | ---: | ---: |
| Project delivery | 4.03 | 4.30 |
| Technical expertise | 3.84 | 4.08 |
| Presales and partnership | 3.96 | 3.98 |
| Post-sales support | 3.92 | 3.88 |

Project delivery improved the most, while post-sales support was the only area to decline. These averages cover available responses in each year. The mix of respondents changed between years.

## Repository structure

- [wrangling_notebook.ipynb](wrangling_notebook.ipynb) — data cleaning, merging and validation.
- [plotly_notebook.ipynb](plotly_notebook.ipynb) — individual charts, dashboard callbacks and the combined storyboard.
- [ca2_merged_cleaned.csv](ca2_merged_cleaned.csv) — prepared dashboard input.
- [assets/](assets/) — dashboard styles, logo and fonts.
- [DAVI CA2 Slides.pptx](DAVI%20CA2%20Slides.pptx) — analysis and recommendations.

## Getting started

```bash
python -m pip install jupyter pandas numpy scipy openpyxl plotly dash dash-bootstrap-components
jupyter notebook plotly_notebook.ipynb
```

Run the chart notebook from the repository root with the CSV and `assets/` beside it. Run the cells in order and open the local storyboard URL printed by the final dashboard cell.

The prepared CSV lets you skip the wrangling step. To recreate it, place the original Excel files (`Client Profiles.xlsx`, `Revenue and COGS.xlsx` and `survey.xlsx`) in `datasets/`, run the wrangling notebook and copy the resulting CSV to the repository root. The source workbooks are not included.
