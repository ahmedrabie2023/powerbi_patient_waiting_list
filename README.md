# Patient waiting list dashboard (Power BI)

![Dashboard preview](preview.png)

A Power BI report on hospital waiting lists. It shows how many patients are waiting, how long they have waited, and how that splits by specialty, case type and age profile, with a switch between average and median waiting time.

**File:** `healthcare.pbix`

## What the project does

The report answers:

- How many patients are on the waiting list this month, and how does that compare with the same month last year?
- Which time bands hold the most patients, and how does that differ by age profile?
- Which specialties have the longest waits?
- How does the waiting list move across years and case types?
- Does the answer change if we look at the median instead of the average?

The report is built for a reader who wants a headline first and the rows behind it second, so the first page carries the KPI cards and charts and the second page carries the detail table.

## Data model

| Table | Role | Fields |
| --- | --- | --- |
| `All Data` | Fact table | Archive_Date, Specialty_Name, Case_Type, Age_Profile, Time_Bands, Total |
| `Inpatient` | Case type view | Inpatient rows of the same structure |
| `Outpatient` | Case type view | Outpatient rows of the same structure |
| `Mapping_Specialty` | Dimension | Maps specialty names into groups for the specialty card |
| `All measures` | Measure table | All DAX measures kept in one place |
| `Table Method` | Calculation group | Switches the displayed measure between average and median |

**Dataset.** A public hospital waiting list extract with NHS referral-to-treatment style fields: archive dates from 31 January 2018 to 31 March 2021, three case types (Day Case, Inpatient, OutPatient), time bands from 0-3 months to 18+ months, three age profiles (0-15, 16-64, 65+), and a patient total per row. Specialties include Cardio-Thoracic Surgery, Accident and Emergency, Anaesthetics, Breast Surgery, Cardiology, Chemical Pathology, Child and Adolescent Psychiatry and Clinical (Medical) Genetics.

## Measures

| Measure | What it does |
| --- | --- |
| `lasted MON wating list` | Patient count for the latest month in context |
| `PY lasted MON wating list` | The same measure for the same month a year earlier |
| `AvG Wating List` | Average patients per specialty, case type and time band |
| `Medain Wating List` | Median of the same figure |
| `sumTCaseType` | Total patients for the selected case type |
| `Display AVG Or Medain` | The measure shown on the charts. It reads the calculation group, so the Average and Median buttons swap the number without a second set of visuals |

The average/median switch matters here: waiting lists are skewed, so a specialty with a few very long waits looks different under the two measures. The report shows the difference instead of picking one.

## Pages

**Patient info**

- Headline cards for the latest month on the waiting list, the same month last year, and the total in the selected period
- Stacked column chart of average or median patients by time band, split by age profile, which is where the shape of the backlog shows
- Line chart of total patients by year and case type
- Multi-row card of specialty values, one line per specialty group
- Slicers: Archive_Date range, Case_Type (Day Case, Inpatient, OutPatient), Specialty_Name
- Average and Median buttons driven by the calculation group, plus page navigation

**Details**

- Table at specialty, case type, time band and age profile level with the patient total
- KPI cards above the table, including the average and median figures side by side
- Slicers for Age_Profile, Specialty_Name and Time_Bands, so the table can be narrowed to one segment

**Tool Tip**

- A hidden page used as a report-page tooltip: a bar chart of patients by specialty plus a total card, shown when the reader hovers a specialty

## Design

A dark navy theme with teal and amber highlights, a fixed header band with the three cards, a filter panel on the left and navigation buttons at the top right. The Average and Median buttons sit in the header so the reader can see the measure they are looking at.

## How to open it

1. Install Power BI Desktop (free) on Windows.
2. Open `healthcare.pbix`. The data is stored inside the file, so no connection or refresh is needed.
3. Use the slicers on the left of `Patient info`, then the page buttons to move to `Details`.

## Files

| File | Contents |
| --- | --- |
| `healthcare.pbix` | The report: data model, measures, calculation group, two pages and a tooltip page |
| `Healthcare dataset.mp4` | Recorded walkthrough of the report, in the shared Drive folder |

---

Part of the [Ahmed Rabie data analysis portfolio](https://github.com/ahmedrabie2023/ahmed-portfolio).
