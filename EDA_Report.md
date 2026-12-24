Exploratory Data Analysis 30 Day Hospital Readmission

 Project Introduction
Early readmission affects patient care and hospital costs. This analysis explores which patient and hospital-stay factors are associated with readmission within 30 days among patients with diabetes.

 Dataset Description
The data is the Diabetes 130-US Hospitals (1999–2008) dataset from the UCI Machine Learning Repository. Each row is one hospital encounter, with demographics, diagnoses, medications and previous visits.

The target readmitted_30 is 1 if readmitted is <30, and 0 otherwise. Encounters ending in death or hospice (discharge IDs 11, 13, 14, 19, 20, 21) are excluded.

 Dataset Dimensions
 Stage                  Rows       Columns 
 Original               101,766      50 
 After exclusions
and adding the target   99,343        51 

The analysed data covers 69,990 unique patients. The derived diagnosis column is not counted.

 Missing Value Analysis
? is treated as missing. None in the lab result columns is treated as a category (test not done).

| Column | Missing | Percent |
|---|---|---|
| weight | 96,218 | 96.85% |
| medical_specialty | 48,616 | 48.94% |
| payer_code | 39,398 | 39.66% |
| race | 2,234 | 2.25% |
| diag_3 | 1,419 | 1.43% |
| diag_2 | 356 | 0.36% |
| diag_1 | 20 | 0.02% |

weight is mostly missing and is a candidate for removal. medical_specialty and payer_code could use an "Unknown" category
 Target Distribution
| readmitted_30 | Count | Percent |
|---|---|---|
| 0 | 88,029 | 88.6% |
| 1 | 11,314 | 11.4% |

 Diagnosis Distribution
Primary diagnosis (diag_1, ICD-9 codes) grouped into categories:

| Group | Encounters | Share | Readmission rate |
|---|---|---|---|
| Circulatory | 29,681 | 29.9% | 11.7% |
| Other | 17,793 | 17.9% | 11.7% |
| Respiratory | 13,934 | 14.0% | 10.1% |
| Digestive | 9,333 | 9.4% | 10.8% |
| Diabetes | 8,661 | 8.7% | 13.1% |
| Injury | 6,853 | 6.9% | 12.4% |
| Genitourinary | 5,002 | 5.0% | 11.0% |
| Musculoskeletal | 4,935 | 5.0% | 9.5% |
| Neoplasms | 3,131 | 3.2% | 10.9% |
| Missing | 20 | 0.0% | 25.0% |

 Visualizations
Target distribution
![Target](images/1_target.png)

Primary diagnosis groups
![Diagnosis](images/2_diagnosis.png)

 Readmission by age group
![Age](images/3_age.png)

 Previous inpatient visits
![Inpatient](images/4_inpatient.png)

Length of hospital stay
![Stay](images/5_stay.png)

 Findings
1. The target is imbalanced: only 11.4% of encounters led to early readmission.
2. Circulatory conditions are the most common primary diagnosis group (29.9%).
3. Ages 70–80 have the most readmissions, but ages 20–30 have the highest rate (14.3%).
4. The readmission rate rises with previous inpatient visits, from 8.6% with none to 37.1% with five or more.
5. Median stay is 4 days in both groups, though readmitted patients stayed slightly longer on average (4.77 vs 4.33 days).

  Limitations
- The data is from 1999–2008 US hospitals and may not apply to current or Indian healthcare.
- Some patients appear more than once, so rows are not independent. Split by `patient_nbr` when modelling.
- Several columns have substantial missing data.
- Readmissions to hospitals outside the dataset may not be recorded.
- These are associations, not proof of cause.
- Class imbalance means accuracy alone would be misleading; use recall, precision and PR-AUC.