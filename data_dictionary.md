# Data Dictionary

This document describes the datasets, fields, transformation rules, and analytical features used in the **MTA Master's Admission Analysis 2026** project.

## 1. Data lineage

| Stage | File | Purpose | Grain |
|---|---|---|---|
| Raw | `data/raw/candidate_results_by_room.pdf` | Official candidate examination results grouped by examination room | One published candidate result per row |
| Raw | `data/raw/official_score_announcement.pdf` | Official admission cutoff announcement | One published specialization cutoff per row |
| Interim | `data/interim/candidates_extracted.csv` | Candidate records extracted from the source PDF | One candidate per row |
| Interim | `data/interim/cutoff_scores.csv` | Cutoff records extracted from the source PDF | One specialization per row |
| Processed | `data/processed/candidates_master.xlsx` | Consolidated workbook used as the notebook input | Candidate and cutoff lookup tables |

The notebook reads the processed workbook, normalizes the data, joins candidates to the cutoff lookup by `major_code`, and creates the analytical fields documented in Section 5.

---

## 2. Interim candidate data

**File:** `data/interim/candidates_extracted.csv`  
**Rows:** 111  
**Primary key:** `registration_no`

| Column | Stored type | Nullable | Description | Example / rule |
|---|---|---:|---|---|
| `registration_no` | String | No | Candidate registration number published in the examination results | `TH.0500` |
| `candidate_name` | String | No | Candidate's full name | `LƯƠNG ĐẮC AN` |
| `gen` | String | No | Published gender | `Nam`, `Nữ` |
| `dob` | String | No | Date of birth in day/month/year format | `01/06/1995` |
| `major` | String | No | Applied specialization code as extracted from the source | `KHMT`, `ATTT` |
| `sub1` | String | No | Score for examination subject 1; stored as text because absence is represented by `Bỏ` | Numeric text or `Bỏ` |
| `sub2` | String | No | Score for examination subject 2; stored as text because absence is represented by `Bỏ` | Numeric text or `Bỏ` |
| `prioritize` | Float | Yes | Published priority points, when available | Currently empty for all extracted rows |
| `room` | Integer | No | Examination room number | `1` to `5` |

### Candidate-data notes

- `registration_no` is unique across the 111 candidate records.
- `candidate_name` is not a unique identifier; different people may share a name.
- `dob` is parsed with `dayfirst=True` in the notebook.
- The literal value `Bỏ` in either subject field indicates absence from the examination.
- During preprocessing, nonnumeric values in `sub1` and `sub2` are converted to missing numeric values.
- Missing priority points are treated as `0` for score calculation.

---

## 3. Interim cutoff data

**File:** `data/interim/cutoff_scores.csv`  
**Rows:** 14  
**Grain:** One published specialization cutoff per row

| Column | Stored type | Nullable | Description | Example / rule |
|---|---|---:|---|---|
| `major_no` | Integer | No | Published major-group number | `8` |
| `major_name` | String | No | Name of the major group | `Khoa học máy tính` |
| `specialization_no` | Integer | No | Published specialization number | `11` |
| `specialization_name` | String | No | Name of the specialization | `Khoa học máy tính` |
| `cutoff_score` | Float | Yes | Numeric admission cutoff after parsing | `10.50` |
| `cutoff_raw` | String | No | Cutoff exactly as represented in the source document | `10,50` or `-` |

### Cutoff-data notes

- A hyphen (`-`) in `cutoff_raw` means that a numeric cutoff was not published.
- Such rows have a missing value in `cutoff_score`.
- The interim table does not contain `major_code`; the processed workbook adds it for joining to candidate data.

---

## 4. Processed workbook

**File:** `data/processed/candidates_master.xlsx`

### 4.1 Sheet: `candidates_master`

**Rows:** 111  
**Primary key:** `registration_no`

| Column | Stored type | Nullable | Description | Transformation from interim data |
|---|---|---:|---|---|
| `registration_no` | String | No | Candidate registration number | Retained unchanged |
| `candidate_name` | String | No | Candidate full name | Trimmed and standardized to uppercase in the notebook |
| `gen` | String | No | Candidate gender | Trimmed and standardized during preprocessing |
| `dob` | String | No | Published date of birth | Parsed to datetime in the notebook |
| `major_code` | String | No | Applied specialization code used as the join key | Renamed from interim field `major` |
| `sub1` | String / numeric text | No in workbook | Examination subject 1 result | Converted to numeric; `Bỏ` becomes missing |
| `sub2` | String / numeric text | No in workbook | Examination subject 2 result | Converted to numeric; `Bỏ` becomes missing |
| `prioritize` | Float | Yes | Priority points | Missing values are filled with `0` in analysis |
| `room` | Integer | No | Examination room number | Converted to nullable integer in analysis |

### 4.2 Sheet: `scores`

**Rows:** 15  
**Join key:** `major_code`

| Column | Stored type | Nullable | Description | Example / rule |
|---|---|---:|---|---|
| `major_code` | String | No | Specialization code mapped to candidate records | `KHMT`, `KTCĐT` |
| `major_no` | Integer | No | Published major-group number | `8` |
| `major_name` | String | No | Major-group name | `Khoa học máy tính` |
| `specialization_no` | Integer | No | Published specialization number | `11` |
| `specialization_name` | String | No | Specialization name | `Khoa học máy tính` |
| `cutoff_score` | Float | Yes | Numeric admission cutoff | Missing when no cutoff is published |
| `cutoff_raw` | String | No | Original cutoff representation | `10,50` or `-` |

The processed `scores` sheet contains 15 specialization-code rows because the published **Xây dựng dân dụng và công nghiệp** cutoff is mapped to both `DDCN` and `XDCD`, allowing every candidate code to join to the appropriate published cutoff.

---

## 5. Analytical fields created in the notebook

These fields are not stored in the input workbook. They are generated in `notebooks/01_mta_admission_analysis.ipynb`.

### 5.1 Candidate and examination fields

| Field | Analysis type | Nullable | Definition |
|---|---|---:|---|
| `age` | Nullable integer | Yes | Completed age on the reference date **28 June 2026**, calculated from `dob` using 365.2425 days per year and rounded down |
| `age_group` | Category | Yes | Age band: `Dưới 25`, `25–29`, `30–34`, `35–39`, `40–49`, or `Từ 50` |
| `score_complete` | Boolean | No | `True` when both `sub1` and `sub2` contain numeric scores |
| `is_absent` | Boolean | No | `True` when the original value of either subject is `Bỏ` |
| `valid_exam` | Boolean | No | `score_complete AND NOT is_absent` |
| `total_score` | Float | Yes | `sub1 + sub2`; missing unless both scores are available |
| `average_score` | Float | Yes | Arithmetic mean of `sub1` and `sub2` |
| `score_band` | Category | Yes | Total-score band: `Dưới 10`, `10 đến dưới 12`, `12 đến dưới 14`, `14 đến dưới 16`, `16 đến dưới 18`, or `Từ 18 trở lên` |

### 5.2 Admission-assessment fields

| Field | Analysis type | Nullable | Definition |
|---|---|---:|---|
| `cutoff_available` | Boolean | No | `True` when the matched specialization has a numeric `cutoff_score` |
| `eligible_for_assessment` | Boolean | No | `valid_exam AND cutoff_available` |
| `admission_score` | Float | Yes | `total_score + prioritize` for candidates with a valid exam; otherwise missing |
| `score_gap` | Float | Yes | `admission_score - cutoff_score` for candidates eligible for assessment |
| `result_status` | String | No | English processing status: `Passed`, `Failed`, `Cutoff unavailable`, `Absent`, or `Incomplete score` |
| `is_admitted` | Boolean | No | `True` when `result_status = Passed` |
| `admission_status` | String | No | Vietnamese display status mapped from `result_status` |
| `is_borderline` | Boolean | No | `True` when the candidate is eligible and `score_gap` is between `-1` and `1`, inclusive |
| `is_near_miss` | Boolean | No | `True` when status is `Không đạt` and `-1 <= score_gap < 0` |

### 5.3 Ranking and segmentation fields

| Field | Analysis type | Nullable | Definition |
|---|---|---:|---|
| `overall_rank` | Nullable integer | Yes | Rank by descending `admission_score` across all eligible candidates; ties use the minimum rank |
| `major_rank` | Nullable integer | Yes | Rank by descending `admission_score` within `major_code`; ties use the minimum rank |
| `major_candidate_count` | Nullable integer | Yes | Number of unique eligible candidates in the same `major_code` |
| `overall_percentile` | Float | Yes | Percentile rank of `admission_score` across all eligible candidates, from 0 to 100 |
| `major_percentile` | Float | Yes | Percentile rank of `admission_score` within the candidate's `major_code`, from 0 to 100 |
| `performance_segment` | Category | Yes | Percentile segment: `Bottom 50%`, `Top 50%`, `Top 25%`, or `Top 10%` |
| `candidate_segment` | String | No | Rule-based candidate group used in the dashboard and report |

### Candidate-segment rules

The notebook evaluates the rules in the order shown below; the first matching rule is assigned.

| Priority | Segment | Rule |
|---:|---|---|
| 1 | `Vắng thi` | `is_absent = True` |
| 2 | `Thiếu điểm` | `score_complete = False` |
| 3 | `Chờ điểm chuẩn` | `cutoff_available = False` |
| 4 | `Trượt sát điểm chuẩn` | `is_near_miss = True` |
| 5 | `Đạt sát điểm chuẩn` | Admitted and `0 <= score_gap <= 1` |
| 6 | `Top 10% ngành` | Admitted and `major_percentile >= 90` |
| 7 | `Đạt an toàn` | Admitted and `score_gap > 1` |
| 8 | `Không đạt` | Not admitted and `score_gap < -1` |
| 9 | `Khác` | No preceding rule matched |

---

## 6. Status values

| `result_status` | `admission_status` | Meaning |
|---|---|---|
| `Passed` | `Đạt` | Admission score is greater than or equal to the published cutoff |
| `Failed` | `Không đạt` | Admission score is below the published cutoff |
| `Cutoff unavailable` | `Chưa có điểm chuẩn` | Candidate has a valid exam, but no numeric cutoff is available |
| `Absent` | `Vắng thi` | At least one original subject result is marked `Bỏ` |
| `Incomplete score` | `Thiếu điểm` | The candidate is not marked absent but does not have both numeric subject scores |

---

## 7. Data-quality rules

The notebook applies the following validation checks:

- `registration_no` must be unique.
- The candidate row count must remain unchanged after preprocessing and joining.
- Every candidate `major_code` must match a row in the processed `scores` sheet.
- The candidate-to-score join must be many-to-one by `major_code`.
- Passed candidates must have `score_gap >= 0`.
- Failed candidates must have `score_gap < 0`.
- Every candidate eligible for assessment must have a nonmissing `admission_score`.
- Dates, numeric scores, major codes, duplicate identities, missing values, and cutoff availability are checked before analysis.

---

## 8. Missing-value conventions

| Value / representation | Interpretation |
|---|---|
| `Bỏ` in `sub1` or `sub2` | Candidate was absent; converted to a missing numeric score |
| Blank `prioritize` | No priority points recorded; filled with `0` for calculation |
| `-` in `cutoff_raw` | No numeric cutoff published |
| Missing derived rank or percentile | Candidate is not eligible for admission assessment |

