# Week 8 Final Project: Colorado EV Registrations and Public Charging Assessment

MSDS 696 Practicum II · Mallikarjun Reddy Chada

## Links
- **Data (about 700 MB, too large for GitHub):** [Google Drive](https://drive.google.com/file/d/1CmDJ8XWcLTydc0k19acEMAJePEn52es1/view?usp=sharing)
- **Notebook (Colab):** [Open in Colab](https://colab.research.google.com/drive/19SzKIUwJDtz_3YpGz_o0C2FUVt2nxUwE)

## Question and recommendation
**Question:** Where in Colorado should planners look first for a public EV-charging needs assessment?

**Recommendation:** Approve a focused public-charging needs assessment in **ZIP code 80134**
(1,004 registered EVs, the most of 615 ZIP codes, DMV snapshot July 7, 2026).
This is an assessment, not construction, because no charger or population data was available.

## Results

### 1. EV registrations are concentrated in a few ZIP codes
![Top 10 ZIP codes by registered EVs](top10_zip_codes.png)

| Rank | ZIP code | Registered EVs |
|---|---|---|
| 1 | 80134 | 1,004 |
| 2 | 80016 | 845 |
| 3 | 80249 | 795 |
| 4 | 80516 | 616 |
| 5 | 80238 | 555 |

The top 10 ZIP codes hold 6,494 of 38,441 vehicles (16.89%). 80134 leads 80016 by 159 vehicles.

### 2. Most registered EVs are battery electric and newer
![Vehicle type and model year](vehicle_mix.png)

- 74.45% battery electric (28,619) and 25.55% plug-in hybrid (9,822)
- 89.17% are model year 2020 or newer

### 3. A Random Forest predicted vehicle counts best
![Model comparison](model_comparison.png)

| Model | Test MAE |
|---|---|
| Random Forest | 0.4005 |
| Linear Regression | 0.5090 |
| Mean baseline | 0.5772 |

Data was split 80/20 by ZIP code (488 training and 123 test ZIP codes, no overlap).
MAE is the average miss per record, in vehicles.

## Limits
- No charger, port, or population data, so the results show where EVs are registered, not where chargers are missing
- The model predicts per record, not ZIP totals
- One DMV snapshot and one train/test split

## Data
Colorado DMV EV registration records (monthly DMV snapshots). The analysis uses the latest snapshot (July 7, 2026).

## How to run
1. Open the Colab notebook above.
2. Download the data from the Drive link and upload it to Colab, or mount your Drive.
3. Set `file_path` in the first code cell to that file and run all cells.

## Files
- `Mallikarjun_Reddy_Final_Code.ipynb`: analysis notebook
- `Mallikarjun_Reddy_Final_Presentation.pptx`: final slides
- `Mallikarjun_Reddy_Final_Term_Reflection.docx`: Week 8 reflection
- `top10_zip_codes.png`, `vehicle_mix.png`, `model_comparison.png`: charts used above
