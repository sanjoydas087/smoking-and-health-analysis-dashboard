# smoking-and-health-analysis-dashboard
Student: Sanjoy Das | Tool used: Microsoft Power BI Desktop

## 1. Project overview
This project explores smoking habits and recorded health indicators in a dataset of 10,000 patients. The dashboard is built for a health data analyst (Ricky, Sapphire IQ brief) and for health-programme managers who want a quick view of who smokes, how heavily, and which organs and conditions are recorded. The report is exploratory and educational. It does not diagnose any condition or prove that smoking causes a specific health condition.

## 2. Dataset
- **Size:** 10,000 rows and 15 columns, one row per patient (`Smoking_Health_Analysis.csv`).
- **Date range:** Diagnosis_Date runs from 2021-01-01 to 2026-09-30.
- **Columns:** Patient_ID, Age, Gender, Region, Diagnosis_Date, Smoking_Status, Cigarettes_Per_Day, Years_Smoking, Diagnosed_Organ, Health_Condition, Total_Cholesterol_mg_dL, Systolic_BP_mmHg, Diastolic_BP_mmHg, BMI, Resting_Heart_Rate_bpm.
- **What the brief asked for:**
  - Objective 1: four KPI cards (total patients, current smokers, organ recorded, condition recorded).
  - Objective 2: two DAX calculated columns (Age Group, BP Risk Category).
  - Objective 3: patterns (average cigarettes per day by smoking status, organ-wise condition distribution, smoking status distribution, average cholesterol by BP risk).
  - Objective 4: demographics (current smokers by age group, conditions across estimated smoking exposure).

## 3. Data preparation

- **Checks done:** 0 missing values, 0 duplicate Patient_IDs, plausible ranges (Age 18-85, BMI 16-45.8, cholesterol 110-329 mg/dL, systolic 85-186, diastolic 50-124, heart rate 45-118 bpm), and no future diagnosis dates. `Diagnosis_Date` arrived as text and was changed to a Date type; text columns were trimmed and cleaned.
- **Fields I created:**
  - `Age Group` (18-29, 30-44, 45-59, 60+) with an `Age Group Sort` helper column.
  - `BP Risk Category` (Lower Range, Elevated, High) with a `BP Risk Sort` helper column.
  - `Pack Years` = Cigarettes_Per_Day / 20 x Years_Smoking.
  - `Exposure Level` (None, Former, Low, Moderate, High) with an `Exposure Sort` helper column.
- **How I treated placeholder values and former smokers:**
  - "No Recorded Organ Condition" (2,773 rows) and "No Diagnosed Condition" (4,228 rows) are placeholders, not real values. I kept the rows in the Total Patients count but excluded the placeholders from the "recorded" KPIs. A plain count would wrongly give 10,000 instead of 5,772.
  - Former smokers have 0 cigarettes per day but about 16.2 years of smoking on average. Their pack-years would show 0, which looks like "no exposure", so they have their own Exposure Level instead of being counted as Low.
  - Hypertension, High Cholesterol and Type 2 Diabetes are filed under "No Recorded Organ Condition" in the data. I kept them and noted this on the dashboard.


## 4. KPI definitions

- **Total Patients** = `COUNTROWS(Patients)` = 10,000
- **Current Smokers** = `CALCULATE([Total Patients], Patients[Smoking_Status] = "Current Smoker")` = 3,015 (30.2%)
- **Patients with Organ Recorded** = `CALCULATE([Total Patients], Patients[Diagnosed_Organ] <> "No Recorded Organ Condition")` = 7,227 (72.3%)
- **Patients with Condition Recorded** = `CALCULATE([Total Patients], Patients[Health_Condition] <> "No Diagnosed Condition")` = 5,772 (57.7%)
- **Condition Recorded %** = `DIVIDE([Patients with Condition Recorded], [Total Patients])`
- **BP Risk rule (my assumption, common adult bands):** High if systolic >= 140 or diastolic >= 90; Elevated if systolic >= 120 or diastolic >= 80; otherwise Lower Range.
- **Exposure rule (my assumption):** Low is under 10 pack-years, Moderate is 10 to 19.9, High is 20 or more.

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)

**Page 1:  Overview ,Patient demographics and Health Patterns**

![Overview and demographics](screenshots/dashboard1.png)

**Page 2: Smoking Patterns and health indicators**

![Patterns and health indicators](screenshots/dashboard2.png)


## 6. Key findings

1. 3 in 10 patients are current smokers: 3,015 of 10,000 (30.2%), and 27.2% are former smokers.
2. Current smokers average 17.1 cigarettes per day and have smoked for 17.7 years on average.
3. The 60+ group has the most current smokers (1,124), but the highest smoking rate is in the 45-59 group (31.4%, against 30.1% for 60+).
4. Average cholesterol is nearly flat across BP risk groups: Lower Range 195.4, Elevated 197.2, High 197.9 mg/dL, a spread of only 2.5 mg/dL.
5. Lungs (2,792 patients) and Heart (2,197) carry the most organ records. COPD (717) is the most common single condition.
6. The share of patients with a recorded condition does not rise with smoking exposure: 58.4% none, 56.9% former, 59.0% low, 57.8% moderate, 53.9% high.


## 7. Recommendations

1. Record actual cigarettes per day for former smokers, so their past exposure can be estimated (supported by finding 2 and the 0 cigarettes per day for all 2,722 former smokers).
2. Give whole-body conditions (Hypertension, High Cholesterol, Type 2 Diabetes) their own category instead of "No Recorded Organ Condition", so organ-level analysis is complete.
3. Record whether a diagnosis came before or after the patient started smoking, so that follow-up studies can look at the order of events (supported by finding 6, where no clear exposure pattern appears).

## 8. How to use the dashboard

- **Slicers (synced across both pages):** Gender, Region, Age Group and Smoking_Status. Every card and chart updates when you select a value.
- **Matrix on page 1:** each cell shows a condition as a share of its exposure group;

## 9. Limitations

- **Not causal:** this is a snapshot of patient records. It cannot show that smoking causes any condition.
- **Surprising pattern:** condition and organ rates are almost the same for smokers and non-smokers, which is unusual for real health data. The dataset may be a sample or synthetic, so findings apply to this dataset only.
- **Analyst-defined groups:** BP bands, pack-year cut-offs and age groups are my assumptions; changing them can change the charts.
- **Former smokers:** no daily intensity is recorded, so their exposure cannot be estimated.
- **No time trend:** Diagnosis_Date is only a single record date, and the dashboard does not track change over time.
- **Not medical advice:** the dashboard does not diagnose or recommend treatment.
