# SWYNEX Embedded Internship

## Task 01 – Define Interfaces

### 1. Project Description

This task focuses on defining and validating a basic interface for a simulated sensor monitoring system using CSV data.

The provided sample dataset is used to understand the input structure, identify sensor parameters, and perform basic input validation.

### 2. Objectives

- Understand the structure of the given sensor dataset.
- Identify the input fields and their purpose.
- Define basic interface validation rules.
- Test valid and invalid input records.
- Document the validation results with supporting evidence.

### 3. Project Structure

```text
TASK_01_INTERFACE_DEFINITION/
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

The task uses the provided CSV files:

- `practice-data.csv` – Contains sample sensor records.
- `data-dictionary.csv` – Describes the available fields and their values.
- `validation-template.csv` – Used to record validation test results.

The practice dataset contains the following fields:

| Field | Data Type (Proposed) | Description |
|---|---|---|
| `sample_id` | String | Unique sample identifier |
| `timestamp` | DateTime (ISO 8601) | Date and time of the record |
| `sensor` | String / Enum | Sensor type |
| `value` | Float | Sensor reading |
| `threshold` | Float | Reference threshold |
| `status` | String / Enum | Record status |

### 5. Working Procedure

1. Downloaded and examined the provided CSV files.
2. Imported the data into Google Sheets.
3. Identified the input fields using the data dictionary.
4. Defined basic validation rules.
5. Created additional synthetic test inputs.
6. Checked the validation results.
7. Recorded the results in the validation template.
8. Captured screenshots as evidence.

### 6. Validation and Testing

Three test cases were performed.

| Test Case | Description | Expected Result | Observed Result |
|---|---|---|---|
| T01 | Valid input | ACCEPT | ACCEPT |
| T02 | Missing `sample_id` | REJECT | REJECT |
| T03 | Non-numeric value (`ABC`) | REJECT | REJECT |

All three test cases produced the expected results.

### 7. Tools and Technologies

- Google Sheets
- CSV (Comma-Separated Values)
- Microsoft Word

### 8. Assumptions

- All six input fields are treated as required fields.
- The `value` and `threshold` fields are expected to contain numeric values.
- Sensor measurement units are not specified in the supplied data dictionary. Any units mentioned in the interface specification are assumptions.
- Additional test inputs are synthetic examples created for validation.

### 9. Limitations

- Testing was performed using CSV data.
- No physical sensors or microcontroller were connected.
- Validation is limited to the defined input checks.

### 10. Results

The interface fields and basic validation rules were documented successfully.

Three test cases were performed:

- One valid input was accepted.
- Two invalid inputs were rejected.

All test cases passed.

### 11. Screenshots and Evidence

The following screenshots are included as supporting evidence:

- `synthetic_test_inputs.png` – Shows the test inputs and validation results.
- `validation_results.png` – Shows the completed validation template.

### 12. Main Documentation

Refer to `SWYNEX_Task01_Interface_Specification.docx` for the detailed interface specification.
