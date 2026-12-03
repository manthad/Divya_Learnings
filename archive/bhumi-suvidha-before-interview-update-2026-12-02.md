# Bhumi Suvidha

Updated: 2 December 2026

## What it is

Bhumi Suvidha reviews industrial land-allotment applications associated with UPSIDA. It uses applicant form details and supporting documents to produce findings and scores.

Our workspace supports testing this process: checking whether the system reads documents correctly, applies the right rules, and produces reliable reports.

## What we have

| Item | Purpose |
| --- | --- |
| Applicant data | 30 exported applicant records, document checklists, source PDFs, and available run results. |
| Reference documents | Scope, business rules, and QA guidance. Some rules still need clarification. |
| Applicant analysis runner | Python and shell scripts that prepare and run API requests using Postman and Newman. |
| Review reports | Document comparisons, confirmed issues, scoring checks, and clarification notes. |
| Project instructions | Current testing and reporting requirements, plus archived experiments and earlier reports. |

## How it works

```text
Applicant form + documents
          ↓
OCR text + structured fields
          ↓
Analysis + scoring
          ↓
JSON + HTML results
          ↓
Review against original documents and rules
```

## Applicant analysis runner

The runner automates requests and saves results. Checking whether those results are correct is a separate review.

1. Checks the applicant folder, document checklist, PDF headers, file sizes, and hashes.
2. Maps form values into the API format and converts units where needed.
3. Asks separately to generate the collection and to execute it.
4. Runs ten requests covering authentication, uploads, extraction, analysis, and final assessment.
5. Polls until the assessment finishes or the attempt limit is reached.
6. Saves results in a timestamped `analysis-runs/` folder. Failed runs may have incomplete files.

| Saved file | Contains |
| --- | --- |
| `collection.json` | Prepared API requests. |
| `details.json` | Mapped applicant input. |
| `ocr.json` | Raw OCR and structured extraction response. |
| `analysis.json` | Analysis response. |
| `analysis.html`, `final-assessment.html` | Initial and final rendered results. |

## Key concepts we used

| Concept | Simple meaning and example |
| --- | --- |
| OCR | Reads document content into text. Check missing content as well as wrong text. |
| Structured extraction | Places selected facts into named fields, such as employment or net worth. |
| API automation | Postman defines requests, Newman runs them, and Python prepares inputs and saves outputs. |
| Polling | Repeatedly checks whether background processing has finished. |
| File hashes | Help confirm that a result belongs to the exact document version. |
| Unit conversion | Keeps values comparable. For example, 24 months equals two years. |
| Rule validation | Checks requirements, thresholds, calculations, and marks against an identified rule. |
| Traceability | Connects each finding to its document page, rule, and saved result. |
| Regression testing | Compares the same checks across runs to identify fixes and new failures. |

## How we review results

- Compare original documents with OCR, structured fields, analysis, and displayed results.
- Check identity, amounts, units, dates, table relationships, missing content, and score totals.
- Record **Pass**, **Fail**, **Needs clarification**, **Not applicable**, or **Not tested**, with evidence.
- Keep detailed evidence locally and provide a shorter reviewer summary.
- Mask sensitive identifiers and exclude credentials from reports.

A correctly raised application warning is a test pass. Missing evidence is not proof of zero or failure. A successful API response does not prove that the assessment is correct.

## Current limits

The workspace contains partial runs and reviews with different scopes. It does not establish complete testing of all applicants or the entire portal. Routine OCR accuracy and weighted percentages are not used in new reviews. External publication happens only within the requested scope.

## Project references

- [Runner guide](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/applicant-runner/README.md)
- [Testing requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/TESTING_REQUIREMENTS.md)
- [Reporting requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/REPORTING_REQUIREMENTS.md)
