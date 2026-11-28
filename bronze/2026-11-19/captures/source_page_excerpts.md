# Source page excerpts — 19 November 2026 release

I captured these passages word for word from NHS England's own pages, opened in my browser on 28 November 2026. Each excerpt was checked as an exact substring of the live page text at capture time (see `02_reconciliation_gate.ipynb` for how I use them). I quote only what the analysis relies on; the full pages are at the URLs below.

---

## 1. Release page — AT: October 2026, MHSDS: September 2026

URL: https://digital.nhs.uk/data-and-information/publications/statistical/learning-disability-services-statistics/at-october-2026-mhsds-september-2026
Publication date: 19 Nov 2026

> There are differences in the inpatient figures between the AT and MHSDS data sets and work has been ongoing to better understand these.

> LDA data from MHSDS are experimental statistics, however, while impacts from the cyber incident are still present they will be considered to be management information.

> There were 2,105 people with a learning disability and autistic people in inpatient services at the end of October 2026

> 1,020 (49%) of these have had a total length of stay* over 2 years

> There were 3,920 people with a learning disability and autistic people in hospital at the end of September 2026

> Whilst the technical issue with the CAP system has been resolved - there are still a number of previously submitted records in the CAP system which have not been updated. NHS England is working with commissioners to resubmit this data.

> For each publication, tables 2.2 and 2.3 are refreshed with the latest cut of data - including resubmissions made by commissioners.

(The CAP issue affects table 2.2 — reason for admission, diagnoses on admission, additional diagnosis since admission — and table 2.3 — whether the patient has someone who supports them to manage their affairs. It does not touch the headline inpatient count.)

---

## 2. Data quality statement — AT

URL: https://digital.nhs.uk/data-and-information/publications/statistical/learning-disability-services-statistics/at-october-2026-mhsds-september-2026/data-quality---at

> Where possible historic data is refreshed each month to account for updates by data submitters (green tabs). For a small number of tables this is not possible and so the original cut of data is always presented (yellow tabs).

> The data presented in this publication are provisional and will change over time, due to the live capture collection methodology allowing data submitters to update patient records retrospectively.

> A change to the guidance on recording patients who are on extended leave under S17 of the Mental Health Act (as they cannot legally be discharged due to specific court judgments) was issued in November 2024. Where historic data in the data tables is refreshed each month to account for updates by data submitters, such patients will be excluded from the counts from each time point from 30 November 2024 onwards. The effect of excluding this small number of patients from the counts should be considered when comparing counts before and after this date.

---

## 3. MHLDA Overview Statistics, Quarter 2 2026-27

URL: https://digital.nhs.uk/data-and-information/publications/statistical/mental-health-learning-disability-and-autism-overview-statistics/quarter-2-2026-27
Publication date: 19 Nov 2026

> At the end of September 2026, there were 1,900 adults 18 years or over with a learning disability or autistic adults in a mental health hospital.

> The national ambition is to reduce this number by a minimum of 30% by March 2027, compared with the March 2024 baseline.

Metric ID on the page: AT11. (OAP03a on the same page is "active inappropriate out of area placements (OAPs) for adult acute, older adult acute and Psychiatric Intensive Care Units (PICU)" — not this ambition.)

---

## 4. MHLDA Overview interactive dashboard (Power BI)

Linked from the Overview page as "Open the interactive dashboard". Page 9 of 15, "Learning Disability and Autism", metric "Number of adults with a learning disability and autistic adults in mental health hospitals at the end of the reporting period", geography England, period 30 September 2026. Screenshots in this folder.

Card value: **England 1.90K, 30/09/2026**.

Narrative text on the card (transcribed from `dashboard_LDA_AT11_ambition_text_zoom.png`):

> The NHS Medium Term Planning Framework 2026/27 to 2028/29 sets out a goal to reduce the number of people with a learning disability and autistic people in a mental health hospital. As a minimum, the number of these patients in adult mental health inpatient care should reduce by 30% from the March 2024 baseline, by the end of March 2027.

What the dashboard does **not** show: the reporting-period selector runs 30 April 2026 to 30 September 2026 only (`dashboard_LDA_reporting_periods.jpg`). No March 2024 baseline value is displayed, and nothing states whether the baseline is a first-cut or refreshed figure.
