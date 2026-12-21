# Replication package

**The Shape of Things to Come: Macrofinancial Effects of Technology Adoption**
Denis Gorea and Daniel M. Rees (Bank for International Settlements)

This folder contains the data and code that produce every figure and table in the paper that comes from code. It is self-contained: no file outside this folder is read or written.

- `main.ipynb` lists the required Python packages, runs the analysis notebooks in order with [papermill](https://papermill.readthedocs.io), and copies the paper's figures and tables into `output/figures/` and `output/tables/`, named in the order in which they appear in the paper.
- `notebooks/extract_country_adoption_years_batch.ipynb` is the code that used a large language model (LLM) to date the adoption of each technology in each country. **It is included but not run**, because it needs a paid OpenAI API key. Both its input data and the data it produced are included in `data/`.

---

## Quick start

From this folder:

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
papermill main.ipynb main.ipynb    # or open main.ipynb in Jupyter / VS Code and run all cells
```

A full run takes 16–21 minutes on a 10-core Mac (the bootstraps use up to 8 parallel workers). The results are written to `output/`, and every notebook in `notebooks/` is saved with the output of the run.

---

## Data for reuse

The two datasets from this project most likely to be useful in other research are in `output/useful/`. They are included in the package, so they can be used without running any code; `main.ipynb` recreates them (Section 6).

| File | Content |
|---|---|
| `technology_shocks.csv` | The paper's adoption shock and invention shock, with the adoption and invention counts they are estimated from. One row per country-year: 18 countries, 1870–2020 (2,718 rows). |
| `country_adoption_long_v3_clean.csv` | The LLM-extracted country adoption years after cleaning, as used in the paper. One row per technology × country: 476,285 rows, 27,750 technologies, 18 countries. |

### `technology_shocks.csv`

| Column | Definition |
|---|---|
| `iso3`, `country` | ISO 3166 alpha-3 code and name of the country: the 18 advanced economies of the Jordà–Schularick–Taylor Macrohistory Database |
| `year` | Calendar year, 1870–2020 |
| `adoptions` | Number of technologies adopted in the country in that year: technologies whose best-estimate adoption year (`adoption_year` in the cleaned extract below) is that year |
| `adoption_residual` | Residual of the adoption equation, in technologies |
| `adoption_shock` | The adoption shock used in the paper: `adoption_residual` divided by its standard deviation (25.04 technologies), so that it has unit variance. Available for 2,140 country-years, 1874–2020 |
| `inventions` | Number of technologies in the GABRIEL corpus invented in the country in that year (24,704 in total) |
| `invention_residual` | Residual of the invention equation, in technologies |
| `invention_shock` | The invention shock used in the paper: `invention_residual` divided by its standard deviation (7.45 technologies). Available for 2,132 country-years, 1875–2020 |

Re-running the code reproduces the shocks up to numerical noise of about 10⁻⁷. The residuals and shocks are blank outside each equation's estimation sample: the first years of each country's series, which lack the lags the equation needs, and years with missing macroeconomic data.

Both equations are estimated by least squares on the 18 countries, with country and year fixed effects and a linear trend for each country. The macroeconomic data come from the Jordà–Schularick–Taylor database.

- **Adoption equation** (Appendix C of the paper). `adoptions` is regressed on:
  - three of its own lags;
  - lags 1–3 of real GDP growth, money (M2) growth and CPI inflation;
  - the first lag of the change in the investment-to-GDP ratio, of the short-term interest rate, and of the technology gap (the share of the technologies invented worldwide so far that the country has not yet adopted).
- **Invention equation** (Appendix B). `inventions` is regressed on five of its own lags and the same macroeconomic lags, without the technology gap.

The adoption shock is written by `adoption_shocks.ipynb`, together with the rest of its estimation panel, to `output/intermediate/shock_output/adoption_shocks.csv`. The invention shock is written by `invention_shocks.ipynb` to `output/intermediate/invention_shock_output/invention_shocks.csv`.

### `country_adoption_long_v3_clean.csv`

| Column | Definition |
|---|---|
| `technology` | Technology name, as in the GABRIEL corpus |
| `invention_year` | Year of invention (GABRIEL) |
| `frontier_adoption_year` | Year in which the technology came into wide use worldwide (GABRIEL); blank for 60,783 rows |
| `country` | Country name as spelled in the extraction (`UK`, `USA`) |
| `country_name` | Standard country name (`United Kingdom`, `United States`), as in the JST, GABRIEL and CHAT data |
| `iso3` | ISO 3166 alpha-3 country code |
| `adoption_year` | The LLM's best estimate of the year in which the technology came into common use in the country |
| `earliest_year`, `latest_year` | The range of plausible adoption years the LLM gave with its best estimate |
| `band_width` | `latest_year` minus `earliest_year`, in years |

The cleaning, in `validate_country_adoption_v3.ipynb`, keeps 476,285 of the 504,396 rows of the raw extract in `data/llm_extraction/`. It drops three kinds of row:
- rows missing any of the three adoption years;
- rows in which any of those years is before 1700, which can only be a two-digit year (`57` for 1957);
- rows whose range is wider than 100 years, which is treated as no answer.

Some adoption years lie after 2020 (up to 2052); the paper's country-year panel ends in 2020. The prompt is in `notebooks/extract_country_adoption_years_batch.ipynb` and is reproduced in Figure A.1 of the paper.

---

## Folder structure

```
replication/
├── README.md                 this file
├── main.ipynb                runs everything; lists the required packages
├── requirements.txt          Python packages, with versions
├── requirements-freeze.txt   every package in the tested environment, with versions
├── data/                     inputs only; never written to
│   ├── raw/                  public source datasets
│   ├── reference/            hand-coded reference files
│   └── llm_extraction/       the LLM-extracted country adoption years
├── notebooks/                the 14 notebooks
└── output/                   everything the code writes (regenerated by main.ipynb)
    ├── figures/              the paper's figures, in paper order
    ├── tables/               the paper's tables, in paper order (.csv and .tex)
    ├── exhibit_manifest.csv  each exhibit: caption, source file, notebook
    ├── useful/               datasets for reuse: the shocks and the cleaned adoption years
    └── intermediate/         every file the notebooks write, including the
                              intermediate data passed from one notebook to the next
```

---

## Data

All input files are in `data/`. The notebooks read them but never change them.

### Source datasets — `data/raw/`

| File | Source | Content | Read by |
|---|---|---|---|
| `technology_attribute_ratings.csv` | GABRIEL technology corpus: Asirvatham, Mokski and Shleifer (2026), "GPT as a Measurement Tool", NBER Working Paper 34834 | One row per technology: name, year and country of invention, global ("frontier") year of wide adoption, category, and 0–100 ratings of 22 attributes | LLM extraction, `build_crosswalk_from_raw`, `validate_country_adoption_v3`, `adoption_shocks` and all later notebooks, including `q1`–`q3` |
| `JSTdatasetR6.xlsx` | Jordà–Schularick–Taylor Macrohistory Database, Release 6 ([macrohistory.net](https://www.macrohistory.net/database/)); Jordà, Schularick and Taylor (2017), *NBER Macroeconomics Annual* 31; Jordà et al. (2019), *Quarterly Journal of Economics* 134 | Annual macro-financial panel, 18 advanced economies, 1870–2020 | LLM extraction (country names), `build_country_year_panel` |
| `BCLDatabase_online_v2.7.xlsx` | Bergeaud–Cette–Lecat Long-Term Productivity Database, v2.7 ([longtermproductivity.com](http://www.longtermproductivity.com/)); Bergeaud, Cette and Lecat (2016), *Review of Income and Wealth* 62 | GDP per capita, labour productivity, hours worked per capita and TFP, 1890 onward | `build_country_year_panel` |
| `Historical Factor Share Database.xlsx` | Bengtsson and Waldenström (2018), "Capital Shares and Income Inequality: Evidence from the Long Run", *Journal of Economic History* 78 | Gross and net capital shares of national income, 1875–2018 (sheet `Capital Shares Database`) | `tech_shocks_lp_adoption`, `adoption_shocks_own_other`, `invention_shocks`, both uniform-controls notebooks and `q1`–`q3` |
| `FinalCHAT_72909.csv` | CHAT dataset: Comin and Hobijn (2009), "The CHAT Dataset", NBER Working Paper 15319 | Diffusion of about 100 technologies across countries and years | `build_crosswalk_from_raw`, `validate_country_adoption_v3` |

### Reference files — `data/reference/`

| File | Content | Read by |
|---|---|---|
| `tech_chat_crosswalk.csv` | Hand-adjudicated matches between the 104 CHAT technology series and GABRIEL technologies | `build_crosswalk_from_raw` (benchmark for its rule-based crosswalk) |
| `chat_variable_definitions.csv` | CHAT codebook definitions of each series | `build_crosswalk_from_raw` (tested as an alternative matching key) |

### LLM-extracted adoption years — `data/llm_extraction/`

| File | Content | Produced by | Read by |
|---|---|---|---|
| `country_adoption_long_v3.csv` | 504,396 rows, one per technology × country (28,022 technologies × 18 countries). Columns: `technology`, `invention_year`, `frontier_adoption_year`, `country`, `adoption_year` (best estimate), `earliest_year` and `latest_year` (plausible range), `iso3`, `band_width` | `extract_country_adoption_years_batch.ipynb` (original run, model `gpt-5.6-sol`) | `validate_country_adoption_v3` |

The cleaned version used in the paper is in `output/useful/` (see [Data for reuse](#data-for-reuse)).

---

## The LLM extraction of country adoption years (not run by `main.ipynb`)

`notebooks/extract_country_adoption_years_batch.ipynb` restricts the GABRIEL corpus to the 28,022 technologies invented between 1800 and 2010. For each technology, it asks an OpenAI model (`gpt-5.6-sol`), through the GABRIEL package (`pip install openai-gabriel`, version 1.1.9), for the year the technology came into common use in each of the 18 JST countries, with an earliest and a latest plausible year. The prompt is the `INSTRUCTIONS` string in the notebook, reproduced as Figure A.1 of the paper. The extraction ran in 29 batches of up to 1,000 technologies.

- **Inputs:** `data/raw/technology_attribute_ratings.csv` and `data/raw/JSTdatasetR6.xlsx`.
- **Output:** `data/llm_extraction/country_adoption_long_v3.csv`. Every later step starts from this file.
- **Running it** needs the `openai-gabriel` package and an OpenAI API key in the environment variable `OPENAI_API_KEY` (the notebook prompts for it if it is not set; it is never saved). The notebook puts the cost of a full run at roughly US$1,000. The per-batch checkpoints of the original run are not included, so a new run would query the whole corpus again. LLM answers are not deterministic, so a new run will not reproduce the shipped file exactly.
- A new run writes to `output/llm_extraction/`, never to `data/llm_extraction/`. To use a new extraction in the analysis, replace `data/llm_extraction/country_adoption_long_v3.csv` with the new file.
- The notebook carries the printed output of the original run.

---

## Computational requirements

- **Software:** Python 3.11 or later and the packages in `requirements.txt` (listed with their use in the first section of `main.ipynb`). The package was tested end to end with Python 3.13.14 on macOS and exactly the pinned versions. `requirements-freeze.txt` lists the full tested environment. Most of the paper's notebooks were originally run with Python 3.14.5 and the same pinned versions; `adoption_shocks`, `invention_shocks_uniform_controls` and `adoption_shocks_uniform_controls` were last run with Python 3.13.14, numpy 2.5.2, pandas 3.0.5 and matplotlib 3.11.1.
- **Hardware:** any recent laptop. The bootstraps run in parallel on `min(8, number of cores)` workers. The results do not depend on the number of workers, because the bootstrap draws are made before the work is split.
- **Runtime:** 16–21 minutes with 8 workers, in two full runs on the same machine (the timings by notebook below are from the final run, which took 15.8 minutes); with fewer cores the bootstraps take proportionally longer.
- **Randomness:** every bootstrap and permutation is seeded (seed `20260824`), so reruns give the same numbers.
- **Fonts:** the figures ask for Palatino Linotype, the font of the paper's figures, and fall back to Book Antiqua, Palatino, URW Palladio L and DejaVu Serif (which comes with matplotlib), in that order. Mathematical symbols in axis labels (such as *h* and *β*) ask for Palatino Linotype only and are otherwise drawn in DejaVu Sans. On machines without Palatino Linotype the figures therefore look slightly different, and matplotlib may place a legend in a different corner of its panel. Fonts change only the look of the figures, never the numbers.
- **Disk:** about 60 MB of input data; a full run writes about 115 MB to `output/`.

---

## Description of the code

`main.ipynb` runs the thirteen analysis notebooks below in this order. Each runs with `notebooks/` as its working directory, reads from `data/` and `output/intermediate/`, and writes only to `output/intermediate/`.

| Step | Notebook | What it does | Paper exhibits | Minutes |
|---|---|---|---|---|
| 0 | `extract_country_adoption_years_batch` | LLM extraction of country adoption years (**not run**; see above) | Figure A.1 (prompt); the data behind every exhibit | — |
| 1 | `build_crosswalk_from_raw` | Matches CHAT technology series to GABRIEL technologies under an explicit rule | — (input to Figure A.4) | 0.5 |
| 2 | `validate_country_adoption_v3` | Cleans the LLM dates (476,285 of 504,396 rows kept) and validates them against the frontier dates and CHAT | Figures A.2, A.3, A.4 | 0.1 |
| 3 | `build_country_year_panel` | Collapses the dates to country-year adoption counts and merges them with JST and BCL | — (panel used by all below) | < 0.1 |
| 4 | `innovation_counts_and_adoption_lag` | Descriptive figures on invention, adoption and adoption lags | Figure 1 | < 0.1 |
| 5 | `adoption_shocks` | Estimates, validates and saves the adoption shock | Figures C.1, C.2; Tables C.1–C.5 | 0.1 |
| 6 | `tech_shocks_lp_adoption` | Local projections on the adoption shock, with country block bootstrap; robustness | Figures 3, 4, 5, E.1–E.4, F.1–F.6, F.10–F.15 | 6.5 |
| 7 | `adoption_shocks_own_other` | Splits adoption into own and foreign inventions; joint local projections | Figures 6, 7, 8, E.6 | 0.5 |
| 8 | `invention_shocks` | Estimates, validates and saves the invention shock; local projections | Figures 2, B.1, E.5; Tables B.1, B.2, B.3 | 0.6 |
| 9 | `invention_shocks_uniform_controls` | Invention shock with uniform macro controls (robustness) | — (estimates for Figure F.7) | 1.4 |
| 10 | `adoption_shocks_uniform_controls` | Adoption shocks with uniform macro controls (robustness) | Figures F.7, F.8, F.9 | 2.7 |
| 11 | `q1_attribute_weights` | Invention and adoption counts weighted by each of the 22 technology attributes (robustness) | Figures F.16, F.17 | 1.3 |
| 12 | `q2_adoption_invention` | Whether invention predicts adoption and vice versa; adoption shocks net of lagged inventions | Figures F.18, F.19, F.20 | 0.8 |
| 13 | `q3_capped_shocks` | Responses with each country's extreme shocks winsorized at its 5th and 95th percentiles (robustness) | Figures F.21–F.24 | 1.1 |

Dependencies: step 2 needs steps 1 and 0 (the shipped extraction); steps 3–4 need step 2; steps 5, 7–9 and 11–13 need step 3; step 6 needs step 5; step 10 needs steps 5 and 9. Steps 11–13 re-estimate the shocks they use themselves.

Each notebook opens with a note listing what was changed in it for this package; see also [Changes relative to the working notebooks](#changes-relative-to-the-working-notebooks).

---

## Instructions to replicators

1. Install Python 3.11 or later and the packages: `pip install -r requirements.txt`.
2. From this folder, run `main.ipynb`, either in Jupyter or VS Code (run all cells), or from a terminal with `papermill main.ipynb main.ipynb`.
3. The paper's exhibits are then in `output/figures/` and `output/tables/`; `output/exhibit_manifest.csv` maps every file to its exhibit, caption, source file and notebook. The shocks and the cleaned adoption years are in `output/useful/` (see [Data for reuse](#data-for-reuse)).

To rerun only some notebooks, list the ones to leave out in `SKIP` in Section 3 of `main.ipynb`. Sections 5 and 6 (collecting the exhibits and the datasets for reuse) can be rerun on their own at any time.

Numbers quoted in the text of the paper (sample sizes, shares, coefficients at given horizons) are printed in the notebooks next to the code that computes them.

### If the package check fails

`main.ipynb` runs every notebook on the same Python installation as `main.ipynb` itself, so the packages checked in its Section 1 are the ones the notebooks use. If that check reports packages as missing although you have just installed them, `main.ipynb` is running on a different Python from the one you installed them into; the path printed at the top of the check shows which one. This can happen when `main.ipynb` is run from a terminal with papermill and Jupyter's default kernel, `python3`, points to another Python on your machine (for example one registered earlier with `python -m ipykernel install --user`). To fix it, register your environment with Jupyter under its own name and run `main.ipynb` with it. With the environment active, run

```bash
python -m ipykernel install --user --name replication
papermill main.ipynb main.ipynb -k replication
```

In Jupyter or VS Code, select that environment as the kernel (Python interpreter) of `main.ipynb` instead. The registration can be removed afterwards with `jupyter kernelspec remove replication`.

---

## List of figures and tables

Files are in `output/figures/` and `output/tables/`. Figures are named `Figure_<number><panel>_<original name>.pdf`, with main-text figures numbered `01`–`08` and appendix exhibits `A02`, …, `F24`, so sorting the names gives the paper's order. Panel letters follow the paper's sub-captions. Tables are named `Table_<number>[_<part>]_<original name>.{csv,tex}`. The original name identifies the file in `output/intermediate/` that each copy comes from. The tables in the paper were typeset by hand from these files, so their layout differs, but the numbers are the same.

| Exhibit | Title | Notebook | Files |
|---|---|---|---|
| Figure 1 | Invention, adoption and adoption lags | `innovation_counts_and_adoption_lag` | `Figure_01a`–`01c` |
| Figure 2 | Responses to an invention shock | `invention_shocks` | `Figure_02a`–`02f` |
| Figure 3 | Prices, activity and the labor market after an adoption shock | `tech_shocks_lp_adoption` | `Figure_03a`–`03f` |
| Figure 4 | Productivity, the capital share and equity returns after an adoption shock | `tech_shocks_lp_adoption` | `Figure_04a`–`04d` |
| Figure 5 | Interest rates and the external accounts after an adoption shock | `tech_shocks_lp_adoption` | `Figure_05a`–`05d` |
| Figure 6 | Prices and output after the adoption of foreign and of own inventions | `adoption_shocks_own_other` | `Figure_06a`–`06d` |
| Figure 7 | The labor market after the adoption of foreign and of own inventions | `adoption_shocks_own_other` | `Figure_07a`–`07f` |
| Figure 8 | The capital share and equity returns after the adoption of foreign and of own inventions | `adoption_shocks_own_other` | `Figure_08a`–`08d` |
| Figure A.1 | Prompt used to date the adoption of each technology in each country | `extract_country_adoption_years_batch` (`INSTRUCTIONS`; not a generated file) | — |
| Figure A.2 | The uncertainty band around each adoption date | `validate_country_adoption_v3` | `Figure_A02a`–`A02c` |
| Figure A.3 | Adoption against the year of invention | `validate_country_adoption_v3` | `Figure_A03` |
| Figure A.4 | Adoption dates against the CHAT dataset | `validate_country_adoption_v3` | `Figure_A04a`–`A04b` |
| Table B.1 | Inventions and the invention shock by country | `invention_shocks` | `Table_B1_part1` (columns 1–3), `Table_B1_part2` (columns 4–6) |
| Figure B.1 | The invention shock by country, 1870–2020 | `invention_shocks` | `Figure_B01` |
| Table B.2 | Validation of the invention shock | `invention_shocks` | `Table_B2` |
| Table B.3 | Forecastability of the invention shock | `invention_shocks` | `Table_B3_panelA`, `_panelB`, `_panelC` |
| Table C.1 | The adoption-shock equation, by variable block | `adoption_shocks` | `Table_C1` |
| Table C.2 | The adoption-shock equation: all lagged coefficients | `adoption_shocks` | `Table_C2` |
| Figure C.1 | The adoption shock by country, 1874–2020 | `adoption_shocks` | `Figure_C01` |
| Table C.3 | Validation of the adoption shock | `adoption_shocks` | `Table_C3` |
| Table C.4 | Forecastability of the adoption shock | `adoption_shocks` | `Table_C4` |
| Figure C.2 | Autocorrelation of the adoption shock | `adoption_shocks` | `Figure_C02` |
| Table C.5 | The largest positive and negative adoption shock in each country | `adoption_shocks` | `Table_C5` |
| Table D.1 | Variables, sources and transformations | — (descriptive table written by hand) | — |
| Figure E.1 | Output and the nominal wage after an adoption shock | `tech_shocks_lp_adoption` | `Figure_E01a`–`E01d` |
| Figure E.2 | Housing and bond returns and net factor shares after an adoption shock | `tech_shocks_lp_adoption` | `Figure_E02a`–`E02d` |
| Figure E.3 | Investment and trade after an adoption shock | `tech_shocks_lp_adoption` | `Figure_E03a`–`E03c` |
| Figure E.4 | Responses to an adoption shock by monetary regime | `tech_shocks_lp_adoption` | `Figure_E04` |
| Figure E.5 | Productivity, equity returns and the capital share after an invention shock | `invention_shocks` | `Figure_E05a`–`E05c` |
| Figure E.6 | Labor productivity after the adoption of foreign and of own inventions | `adoption_shocks_own_other` | `Figure_E06a`–`E06b` |
| Figure F.1 | Responses to an adoption shock with Driscoll–Kraay bands | `tech_shocks_lp_adoption` | `Figure_F01` |
| Figure F.2 | The price response across specifications, five and ten years after an adoption shock | `tech_shocks_lp_adoption` | `Figure_F02` |
| Figure F.3 | The response of real consumption per capita across specifications | `tech_shocks_lp_adoption` | `Figure_F03` |
| Figure F.4 | The response of real GDP across specifications | `tech_shocks_lp_adoption` | `Figure_F04` |
| Figure F.5 | The response of the gross capital share across specifications | `tech_shocks_lp_adoption` | `Figure_F05` |
| Figure F.6 | The response of labor productivity across specifications | `tech_shocks_lp_adoption` | `Figure_F06` |
| Figure F.7 | Responses to an invention shock with uniform controls | `adoption_shocks_uniform_controls` (estimates from `invention_shocks_uniform_controls`) | `Figure_F07` |
| Figure F.8 | Responses to the adoption of own and of foreign inventions with uniform controls | `adoption_shocks_uniform_controls` | `Figure_F08` |
| Figure F.9 | Responses to an adoption shock with uniform controls | `adoption_shocks_uniform_controls` | `Figure_F09` |
| Figure F.10 | Responses to an adoption shock after 1945 | `tech_shocks_lp_adoption` | `Figure_F10` |
| Figure F.11 | Responses to an adoption shock after 1973 | `tech_shocks_lp_adoption` | `Figure_F11` |
| Figure F.12 | Responses to an adoption shock up to 20 years | `tech_shocks_lp_adoption` | `Figure_F12` |
| Figure F.13 | Responses to lagged log adoption | `tech_shocks_lp_adoption` | `Figure_F13` |
| Figure F.14 | Responses to cross-country placebo adoption shocks: permuting adoption counts | `tech_shocks_lp_adoption` | `Figure_F14` |
| Figure F.15 | Responses to cross-country placebo adoption shocks: permuting the baseline shock | `tech_shocks_lp_adoption` | `Figure_F15` |
| Figure F.16 | Responses to an invention shock with attribute-weighted counts | `q1_attribute_weights` | `Figure_F16` |
| Figure F.17 | Responses to an adoption shock with attribute-weighted counts | `q1_attribute_weights` | `Figure_F17` |
| Figure F.18 | Predictability regressions between invention and adoption counts | `q2_adoption_invention` | `Figure_F18` |
| Figure F.19 | Responses to the adoption of own inventions controlling for lagged inventions | `q2_adoption_invention` | `Figure_F19` |
| Figure F.20 | Responses to a pooled adoption shock controlling for lagged inventions | `q2_adoption_invention` | `Figure_F20` |
| Figure F.21 | Responses to an invention shock with extreme shocks winsorized | `q3_capped_shocks` | `Figure_F21` |
| Figure F.22 | Responses to a pooled adoption shock with extreme shocks winsorized | `q3_capped_shocks` | `Figure_F22` |
| Figure F.23 | Responses to the adoption of own inventions with extreme shocks winsorized | `q3_capped_shocks` | `Figure_F23` |
| Figure F.24 | Responses to the adoption of foreign inventions with extreme shocks winsorized | `q3_capped_shocks` | `Figure_F24` |

---

## Changes relative to the working notebooks

The notebooks are copies of the versions that produced the paper. Only the following was changed, and each notebook opens with a note that lists its changes.

1. **File locations.** Inputs are read from `data/` and all outputs are written to `output/intermediate/`. In the project's working folder, the notebooks wrote next to themselves (for example `notebooks/lp_output/`), so file locations mentioned in their text and comments refer to that layout. Each notebook's opening note maps the old locations to the new ones.
2. **`extract_country_adoption_years_batch`:** four constants that were imported from a project configuration file outside this folder (the data paths, the seed and the 1800–2010 window for the year of invention) are now set in the notebook's setup cell, with the same values. A new run writes to `output/llm_extraction/`.
3. **Bootstrap size in `tech_shocks_lp_adoption` and `invention_shocks`:** fixed at B = 1,000, the number used in the paper. The original code fell back to B = 250 when it projected that the bootstrap would take more than 20 minutes, which would have changed the confidence bands on slow machines.
4. **`invention_shocks`:** the table of invention counts that the notebook prints (columns 1–3 of Table B.1) is also saved as `inv_counts_by_country.csv`. A cell added after the shock is estimated saves the invention shock, which the original notebook kept in memory only, as `invention_shocks.csv`.
5. **Font setting in `innovation_counts_and_adoption_lag` and `validate_country_adoption_v3`:** the originals asked for Palatino Linotype only, so on machines without that font Figures 1 and A.2–A.4 were drawn in matplotlib's default sans-serif font. Like the other notebooks, they now fall back to Book Antiqua, Palatino, URW Palladio L and DejaVu Serif.

Apart from the font setting in item 5, no estimation or plotting code was changed.

---

## Verification

The package was run end to end with `main.ipynb` on 21 December 2026, starting from an empty `output/` folder, in a Python 3.13.14 environment with exactly the packages listed in `requirements-freeze.txt` (macOS, 10 cores). The run took 15.8 minutes and finished without errors. Everything in `output/`, and the saved output of `main.ipynb` and of every analysis notebook, comes from this run.

Its results were compared with three references: the paper, the printed output of the original notebooks that produced the paper, and an earlier full run of the package (18 December 2026).

- **Figures.** Each of the 87 figure files was compared with the file the paper includes, on the plotted vector data: every line, band, bar and marker, in coordinates relative to its panel, so that differences in page layout do not count. In all 87 files the panels, the drawings, the tick labels (and hence the axis ranges) and the text are the same, and the plotted data agree to within 0.0003 percent of the axis range. The remaining differences are of appearance only:
  - *Fonts.* The test machine does not have Palatino Linotype, the font of the paper's figures. Text is therefore drawn in Palatino, the closest font installed. The mathematical symbols in axis labels are drawn in DejaVu Sans, which comes with matplotlib: the italic *h* and *β* in 57 figures, and "= 10" in Figure F.12. On a machine with Palatino Linotype, such as Windows, the figures use it throughout.
  - *Legend positions.* Matplotlib places some legends where the text fits best, which depends on the font, so in Figures E.4, F.11, F.17, F.20 and F.24 a legend sits in a different corner of its panel.
  - *Figure A.3, panel (d).* Countries with the same median lag are listed in a different order, because the sort does not fix the order of ties. Every country's bars are the same.
- **Tables.** Every number in Tables B.1–B.3 and C.1–C.5 is reproduced, except two values that are numerical noise (see below). There are 520 numbers in all.
  - Most are in the table files in `output/tables/`.
  - The "share of variance" column and the total row of Table B.1, and the residual standard deviation in Table C.1, are in the output the notebooks print.
  - The largest autocorrelation in row V2 of Table C.3 (0.252, at lag 10) is computed by `adoption_shocks` but neither saved nor printed. Recomputing it from the saved shock with the notebook's method gives 0.252 at lag 10.
  - *The exceptions.* The two exceptions are the "mean zero within country" checks in row V4b of Tables B.2 and C.3. These checks are zero by construction. What they print is numerical noise from the iterative fixed-effects estimator, and it varies from run to run, even in the same environment.
    - This run printed 7.5 × 10⁻¹⁶ (Table B.2) and 1.6 × 10⁻¹⁶ (Table C.3), where the paper reports 3.7 × 10⁻⁹ and 6.8 × 10⁻⁸.
    - Earlier runs of this package printed the paper's values.
    - Every value passes the test, which requires less than 10⁻⁶.
- **Numbers in the text.** The printed output of every notebook is the same, line by line, as that of the original notebooks that produced the paper, apart from:
  - file locations, package versions and timings;
  - the order of tied rows in one listing in `build_crosswalk_from_raw`;
  - the line printed by the cell added to `invention_shocks`;
  - numerical cross-checks that are zero up to rounding (all below 6 × 10⁻⁷) and whose printed values differ.
- **Run-to-run differences.** Compared with the earlier full run on the same machine:
  - every figure agrees to within 0.0001 percent of the axis range;
  - every table file is identical, except for the V4b checks;
  - every printed line is the same, except for timings and the numerical cross-checks above;
  - the shocks in `output/useful/technology_shocks.csv` differ by at most 1.4 × 10⁻⁷ (adoption) and 5.7 × 10⁻⁸ (invention). This is the same kind of numerical noise.

---

## References

- Asirvatham, H., E. Mokski and A. Shleifer (2026). "GPT as a Measurement Tool." NBER Working Paper 34834.
- Bengtsson, E. and D. Waldenström (2018). "Capital Shares and Income Inequality: Evidence from the Long Run." *Journal of Economic History* 78(3): 712–743.
- Bergeaud, A., G. Cette and R. Lecat (2016). "Productivity Trends in Advanced Countries between 1890 and 2012." *Review of Income and Wealth* 62(3): 420–444.
- Comin, D. and B. Hobijn (2009). "The CHAT Dataset." NBER Working Paper 15319.
- Jordà, Ò., K. Knoll, D. Kuvshinov, M. Schularick and A. M. Taylor (2019). "The Rate of Return on Everything, 1870–2015." *Quarterly Journal of Economics* 134(3): 1225–1298.
- Jordà, Ò., M. Schularick and A. M. Taylor (2017). "Macrofinancial History and the New Business Cycle Facts." *NBER Macroeconomics Annual* 31(1): 213–263.
