# MTA Master's Admission Analysis 2026

A reproducible data-analysis project based on the **2026 master's admission results published by the Military Technical Academy (MTA / Học viện Kỹ thuật Quân sự)**.

The project converts publicly released admission documents into an analysis-ready dataset, validates data quality, evaluates admission outcomes, benchmarks candidate performance, builds an executive dashboard, and automatically generates a PDF report.

![MTA admission analysis dashboard](assets/dashboard_overview.png)

## Project objectives

- Build a traceable pipeline from official source documents to analytical outputs.
- Clean and validate candidate scores, attendance status, major codes, and cutoff scores.
- Evaluate admission outcomes at school and specialization levels.
- Rank and segment candidates using score, percentile, and cutoff-distance metrics.
- Compare an individual candidate with the overall cohort and their selected specialization.
- Produce reusable visualizations and an automated PDF report.

## Key findings

- **111** candidates registered for the examination.
- **107** candidates completed valid examinations.
- **102** candidates met an available published cutoff.
- The admission rate among assessed candidates was **95.33%**.
- The average total examination score was **14.07**, with a median of **14.25** and a maximum of **19.00**.
- Computer Science had **24** registered candidates; **23** completed valid examinations, and all assessed candidates met the available cutoff.

## Data pipeline

```mermaid
flowchart LR
    A[Official PDF documents] --> B[Extracted CSV tables]
    B --> C[Processed Excel workbook]
    C --> D[Data validation and cleaning]
    D --> E[Feature engineering]
    E --> F[Analysis and visualization]
    F --> G[Dashboard and PDF report]
```

The notebook uses `data/processed/candidates_master.xlsx` as its main input. Raw PDFs and interim CSV files are retained to preserve data lineage and make the analysis auditable.

## Analysis scope

- Schema, data-type, and missing-value validation
- Duplicate candidate detection
- Score-range and date validation
- Major-code and cutoff-score consistency checks
- Attendance and examination-completion classification
- Admission-score and cutoff-gap calculation
- School-wide and within-major ranking
- Overall and within-major percentile calculation
- Candidate performance segmentation
- Major, gender, and age-group comparisons
- Executive KPI dashboard
- Individual candidate benchmarking
- Automated landscape PDF report generation

## Repository structure

```text
mta-admission-analysis/
├── assets/
│   └── dashboard_overview.png
├── data/
│   ├── raw/
│   │   ├── candidate_results_by_room.pdf
│   │   └── official_score_announcement.pdf
│   ├── interim/
│   │   ├── candidates_extracted.csv
│   │   └── cutoff_scores.csv
│   └── processed/
│       └── candidates_master.xlsx
├── docs/
│   └── data_dictionary.md
├── notebooks/
│   └── 01_mta_admission_analysis.ipynb
├── reports/
│   └── mta_admission_analysis_report.pdf
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Main analytical fields

The notebook creates several derived features, including:

| Field | Description |
|---|---|
| `valid_exam` | Indicates whether both examination scores are complete and the candidate was not absent |
| `total_score` | Sum of the two examination subject scores |
| `admission_score` | Total examination score plus priority points |
| `score_gap` | Difference between the admission score and the applicable cutoff |
| `result_status` | Passed, failed, absent, incomplete, or cutoff unavailable |
| `overall_rank` | Candidate rank across all eligible candidates |
| `major_rank` | Candidate rank within the selected specialization |
| `overall_percentile` | Candidate percentile across the assessed cohort |
| `major_percentile` | Candidate percentile within the selected specialization |
| `candidate_segment` | Rule-based group such as borderline pass, near miss, or top 10% of major |

Detailed field definitions and transformation rules are available in [`docs/data_dictionary.md`](docs/data_dictionary.md).

## Technology stack

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- openpyxl
- ReportLab
- JupyterLab

## Run locally

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd mta-admission-analysis
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the analysis

```bash
jupyter lab
```

Open `notebooks/01_mta_admission_analysis.ipynb` and run all cells from top to bottom.

The notebook uses relative paths, so it should be launched from the repository environment without changing file locations.

## Outputs

- **Dashboard:** `assets/dashboard_overview.png`
- **Processed dataset:** `data/processed/candidates_master.xlsx`
- **Complete analysis:** `notebooks/01_mta_admission_analysis.ipynb`
- **Generated report:** `reports/mta_admission_analysis_report.pdf`
- **Data documentation:** `docs/data_dictionary.md`

## Data quality controls

The workflow verifies that:

- Candidate registration numbers are unique.
- Candidate counts remain unchanged after preprocessing and joining.
- Every candidate major code maps to the processed cutoff table.
- The candidate-to-cutoff join is many-to-one.
- Passed candidates have a nonnegative cutoff gap.
- Failed candidates have a negative cutoff gap.
- Every candidate eligible for assessment has a valid admission score.

## Data note

The repository contains admission-result data released publicly in the supplied source documents. The project retains the original documents and extracted tables for transparency and reproducibility. Source data and documents remain subject to the original publisher's terms.

## Author

**Lê Nguyên Phương Linh**  
Data Engineer / Data Analyst

## License

The project code is released under the [MIT License](LICENSE).
