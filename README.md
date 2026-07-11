# ClinVar Molecular Variant Analytics Pipeline

## Project Overview

This project uses public ClinVar variant summary data to build a molecular variant analytics workflow using **Databricks**, **Spark SQL**, and **Power BI**.

The goal of this project was to simulate a molecular diagnostics-style analytics pipeline by ingesting, cleaning, transforming, summarizing, and visualizing public genetic variant data.

The final report analyzes:

* Clinical significance categories
* ClinVar review status distribution
* Variant type distribution
* Gene-level pathogenic variant burden
* Gene-level VUS burden
* Conflicting interpretation burden
* A project-defined gene priority score

This project connects molecular diagnostics concepts with practical data engineering, analytics, and BI reporting skills.

---

## Tools Used

* Databricks Free Edition
* Apache Spark / Spark SQL
* Python
* SQL
* Power BI Desktop
* CSV exports
* GitHub
* Public ClinVar variant summary data

---

## Dataset

The dataset used for this project is the public ClinVar variant summary file:

```text
variant_summary.txt.gz
```

Source:

```text
NCBI ClinVar
https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz
```

The raw ClinVar file is **not included** in this repository because of file size. The Databricks notebook can be rerun by downloading the public ClinVar file and uploading it into the Databricks project volume.

---

## Repository Structure

```text
clinvar-molecular-variant-analytics
│
├── README.md
│
├── notebooks
│   ├── ClinVar_Variant_Explorer.ipynb
│   └── ClinVar_Variant_Explorer.html
│
├── powerbi
│   └── ClinVar_Databricks_PowerBI_Project.pbix
│
├── exports
│   ├── powerbi_clinsig_distribution.csv
│   ├── powerbi_review_status.csv
│   ├── powerbi_variant_type.csv
│   └── powerbi_gene_priority.csv
│
├── screenshots
│   ├── page1_clinvar_overview.png
│   ├── page2_gene_priority_dashboard.png
│   ├── page3_gene_detail_table.png
│   └── page4_project_notes.png
│
└── docs
    └── project_summary.md
```

---

## Project Workflow

The project workflow was divided into two major parts:

1. **Databricks data pipeline**
2. **Power BI reporting dashboard**

### Databricks Workflow

1. Downloaded public ClinVar `variant_summary.txt.gz` data from NCBI.
2. Uploaded the compressed ClinVar file into a Databricks Unity Catalog volume.
3. Loaded the tab-delimited `.gz` file using Spark.
4. Inspected the raw schema and row counts.
5. Created a cleaned variant-level table.
6. Created simplified clinical significance buckets.
7. Built gene-level summary tables.
8. Calculated pathogenic, VUS, benign, and conflicting interpretation counts.
9. Created percentage-based metrics.
10. Created a project-defined gene priority score.
11. Exported dashboard-ready CSV files for Power BI.

### Power BI Workflow

1. Imported curated CSV exports from Databricks.
2. Built overview charts for clinical significance, review status, and variant type.
3. Built gene-level visualizations for pathogenic burden, VUS burden, and priority score.
4. Created a searchable gene detail table.
5. Added a project notes page explaining methodology, scoring logic, and limitations.
6. Added navigation buttons between report pages.

---

## Databricks Tables Created

| Table                           | Purpose                                                             |
| ------------------------------- | ------------------------------------------------------------------- |
| `clinvar_variant_clean`         | Cleaned variant-level ClinVar records                               |
| `clinvar_variant_bucketed`      | Variant-level records with simplified clinical significance buckets |
| `clinvar_gene_summary`          | Initial gene-level summary table                                    |
| `clinvar_gene_summary_bucketed` | Gene-level summary using simplified classification buckets          |
| `clinvar_gene_priority`         | Gene-level table with percentages and priority score                |
| `powerbi_gene_priority`         | Export table for Power BI gene-level dashboard                      |
| `powerbi_clinsig_distribution`  | Export table for clinical significance distribution                 |
| `powerbi_review_status`         | Export table for review status distribution                         |
| `powerbi_variant_type`          | Export table for variant type distribution                          |

---

## Clinical Significance Bucketing

The original ClinVar `ClinicalSignificance` field contains many detailed labels. For dashboarding purposes, the classifications were simplified into project-defined buckets:

| Bucket                         | Description                                                        |
| ------------------------------ | ------------------------------------------------------------------ |
| `Pathogenic/Likely Pathogenic` | Records containing pathogenic or likely pathogenic classifications |
| `Benign/Likely Benign`         | Records containing benign or likely benign classifications         |
| `VUS`                          | Records containing uncertain significance                          |
| `Conflicting`                  | Records with conflicting classifications                           |
| `Other`                        | Records that did not fit the above simplified categories           |

These buckets were created for exploratory analytics and visualization. They are not intended to replace ClinVar’s original classification labels.

---

## Gene Priority Score

A project-defined priority score was created to rank genes by ClinVar variant burden and interpretation complexity.

The formula used was:

```text
priority_score = pathogenic_count * 3 + vus_count * 2 + conflicting_count * 2
```

### Score Components

| Component                            | Weight | Reason                                                              |
| ------------------------------------ | -----: | ------------------------------------------------------------------- |
| Pathogenic / likely pathogenic count |      3 | Higher weight because these records are more clinically significant |
| VUS count                            |      2 | Reflects uncertainty and interpretation burden                      |
| Conflicting count                    |      2 | Reflects disagreement or classification complexity                  |

The priority score is an exploratory analytics metric only. It is **not** a clinical decision-making tool and is not a validated scoring model.

---

## Power BI Report Pages

The final Power BI report contains four pages.

---

### Page 1: ClinVar Overview

This page provides a high-level overview of the ClinVar dataset.

Visuals include:

* Total ClinVar records
* Number of simplified clinical significance buckets
* Number of review status categories
* Number of variant type categories
* ClinVar records by clinical significance
* ClinVar records by review status
* ClinVar records by variant type

Screenshot:

![ClinVar Overview](screenshots/page1_clinvar_overview.png)

---

### Page 2: Gene Priority Dashboard

This page focuses on gene-level analytics.

Visuals include:

* Genes in priority table
* Total variant records
* Total pathogenic / likely pathogenic records
* Total VUS records
* Top genes by priority score
* Top genes by pathogenic / likely pathogenic records
* Top genes by VUS records
* Scatter plot comparing pathogenic percentage vs. VUS percentage

Screenshot:

![Gene Priority Dashboard](screenshots/page2_gene_priority_dashboard.png)

---

### Page 3: Gene Detail Table

This page provides a searchable detail table for gene-level review.

Features include:

* Gene search slicer
* Gene-level counts
* Pathogenic percentage
* VUS percentage
* Conflicting percentage
* Priority score
* Conditional formatting for quick review

Screenshot:

![Gene Detail Table](screenshots/page3_gene_detail_table.png)

---

### Page 4: Project Notes

This page documents the methodology and limitations of the project.

It includes:

* Project workflow
* Priority score formula
* Limitations
* Dataset and tool summary

Screenshot:

![Project Notes](screenshots/page4_project_notes.png)

---

## Key Metrics

The project calculates the following metrics:

| Metric                               | Description                                                    |
| ------------------------------------ | -------------------------------------------------------------- |
| `total_variant_count`                | Total ClinVar records per gene                                 |
| `pathogenic_likely_pathogenic_count` | Count of pathogenic or likely pathogenic records               |
| `vus_count`                          | Count of variants of uncertain significance                    |
| `benign_likely_benign_count`         | Count of benign or likely benign records                       |
| `conflicting_count`                  | Count of conflicting interpretation records                    |
| `pathogenic_percentage`              | Pathogenic / likely pathogenic count divided by total variants |
| `vus_percentage`                     | VUS count divided by total variants                            |
| `conflicting_percentage`             | Conflicting count divided by total variants                    |
| `priority_score`                     | Project-defined weighted score                                 |

---

## Skills Demonstrated

This project demonstrates the following skills:

* Public dataset ingestion
* Working with compressed TSV files
* Databricks notebook development
* Spark SQL transformation
* SQL aggregation and filtering
* Data cleaning and bucketing
* Gene-level feature engineering
* Exporting curated datasets for BI reporting
* Power BI dashboard development
* Card, bar chart, scatter plot, table, and slicer visuals
* Dashboard navigation
* Data storytelling for molecular diagnostics data
* Translating molecular lab concepts into analytics workflows

---

## How to Reproduce This Project

### 1. Download the ClinVar file

Download the public ClinVar variant summary file:

```text
variant_summary.txt.gz
```

From:

```text
https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz
```

### 2. Upload the file into Databricks

Create a schema and volume similar to:

```text
workspace.clinvar_project
/Volumes/workspace/clinvar_project/clinvar_files/
```

Upload:

```text
variant_summary.txt.gz
```

### 3. Run the Databricks notebook

Open and run:

```text
notebooks/ClinVar_Variant_Explorer.ipynb
```

The notebook will:

* Load the ClinVar file
* Clean the data
* Create classification buckets
* Build gene-level summary tables
* Generate Power BI export tables

### 4. Export CSV files

Export the Power BI-ready CSV files:

```text
powerbi_clinsig_distribution.csv
powerbi_review_status.csv
powerbi_variant_type.csv
powerbi_gene_priority.csv
```

### 5. Open the Power BI report

Open:

```text
powerbi/ClinVar_Databricks_PowerBI_Project.pbix
```

If needed, update the CSV file paths in Power BI to match your local folder.

---

## Limitations

This project is for exploratory analytics only and is not intended for clinical interpretation, diagnosis, or patient-care decision-making.

Important limitations:

* ClinVar records reflect submitted interpretations and may include duplicate, overlapping, or updated submissions.
* Clinical significance can change over time as new evidence becomes available.
* Some genes have high record counts because they are heavily tested or commonly submitted, not necessarily because they are more biologically important.
* The simplified clinical significance buckets are project-defined and may not capture all nuance in the original ClinVar labels.
* The gene priority score is an artificial ranking metric created for analytics practice.
* The score is not a validated clinical model.
* Counts are based on ClinVar records, not patient prevalence or disease incidence.
* Review status should be considered when interpreting classification confidence.

---

## Portfolio Summary

This project combines molecular diagnostics domain knowledge with practical data analytics tools. It demonstrates how public genomic variant data can be transformed into a structured analytics workflow using Databricks and then presented in Power BI for reporting and exploration.

The project is designed to show skills relevant to:

* Clinical data analytics
* Molecular diagnostics informatics
* Bioinformatics-adjacent analytics
* Healthcare data reporting
* Business intelligence development
* Databricks and Spark SQL workflows

---

## Disclaimer

This project is for educational and portfolio purposes only. It is not intended for clinical use, medical decision-making, diagnosis, treatment, or patient care.
