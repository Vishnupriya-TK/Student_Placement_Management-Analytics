# Student Placement Analytics Dashboard

An interactive, four-page Power BI Desktop report built on the Student Placement
Management dataset. The report covers batch 2027 placement performance across
students, recruiters, departments, and interview rounds.

## Deliverable

| File | Purpose |
| --- | --- |
| `Student_Placement_Analytics_Dashboard.pbix` | The finished, ready-to-open Power BI report |
| `Dataset/Student_Placement_Management_Upgraded_Dataset.xlsx` | Source workbook (Students, Companies, Applications, Interviews) |
| `DAX_Measures/Placement_Measures.dax` | The ten measures used by the report |
| `PowerBI_Theme/Placement_Corporate_Blue_Theme.json` | Corporate-blue report theme |
| `Screenshots/` | Page previews of the delivered report |

Open the `.pbix` directly in Power BI Desktop. No external data source or
gateway is required; the model is self-contained inside the file.

## Report pages

The report uses a 1600 x 900 canvas with a navy header, a left filter rail, KPI
cards, and chart/table cards. Page tabs are at the bottom of the report canvas.

| Page | Focus |
| --- | --- |
| 1. Overview | Headline placement KPIs and cross-company summary |
| 2. Company Analysis | Recruiter-wise applications, selections, and packages |
| 3. Department Analysis | Department distribution and placement outcomes |
| 4. Interview Analysis | Round-wise funnel, outcomes, and pass rates |

### 1. Overview

<img width="1326" height="746" alt="01-overview" src="https://github.com/user-attachments/assets/b45f9015-61ef-404b-936d-d108d18c54f2" />



Headline KPIs (30 students, 40.0% placement, 6.39 LPA average package, 8.50 LPA
highest package), application status split, placement rate by department, top
recruiters, and applications vs selections by company.

### 2. Company Analysis

<img width="1326" height="746" alt="02-company-analysis" src="https://github.com/user-attachments/assets/fcf9164a-ec52-4fdf-a4a4-fd4c6ed17fcc" />


Recruiter-level KPIs (60 applications, 12 selections, 8.50 LPA highest
package), a company performance table with role, location, application,
selection, and package details, plus a company comparison chart.

### 3. Department Analysis

<img width="1326" height="746" alt="03-department-analysis" src="https://github.com/user-attachments/assets/3a39b708-8ad3-493f-9cac-5936b14339d2" />


Department distribution (students by department), placement outcomes,
a department performance table, and a placement-rate comparison across AIDS,
CIVIL, CSE, and ECE.

### 4. Interview Analysis

<img width="1326" height="746" alt="04-interview-analysis" src="https://github.com/user-attachments/assets/bfee5541-6a98-4642-ae57-6b73ce71f85a" />


Interview funnel by round, result split, pass-rate KPIs (120 records, 43
cleared, 35.8%), and a detailed interview records table.

## Using the report

- Use the **page tabs** at the bottom of the canvas to move between the four pages.
- Each page has its own **filter rail** with the slicers relevant to that page:
  department, company, application status, interview round, and interview result.
- Use **Ctrl+click** on a slicer to select multiple values.
- Slicer selections filter the cards, charts, and tables on the current page.

## Data model

Four tables with active, single-direction relationships:

- `Students[StudentID]` (1) -> `Applications[StudentID]` (*)
- `Companies[CompanyID]` (1) -> `Applications[CompanyID]` (*)
- `Applications[ApplicationID]` (1) -> `Interviews[ApplicationID]` (*)

Row counts: 30 students, 12 companies, 60 applications, 120 interview records.

## Key measures

- Total Students, Total Applications, Selected Applications, Selected Students
- Placement Percentage = Selected Students / Total Students
- Average Package, Highest Package (company-level package in LPA)
- Total Interview Records, Cleared Interview Records, Interview Pass Rate

Baseline values with no slicers applied: 30 students, 60 applications,
12 selected students, 40.0% placement, 6.39 LPA average package, 8.50 LPA
highest package, 35.8% interview pass rate.

## File structure

```
Student_Placement_Analytics - Copy/
├─ Student_Placement_Analytics_Dashboard.pbix
├─ Dataset/
│  └─ Student_Placement_Management_Upgraded_Dataset.xlsx
├─ DAX_Measures/
│  └─ Placement_Measures.dax
├─ PowerBI_Theme/
│  └─ Placement_Corporate_Blue_Theme.json
├─ Screenshots/
│  ├─ 01-overview.png
│  ├─ 02-company-analysis.png
│  ├─ 03-department-analysis.png
│  └─ 04-interview-analysis.png
└─ README.md
```

## Notes

- Package figures are the company-level `Package_LPA` values, not individual
  student offers.
- Interview Pass Rate uses all 120 interview records in the denominator,
  including Pending and Not Conducted rounds.
- The supplied dataset contains a single batch (2027), so batch comparisons are
  not meaningful until more batch data is added.
- All names and records are fictional demonstration data.

## Rebuilding

The report already contains the data model and all measures. To reuse the look
in another report, import `PowerBI_Theme/Placement_Corporate_Blue_Theme.json`
via **View > Themes > Browse for themes**. The measure definitions in
`DAX_Measures/Placement_Measures.dax` match the measures stored in the model.
