<div align="center">

# AfyaBora | Kilifi Baseline Health Survey Analytics

**Turning raw community health survey data into reliable baseline indicators and decision-ready insights.**

![Project](https://img.shields.io/badge/Project-Data%20Analytics-176B87)
![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20Power%20BI%20%7C%20DAX-2F6F9F)
![Status](https://img.shields.io/badge/Type-Training%20Project-4C956C)

</div>

---

## Project overview

The Afya Bora Kilifi Programme is a fictional programme working across 14 wards in five sub-counties of Kilifi County. A baseline household survey was conducted before programme implementation. The project brief describes an export containing **2,613 raw submissions across 76 columns**, collected through KoboCollect.

The challenge is to turn the unchecked export into a clean, documented and analysed dataset that can help programme stakeholders understand baseline conditions, identify gaps between locations and population groups, and plan where support is most needed.

## The problem

The organisation has survey data, but the raw export has not yet been fully checked and translated into evidence. Data quality issues, inconsistent entries, missing values and the use of different questionnaire versions can affect the reliability of reported indicators.

The central project question is:

> How can raw KoboToolbox data become a clean, documented dataset and a decision-ready report that establishes baseline values for key health indicators and shows which areas and groups need the most support?

## Project objectives

- Inspect the raw survey export and document data-quality issues.
- Clean the data and maintain a record of changes.
- Validate records using range and logical checks.
- Calculate baseline indicators using appropriate denominators.
- Compare results across sub-counties, wards and respondent groups.
- Present findings through visualisations and an executive dashboard.
- Support reporting and evidence-based programme planning.

## Project resources

| Folder | Contents |
|---|---|
| `01 Problem Statement` | Project brief and problem statement presentation |
| `02 Dataset` | Raw Kilifi baseline survey CSV export |
| `03 Calculated Columns` | Power BI calculated-column DAX reference |
| `04 DAX And Measures` | Executive dashboard measures and DAX reference |
| `05 Dashboard` | Power BI dashboard file (`.pbix`) |

## Tools and technologies

- **Microsoft Power BI** — data modelling, visualisation and dashboard development.
- **DAX** — calculated columns and analytical measures.
- **CSV** — source survey data format.
- **Excel** — supporting data inspection and preparation where applicable.

## Analytical areas

The project brief identifies key areas for baseline analysis, including:

- Maternal health and antenatal care.
- Facility delivery.
- Child immunisation.
- Healthcare access and distance to facilities.
- Mosquito net use.
- Food insecurity.
- Programme awareness and participation.
- Differences across sub-counties, wards and respondent groups.

The supplied DAX references include calculations for age groups, distance categories, eligibility flags, ANC 4+ visits, mosquito net use, food insecurity, programme awareness and participation, alongside dashboard measures.

## How to use this repository

1. Start with the presentation in `01 Problem Statement`.
2. Review the source data in `02 Dataset`.
3. Read the calculated-column reference in `03 Calculated Columns`.
4. Read the measures reference in `04 DAX And Measures`.
5. Open `05 Dashboard/Afyaboradashboard.pbix` using Power BI Desktop.

**Note:** The DAX documentation includes validation notes and pending items. Confirm source response categories, data types, missing-value conventions and denominator rules before treating any indicator as final.

## Repository structure

```text
AfyaBoraResouces/
│
├── 01 Problem Statement/
│   └── Kilifi_Baseline_Survey_Problem_Statement_Tool_Neutral.pptx
│
├── 02 Dataset/
│   └── Kilifi_Baseline_Survey_Raw_Data.csv
│
├── 03 Calculated Columns/
│   └── Kilifi_Baseline_Survey_Calculated_Columns.docx
│
├── 04 DAX And Measures/
│   └── Kilifi_Baseline_Survey_Metrics_Measures.docx
│
├── 05 Dashboard/
│   └── Afyaboradashboard.pbix
│
└── README.md
```

## Data privacy and responsible use

This is a fictional training-project scenario. Before making this repository public, inspect the raw CSV and dashboard for personal, confidential or identifiable information. Do not publish sensitive respondent-level records. If the source data contains such information, replace it with a properly anonymised or synthetic dataset, or keep the repository private.

## Project deliverables

The supplied resource pack includes the project brief, raw dataset, DAX calculated-column guide, DAX measures guide and Power BI dashboard file. A separate cleaning log, cleaned dataset and written findings report are not included in this resource pack.

---

<div align="center">

**AfyaBora | Kilifi Baseline Health Survey Analytics**

*Data • Analysis • Evidence • Better decisions*

</div>
