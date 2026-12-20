# SWYNEX Embedded Internship

## Task 01 – Define Interfaces

> All data in this repository is synthetic or fictional practice data. No real client, student or customer records are used.

### 1. Project Description

This task defines and validates a basic interface for a simulated sensor monitoring system using CSV data. The supplied practice dataset is used to understand the input structure, document the fields and proposed units, and check basic input validity.

### 2. Objectives

- Understand the structure of the given sensor dataset.
- Identify the input fields and their purpose.
- Specify the virtual sensor interface and units.
- Define basic interface validation rules.
- Test valid and invalid input records.
- Document the validation results with supporting evidence.

### 3. Project Structure

```text
SWYNEX-Define-interfaces/
│
├── practice-data.csv
├── data-dictionary.csv
├── validation-template.csv
│
├── SWYNEX_Task01_PracticeData.xlsx
├── SWYNEX_Task01_Validation.xlsx
│
├── SWYNEX_Task01_Interface_Specification.docx
├── README.md
│
└── Evidence/
    ├── synthetic_test_inputs.png
    └── validation_results.png
```

### 4. Input Data

- `practice-data.csv` – 24 sample sensor records (original input, unchanged).
- `data-dictionary.csv` – describes the available fields.
- `validation-template.csv` – the validation template, completed with the test results.

| Field | Data Type (Proposed) | Description |
|---|---|---|
| `sample_id` | String | Unique sample identifier |
| `timestamp` | DateTime (ISO 8601) | Date and time of the record |
| `sensor` | String / Enum | Sensor type: voltage, current or temperature |
| `value` | Number | Sensor reading |
| `threshold` | Number | Reference threshold |
| `status` | String / Enum | Record status: open, pending or closed |

### 5. Units (Proposed Assumptions)

The supplied data dictionary does not state units. The following units are proposed assumptions for the virtual sensors:

| Sensor | Proposed unit for `value` and `threshold` |
|---|---|
| voltage | volt (V) |
| current | milliampere (mA) |
| temperature | degree Celsius (°C) |

The `value` and `threshold` of one record use the same unit. The units are not used in the validation checks.

### 6. Working Procedure

1. Downloaded and examined the provided CSV files.
2. Imported the data into Google Sheets (`SWYNEX_Task01_PracticeData.xlsx`).
3. Identified the input fields using the data dictionary and recorded the assumptions.
4. Defined the validation rules: all six fields must be present, and `value` and `threshold` must be numeric.
5. Created three test inputs in the `Synthetic_Tests` sheet of `SWYNEX_Task01_Validation.xlsx`.
6. Used a formula in the `validation_result` column to return ACCEPT or REJECT. The `reason` column is a written explanation.
7. Recorded expected and observed results in the validation template.
8. Captured screenshots as evidence.

### 7. Validation and Testing

| Test | Description | Expected | Observed | Result |
|---|---|---|---|---|
| T01 | Valid input (values of SAMPLE-0001, labeled as test data SAMPLE-TEST-001) | ACCEPT | ACCEPT | PASS |
| T02 | Missing required field: `sample_id` is empty | REJECT | REJECT | PASS |
| T03 | Constraint violation: `value` contains `ABC` instead of a number | REJECT | REJECT | PASS |

T02 and T03 are synthetic inputs created for testing. Evidence: `Evidence/synthetic_test_inputs.png` and `Evidence/validation_results.png`.

### 8. How to Reproduce

1. Open `SWYNEX_Task01_Validation.xlsx` and go to the `Synthetic_Tests` sheet.
2. Column G (`validation_result`) contains a formula that returns ACCEPT or REJECT.
3. Change an input cell, for example type `ABC` in `value` or clear `sample_id`, and check that column G changes to REJECT. Restore a valid value and it returns to ACCEPT.
4. Compare the results with `validation-template.csv` and the screenshots in `Evidence/`.

### 9. Tools and Technologies

- Google Sheets (formulas)
- CSV (Comma-Separated Values)
- Microsoft Word

### 10. Assumptions

- All six input fields are treated as required.
- `value` and `threshold` must contain numeric values.
- Units are proposed assumptions (see section 5) because the data dictionary does not state them.
- Test inputs T02 and T03 are synthetic examples created for validation.

### 11. Limitations

- Testing was performed on CSV data in a spreadsheet. No physical sensor or microcontroller was connected.
- The checks cover required fields and numeric values only. Timestamp format, allowed `sensor` and `status` values, and value ranges are not checked.
- Only three test cases were run.
- The `reason` column in `Synthetic_Tests` is typed text, not calculated.

### 12. Results

The interface fields, proposed units and basic validation rules were documented. One valid input was accepted and two invalid inputs were rejected. All three test cases passed.

### 13. Main Documentation

See `SWYNEX_Task01_Interface_Specification.docx` for the detailed interface specification.
