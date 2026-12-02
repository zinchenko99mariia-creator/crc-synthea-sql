# CRC prevalence in synthetic EHR data: a SQL analysis

SQL analysis of colorectal cancer (CRC) in synthetic electronic health record (EHR) data generated with Synthea. The project covers data quality checks, cohort selection, risk factor extraction and descriptive analysis. Results are shown in a Power BI dashboard.

## Research questions

**Main question:** How does the prevalence of CRC differ by demographic, lifestyle and clinical characteristics among adults aged 40 and older?

**Secondary question:** At which stage is CRC diagnosed, and how are patients with CRC treated?

## Data

The data were generated with [Synthea](https://github.com/synthetichealth/synthea), an open-source simulator of synthetic patients. Synthea models each patient's life from birth, including visits, diagnoses, measurements, procedures and medications. The output has the same structure as real EHR data, but no real patients are included.

- Synthea build: bd8a52b (master-branch-latest, October 2026)
- Population: 5,000 living patients aged 40–90 in Massachusetts, seed 42
- Synthea also keeps patients who died before reaching the target age, so the dataset contains 6,774 patients in total (5,000 alive and 1,774 deceased)
- Tables used: patients, encounters, conditions, procedures, medications, observations, careplans
- The observations table was filtered to the measures needed for the project (body weight, height, BMI, smoking status, AUDIT-C, fecal immunochemical test, hemoglobin, ferritin and cancer staging)

Generation command:

```
java -jar synthea-with-dependencies.jar -s 42 -cs 42 -p 5000 -a 40-90 \
  --exporter.fhir.export=false --exporter.csv.export=true \
  --exporter.csv.excluded_files=claims.csv,claims_transactions.csv,payer_transitions.csv \
  Massachusetts
```

The raw data are not included in this repository because of their size. They can be generated again with the command above.

## Methods

### Study population

The study population includes all patients who reached age 40. Age was calculated at death for deceased patients and at 19 November 2026 (the end of the simulation) for living patients. A fixed date was used so that the results can be reproduced. Patients who died before age 40 (n = 233) were excluded because they could not reach the age at which CRC usually occurs.

**Study population: 6,541 patients.**

### CRC cases

CRC was defined by four diagnosis codes in the conditions table. In the Synthea colorectal cancer module, these codes correspond to stages I–IV:

| SNOMED CT code | Description | Stage |
|---|---|---|
| 93761005 | Primary malignant neoplasm of colon | I |
| 109838007 | Overlapping malignant neoplasm of colon | II |
| 363406005 | Malignant neoplasm of colon | III |
| 94260004 | Metastatic malignant neoplasm to colon | IV |

The date and stage of CRC were taken at the first CRC record for each patient. Stage is assigned at initial diagnosis (AJCC), and the date of first diagnosis is needed to study risk factors that precede the disease.

258 patients had a CRC diagnosis. One patient died before age 40 and was excluded. Six patients were diagnosed before age 40 (early-onset CRC). They were included because they lived beyond age 40, so they belong to the study population. In the age group analysis, they are counted in the 40–49 group.

**CRC cases: 257.**

### Index date and risk factors

Each patient was given an index date. For CRC cases, this was the date of diagnosis. For patients without CRC, it was the date of death or 19 November 2026.

Risk factors were taken from the last measurement strictly before the index date. Measurements on the day of diagnosis were not used because they may already reflect the disease.

- **Smoking status:** never smoked or former smoker
- **Body mass index (BMI):** WHO categories, merged into three groups (normal weight < 25, overweight 25–29.9, obesity ≥ 30). Two underweight patients were grouped with normal weight.
- **Type 2 diabetes:** diagnosis recorded before the index date
- **Demographics:** sex, age at index date (10-year groups), race, ethnicity, income quartile

### Missing data

31 CRC cases (12%) had no smoking or BMI measurement before diagnosis. All missing values were among CRC cases, so the missingness was not random. Imputation was therefore not used. These patients were excluded from the risk factor analysis (complete case analysis).

AUDIT-C (alcohol use) was missing for 34% of CRC cases. Because this was above the 15% threshold, alcohol use was not included in the analysis.

**Analysis sample: 6,510 patients (226 with CRC, 6,284 without CRC).**

### Analysis

Prevalence was calculated as the proportion of patients with CRC in each group. All proportions are crude (not adjusted for other factors). The analysis is descriptive, and no statistical tests were performed.

## Data quality findings

- No duplicate patient IDs and no missing values in key demographic fields
- No dates of death before birth and no dates after the end of the simulation
- Deceased patients include people of all ages, from 0 years, because Synthea keeps patients who died before the target age
- The minimum annual income was $40, which is implausible
- Income was strongly skewed (median $69,624, mean $115,746), so the median is reported
- No patient was a current smoker at the last measurement before the index date
- No CRC was diagnosed after age 79
- 69% of patients with stage I CRC had no recorded treatment

## Results

### Prevalence of CRC by group

Overall prevalence in the analysis sample was **3.5%** (226 / 6,510).

| Factor | Category | N | CRC | % |
|---|---|---|---|---|
| Age group | 40–49 | 1,233 | 24 | 1.9 |
| | 50–59 | 1,439 | 63 | 4.4 |
| | 60–69 | 1,329 | 73 | 5.5 |
| | 70–79 | 1,275 | 66 | 5.2 |
| | 80+ | 1,234 | 0 | 0.0 |
| Sex | Female | 3,223 | 122 | 3.8 |
| | Male | 3,287 | 104 | 3.2 |
| Ethnicity | Hispanic | 662 | 36 | 5.4 |
| | Non-Hispanic | 5,848 | 190 | 3.2 |
| Smoking | Never smoked | 4,249 | 144 | 3.4 |
| | Former smoker | 2,261 | 82 | 3.6 |
| BMI | Normal weight | 140 | 4 | 2.9 |
| | Overweight | 4,565 | 158 | 3.5 |
| | Obesity | 1,805 | 64 | 3.5 |
| Type 2 diabetes | No | 5,502 | 190 | 3.5 |
| | Yes | 1,008 | 36 | 3.6 |
| Income quartile | Q1 (lowest) | 1,628 | 55 | 3.4 |
| | Q2 | 1,630 | 59 | 3.6 |
| | Q3 | 1,627 | 52 | 3.2 |
| | Q4 (highest) | 1,625 | 60 | 3.7 |

CRC prevalence increased strongly with age, from 1.9% at 40–49 years to 5.5% at 60–69 years. Prevalence was higher in Hispanic than in non-Hispanic patients (5.4% vs 3.2%). Differences by sex, smoking, BMI, diabetes and income were small. Results by race are not shown because several groups were very small (for example, 3 cases among 41 patients).

Within age groups, the difference between former and never smokers was not consistent. This suggests that part of the crude differences between groups may be explained by age.

### Stage at diagnosis and treatment

| Stage | N (%) | Mean age at diagnosis | Surgery | Chemotherapy | Deceased |
|---|---|---|---|---|---|
| I | 39 (15.2%) | 64.8 | 30.8% | 0% | 38.5% |
| II | 96 (37.4%) | 63.9 | 87.5% | 34.4% | 47.9% |
| III | 105 (40.9%) | 61.2 | 89.5% | 92.4% | 59.0% |
| IV | 17 (6.6%) | 46.2 | 0% | 100% | 100% |

Surgery was partial resection of the colon. Chemotherapy was oxaliplatin with leucovorin. Treatments were identified by the reason recorded for each procedure or medication. Most stage III patients received surgery and chemotherapy, and all stage IV patients received chemotherapy only. Deaths are from any cause, because the cause of death is not available.

## Dashboard

The results are shown in a two-page Power BI dashboard (Power BI service, web version). PDF exports of both pages are available in the `dashboard` folder.

**Page 1. Overview.** Key numbers, CRC prevalence by age group and stage at diagnosis. A slicer filters all visuals by sex.

![Dashboard: overview](images/dashboard_overview.png)

**Page 2. Risk factors.** Buttons select a factor. The chart and the table show CRC prevalence in each group of the selected factor. The chart title changes with the selected factor (a DAX measure). The total row shows the overall prevalence.

![Dashboard: CRC prevalence by risk factor](images/dashboard_risk_factors.png)

All dashboard visuals use the analysis sample (n = 6,510, 226 CRC cases). For this reason, the stage chart shows 226 cases, while the stage table above includes all 257 CRC cases.

Two DAX measures were created: overall prevalence (`AVERAGE(has_crc)`) and prevalence by group (`DIVIDE(SUM(n_crc), SUM(n_total))`). The second measure gives a correct total row (226 / 6,510 = 3.5%) instead of a sum of percentages.

## Limitations

- **Synthetic data.** Synthea reproduces the structure of EHR data, but associations between risk factors and disease follow the rules of the model. Several results differ from real-world epidemiology: CRC was more frequent in women than in men, no CRC was diagnosed after age 79, and smoking, obesity and diabetes showed almost no association with CRC. The results should not be interpreted as evidence about real patients.
- **Descriptive analysis.** Proportions are crude. Differences between groups may be confounded by age or other factors. A multivariable logistic regression would be the next step.
- **Missing data.** 12% of CRC cases had no risk factor data before diagnosis and were excluded from the risk factor analysis. Alcohol use could not be analyzed.
- **Recorded data only.** Patients without a CRC diagnosis may have undiagnosed disease. Only diagnoses recorded in the data are counted.
- **Treatment data.** Most stage I patients had no recorded treatment, which is not clinically realistic.

## Repository structure

| File | Description |
|---|---|
| `sql/01_load.sql` | Load the Synthea CSV files into DuckDB |
| `sql/02_data_quality.sql` | Duplicates, missing values, date logic, implausible values |
| `sql/03_crc_cases.sql` | CRC cases: first diagnosis, stage, age at diagnosis |
| `sql/04_analysis_table.sql` | Study population, index date, risk factors, analysis categories |
| `sql/05_descriptive.sql` | Characteristics of patients with and without CRC |
| `sql/06_prevalence.sql` | CRC prevalence by group (main question) |
| `sql/07_stage_treatment.sql` | Stage at diagnosis, treatment and deaths (secondary question) |
| `images/` | Dashboard screenshots |
| `dashboard/` | PDF exports of the dashboard pages |

## How to reproduce

1. Generate the data with Synthea using the command in the Data section.
2. Install [DuckDB](https://duckdb.org) (version 1.5.6 was used).
3. Change the data path in `01_load.sql` to your local folder.
4. Run the scripts in order, from `01_load.sql` to `07_stage_treatment.sql`.
5. To build the dashboard, export `analysis_table`, `prevalence_by_group` and `crc_treatment` (for example, with `COPY ... TO`) and load them into Power BI.

## Tools

SQL (DuckDB 1.5.6), Synthea, Power BI (service), DAX, GitHub.

## Techniques used

**SQL:** common table expressions (CTE), CASE WHEN, JOIN and LEFT JOIN, window functions (ROW_NUMBER, NTILE, SUM OVER), conditional aggregation, pivoting from long to wide format, UNION ALL.

**Power BI:** page and visual filters, slicers, DAX measures, dynamic chart title, table with a calculated total row.
