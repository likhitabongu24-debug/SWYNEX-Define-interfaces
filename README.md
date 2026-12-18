# SensorLink Interface Lab – Task 01

**Internship task:** Define Interfaces  
**Domain:** Embedded Systems  
**Organization:** Swynex Technologies

## 1. Objective

This project defines a virtual sensor-data interface for a simulated sensor monitoring system. It documents the input fields, data types, proposed units, validation rules, assumptions, and test scenarios.

## 2. Project files

- `Task01_Interface_Spec_and_Validation.xlsx` – Interface specification, proposed sensor units, validation scenarios, and input audit.
- `practice-data.csv` – Original practice dataset supplied for the task.
- `data-dictionary.csv` – Supplied field definitions.
- `mock-input.json` – Mock JSON input used for practice.
- `README.md` – Project overview and reproduction notes.

> Keep the workbook filename as it appears when you upload it. If it includes the word `final`, that is okay.

## 3. Interface fields

| Field | Purpose |
|---|---|
| `sample_id` | Unique identifier for a sample |
| `timestamp` | Date and time when the sample was recorded |
| `sensor` | Sensor category |
| `value` | Measured numeric value |
| `threshold` | Comparison limit for the measurement |
| `status` | Sample/status label |

## 4. Sensor categories and units

The supplied data contains `temperature`, `voltage`, and `current` sensor categories.

The following units are **proposed assumptions**, not confirmed units from the supplied data dictionary:

- Temperature: degrees Celsius (`°C`)
- Voltage: volts (`V`)
- Current: amperes (`A`)

The `value` and `threshold` fields should use the same unit for a given sensor category. Confirm these units with the task reviewer before treating them as final interface requirements.

## 5. Validation scenarios

The workbook documents these validation scenarios:

1. **Normal input:** A complete record with all required fields and supported sensor category should be accepted.
2. **Missing value:** A record with the `value` field missing should be rejected or flagged as invalid.
3. **Unsupported sensor:** A record using an unsupported sensor category such as `pressure` should be rejected or flagged for review.

Expected and observed outcomes, along with evidence, should be recorded in the workbook's Validation sheet after the checks are run. Do not mark a test as passed unless it has actually been executed.

## 6. Input audit and assumptions

The practice dataset contains 24 records and 6 fields. The audit recorded in the workbook checks record/field counts, duplicate sample IDs, missing cells, sensor categories, and status values.

No physical operating ranges or authoritative sensor units were supplied in the data dictionary. Therefore, this project does not invent minimum/maximum operating ranges.

## 7. Reproduction steps

1. Keep the supplied source files unchanged.
2. Open the Excel workbook and review the `Interface Spec`, `Sensor Units`, `Validation`, and `Input Audit` sheets.
3. Use the validation scenarios above to check normal, missing-input, and unsupported-sensor cases.
4. Record the actual observed result and evidence for each test in the workbook.
5. Keep any additional test records clearly labelled as synthetic.

## 8. Limitations

- This is a practice specification based on synthetic/sample data.
- It does not connect to physical sensors or production systems.
- Proposed units require confirmation.
- Physical sensor ranges and hardware-specific behaviour are outside the supplied task data.
