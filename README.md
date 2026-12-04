# 📊 Student Placement Management and Analytics

**Student Placement Management and Analytics Dashboard** is an interactive **Power BI data analytics and visualization project** designed to analyze student placement performance across departments, recruiting companies, applications, and interview rounds. It provides meaningful insights into placement rates, recruiter performance, salary packages, department-wise outcomes, and interview success rates through a comprehensive four-page dashboard.

---

## 📌 Project Overview

The dashboard focuses on the **2027 student batch** and provides a centralized view of placement activities using an interconnected dataset containing student, company, application, and interview information.

It helps placement coordinators, department heads, and academic institutions understand placement trends, evaluate recruiter performance, compare department-wise outcomes, and identify areas that require improvement.

---

## 🛠️ Tech Stack

### 📈 Data Visualization & Analytics

- **Tool:** Microsoft Power BI Desktop
- **Data Modeling:** Power BI Relationships
- **Calculation Language:** DAX (Data Analysis Expressions)
- **Data Transformation:** Power Query
- **Report Design:** Interactive charts, KPI cards, tables, and slicers
- **Theme:** Custom Corporate Blue Theme

### 📂 Data Management

- **Source:** Microsoft Excel (.xlsx)
- **Data Processing:** Power Query
- **Data Model:** Relational data model with four interconnected tables
- **Data Tables:** Students, Companies, Applications, and Interviews

---

## 🧱 Project Architecture

```text
Student_Placement_Analytics/
│
├── Dataset/
│   └── Student_Placement_Management_Upgraded_Dataset.xlsx
│
├── DAX_Measures/
│   └── Placement_Measures.dax
│
├── PowerBI_Theme/
│   └── Placement_Corporate_Blue_Theme.json
│
├── Screenshots/
│   ├── 01-overview.png
│   ├── 02-company-analysis.png
│   ├── 03-department-analysis.png
│   └── 04-interview-analysis.png
│
├── Student_Placement_Analytics_Dashboard.pbix
│
└── README.md
```

### Database Tables

The project uses four interconnected tables to maintain structured placement information.

| Table | Records | Description |
|---|---:|---|
| Students | 30 | Student details, departments, and academic information |
| Companies | 12 | Recruiter details, job roles, locations, and package information |
| Applications | 60 | Student applications and selection statuses |
| Interviews | 120 | Interview rounds, results, and candidate progress |

### Data Relationships

The Power BI data model uses active, single-direction relationships.

```text
Students (1) ─────────── (*) Applications
                              |
                              |
                              (1)
                              |
                              (*)
                          Interviews

Companies (1) ───────── (*) Applications
```

**Relationship Details:**

- `Students[StudentID]` → `Applications[StudentID]`
- `Companies[CompanyID]` → `Applications[CompanyID]`
- `Applications[ApplicationID]` → `Interviews[ApplicationID]`

---

## ✨ Key Features

- Interactive four-page Power BI dashboard.
- Real-time visual filtering through slicers within the report.
- Student placement performance tracking.
- Company-wise recruiter performance analysis.
- Department-wise placement comparison.
- Interview round and candidate outcome analysis.
- Dynamic KPI calculations using DAX.
- Interactive charts, tables, and visual comparisons.
- Custom corporate-blue dashboard theme.
- Centralized placement data analysis.

---

## 📊 Dashboard Pages & Features

The report contains four interactive pages designed to provide different perspectives on placement performance.

### 1️⃣ Overview Dashboard

Provides a high-level summary of overall placement performance.

**Key Performance Indicators:**

- Total Students: 30
- Total Applications: 60
- Selected Students: 12
- Placement Percentage: 40.0%
- Average Company Package: 6.39 LPA
- Highest Company Package: 8.50 LPA

**Visualizations:**

- Application status distribution.
- Department-wise placement percentage.
- Top recruiting companies.
- Company-wise applications vs selections.
- Overall placement performance summary.

### 2️⃣ Company Analysis Dashboard

Analyzes recruiter-wise placement performance and hiring activities.

**Key Features:**

- Total applications by company.
- Total selected applications.
- Highest company package.
- Company-wise selection performance.
- Recruiter comparison charts.
- Detailed company performance table.

**Company Details Include:**

- Company name.
- Job role.
- Location.
- Applications received.
- Students selected.
- Package offered (LPA).

### 3️⃣ Department Analysis Dashboard

Evaluates placement outcomes across different academic departments.

**Departments Covered:**

- AIDS
- CIVIL
- CSE
- ECE

**Key Features:**

- Department-wise student distribution.
- Placement percentage comparison.
- Selected vs unplaced students.
- Department performance table.
- Department-wise placement statistics.

### 4️⃣ Interview Analysis Dashboard

Provides detailed insights into interview performance and candidate progression.

**Key Features:**

- Total interview records.
- Cleared interview records.
- Interview clearance percentage.
- Round-wise interview funnel.
- Interview result distribution.
- Detailed interview records table.
- Round-wise candidate performance.

---

## 🖼️ Dashboard Output & Screenshots

The following screenshots showcase the four interactive Power BI report pages.

### 1️⃣ Overview Dashboard

Provides a consolidated view of placement statistics, including total students, placement percentage, average package, highest package, application status, and recruiter performance.

<img width="1326" height="746" alt="01-overview" src="https://github.com/user-attachments/assets/9f651444-a10b-44b7-b075-7f01b235b1e0" />


### 2️⃣ Company Analysis Dashboard

Displays recruiter-wise application statistics, student selections, package details, and company performance comparisons.

<img width="1326" height="746" alt="02-company-analysis" src="https://github.com/user-attachments/assets/6d428331-e9ae-4a46-86cb-2c77079c1868" />


### 3️⃣ Department Analysis Dashboard

Visualizes department-wise student distribution, placement outcomes, selection statistics, and placement percentage comparisons.

<img width="1326" height="746" alt="03-department-analysis" src="https://github.com/user-attachments/assets/425dc1d2-3eaf-4dc3-907a-593be551557c" />


### 4️⃣ Interview Analysis Dashboard

Presents interview-round statistics, candidate outcomes, interview clearance rates, and detailed interview records.

<img width="1326" height="746" alt="04-interview-analysis" src="https://github.com/user-attachments/assets/d590dcb8-3eaf-4c90-9dbf-895c8b2241ca" />

---

## 🧮 DAX Measures

The dashboard uses DAX (Data Analysis Expressions) to calculate important placement performance indicators.

The ten measures include:

1. Total Students
2. Total Applications
3. Selected Applications
4. Selected Students
5. Placement Percentage
6. Average Package
7. Highest Package
8. Total Interview Records
9. Cleared Interview Records
10. Interview Pass Rate

These measures dynamically respond to slicer selections and provide interactive analytical insights.

---

## 🎛️ Interactive Features

- Department-wise filtering.
- Company-wise filtering.
- Application status filtering.
- Interview round filtering.
- Interview result filtering.
- Interactive charts and tables.
- Dynamic KPI calculations.
- Cross-filtering between report visuals.
- Four-page report navigation.
- Multiple-value selection using Ctrl + Click.

---

## 🎨 Dashboard Design

The report follows a professional corporate-blue design with a consistent layout across all four pages.

**Design Elements:**

- 1600 × 900 report canvas.
- Navy-blue header.
- Left-side filter panel.
- KPI cards for important metrics.
- Consistent chart and table layouts.
- Custom Power BI JSON theme.
- Interactive page navigation.
- Organized visual hierarchy.

---

## 📈 Dataset Summary

The dashboard uses fictional demonstration data representing a 2027 student batch.

| Metric | Baseline Value |
|---|---:|
| Student Batch | 2027 |
| Total Students | 30 |
| Total Companies | 12 |
| Total Applications | 60 |
| Interview Records | 120 |
| Selected Students | 12 |
| Placement Percentage | 40.0% |
| Average Company Package | 6.39 LPA |
| Highest Company Package | 8.50 LPA |
| Interview Pass Rate | 35.8% |

**Note:**

- Package figures represent company-level package values, not individual student salary offers.
- The interview pass rate uses all 120 interview records in the denominator, including Pending and Not Conducted records.
- The dataset contains only one batch (2027), so batch-wise comparisons are not currently available.
- All student names and placement records are fictional demonstration data.

---

## ⚙️ Installation & Setup

### 1️⃣ Prerequisites

Install the following software:

- Microsoft Power BI Desktop.
- Microsoft Excel (for modifying the source dataset).

### 2️⃣ Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Student_Placement_Analytics
```

### 3️⃣ Open the Power BI Report

1. Open `Student_Placement_Analytics_Dashboard.pbix`.
2. Verify that the dataset is loaded correctly.
3. Navigate between the four report pages.
4. Interact with slicers, charts, and tables to explore placement insights.

The supplied PBIX contains the embedded data model and demonstration data. No external database or gateway is required for the included report.

### 4️⃣ Customize the Dashboard Theme

To reuse the corporate-blue theme:

1. Open Power BI Desktop.
2. Navigate to **View → Themes → Browse for themes**.
3. Select `Placement_Corporate_Blue_Theme.json`.
4. Apply the theme to your report.

### 5️⃣ Modify the Dataset

1. Open `Student_Placement_Management_Upgraded_Dataset.xlsx`.
2. Update the student, company, application, or interview records.
3. Maintain the existing column names and data types.
4. Load or refresh the data in Power BI.
5. Verify the relationships and report calculations.

---

## 🔍 Important Notes & Limitations

- The dataset contains fictional demonstration records.
- The report currently covers a single student batch (2027).
- Package figures represent company-level package information.
- Interview Pass Rate includes Pending and Not Conducted records in its denominator.
- Batch-wise comparisons require additional batch data.
- Individual student salary tracking is not currently implemented.
- Placement prediction functionality is not currently implemented.
- The dashboard is designed for placement analytics and demonstration purposes.

---

## 🚀 Future Enhancements

- Expand the dataset with multiple academic batches.
- Add individual student salary and offer tracking.
- Introduce student eligibility and placement-readiness analysis.
- Add multiple-offer analysis.
- Implement student-level placement prediction.
- Develop advanced recruiter performance comparisons.
- Integrate automated Excel data refresh workflows.
- Add historical placement trend analysis.
- Introduce student-level performance reports.

---

## 🧑‍💻 Author

**Vishnu Priya T K**

**B.E. Computer Science and Engineering**

GitHub: [Vishnupriya-TK](https://github.com/Vishnupriya-TK)

---

## ⭐ Show Your Support

If you find this project useful, consider giving the repository a ⭐ on GitHub. Your support helps improve and expand the project!

