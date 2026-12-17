# Hospital Admissions Analysis (Python)

Exploratory analysis of 120,000 hospital admissions (2015–2024) across 33 hospitals in 15 Indian states, looking at patient flow, 30-day readmissions and cost. The dataset is synthetic.

**Tools:** Python, pandas, NumPy, Matplotlib, Jupyter Notebook

## Business questions

1. How many admissions are there, and how long do patients stay?
2. Which admission type and ward type are most common?
3. What is the 30-day readmission rate?
4. Which ward has the highest readmission rate?
5. How does cost vary by ward and insurance type?

## Headline numbers

| Admissions | Unique patients | Avg. stay | 30-day readmission | Total cost | Avg. cost |
|---|---|---|---|---|---|
| 120,000 | 64,873 | 6.85 days | 11.8% | Rs 11.49 bn | Rs 95,780 |

## Workflow

1. Load four CSV files (admissions, patients, hospitals, billing).
2. Check duplicates, missing values, dates and business rules.
3. Fix insurance values: pandas read the text `None` as missing, affecting 24,715 patients.
4. Merge the tables into one 120,000-row DataFrame.
5. Compare groups with `groupby`, then visualise with Matplotlib.

## Key findings

- **Readmissions:** ICU is highest (23.8%) and General ward lowest (7.9%).
- **Comorbidity:** the rate rises from 5.6% at Charlson score 0 to 29.6% at score 6.
- **Cost concentration:** 22.9% of admissions cost over Rs 1 lakh and make up 76.8% of total cost.
- **Hospital tier:** Tier 1 has 24.2% of admissions but 55.7% of cost, with a similar average stay.
- **Out-of-pocket:** uninsured patients are 28.3% of admissions but pay 54.8% of out-of-pocket money.

## Charts

### Readmissions
![Readmission rate by ward](images/readmission-by-ward.png)
![Readmission rate by Charlson score](images/readmission-by-charlson.png)
![Readmission rate by admission type](images/readmission-by-admit-type.png)

### Cost
![Admissions and cost by admission type](images/admissions-and-cost-by-admit-type.png)
![Average cost by ward](images/cost-by-ward.png)
![Admissions and cost by hospital tier](images/tier-admissions-and-cost.png)
![Average stay vs average cost per hospital](images/stay-vs-cost-by-hospital.png)
![Admissions and cost by insurance type](images/insurance.png)
![Total spending by age group](images/spend-by-age-group.png)

### Volume and length of stay
![Length of stay](images/length-of-stay.png)
![Admissions per year](images/admissions-per-year.png)
![Admissions by patient state](images/admissions-by-state.png)

## Recommendations

- Strengthen follow-up after discharge for ICU, emergency and high-comorbidity patients.
- Focus cost control on ICU and NICU cases.
- Help uninsured patients enrol in schemes such as Ayushman.
- Review why Tier 1 hospitals cost about 8 times more per admission than Tier 3.

## How to run

1. Download the [dataset from Kaggle](https://www.kaggle.com/datasets/digutlaranjithkumar/india-hospital-readmission-dataset-20152024).
2. Place the CSV files in the same folder as the notebook.
3. Install the libraries: `pip install pandas numpy matplotlib jupyter`
4. Open `hospital_admissions_analysis.ipynb` and run all cells.

## Limitations

- The data is synthetic and does not describe real hospitals.
- The analysis is descriptive: it shows patterns, not causes, and uses no statistical tests.
- The diagnoses table is not used yet.

## Related project

The same dataset is used in my Power BI Healthcare Analytics dashboard.

## Author

**Soham Bhagwat** · [GitHub](https://github.com/iam-soham)

Completed during Python training at Seven Mentor Institute, Pune, under Akkshhey Agarwaal Sir.
