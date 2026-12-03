# Bhumi Suvidha project summary and learnings

Prepared on 2 December 2026 from the current local workspace.

Project location: `/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha`

## What the project is about

Bhumi Suvidha supports the review of industrial land-allotment applications associated with UPSIDA. Applicants provide form details and supporting documents. The assessment workflow extracts document content, organizes relevant facts, compares evidence with application details, and produces findings and scores.

This workspace contains the testing materials for that workflow. It holds applicant exports, documents, an API collection runner, saved responses, review evidence, and reporting instructions. The application backend source code is maintained elsewhere.

The central testing question is whether an assessment uses the submitted evidence correctly, applies the applicable rules, and explains its conclusions consistently.

## What we have

| Component | What it contains and why it matters |
| --- | --- |
| `AGENTS.md` | Project conventions, privacy boundaries, evidence rules, and instructions for maintaining the workspace. |
| `TESTING_REQUIREMENTS.md` | The current draft validation method for inputs, OCR, structured extraction, assessment findings, scoring, integrations, and rendered results. |
| `REPORTING_REQUIREMENTS.md` | The current draft report formats, evidence requirements, publication rules, and verification checks. |
| `TESTING.md` | Historical instructions. New reviews follow the newer requirements where they supersede this file. |
| `applicant-runner/` | A Python runner and shell entry point that prepare and optionally execute a ten-request Postman collection through Newman. |
| `reference-files/` | The Postman collection, scope document, Phase 2 rules discussion, and applicant QA validation guide. |
| `applicants/` | Applicant-specific source records, portal snapshots, document manifests, submitted files, and available analysis runs. |
| `outputs/` | Dated OCR reviews, source comparisons, rule-coverage work, and applicant clarification reports. |
| `report-revisions/` | Earlier report versions and scripts used for comparisons and calculations. |
| `archive/` | Earlier OCR experiments, document variants, exports, and collected assessments. |

The local inventory contains 30 applicant folders with source records. The export README records 30 applications visible on 29 October 2026, with 100 downloaded PDFs out of 101 listed documents. It also records a missing download and portal database errors, so the export does not prove that every portal application was captured.

Original export counts and current active-document counts describe different snapshots. Some folders preserve original documents separately. Saved run folders also vary in completeness; a generated collection alone does not prove successful execution or review.

## How the workflow fits together

The review traces information through these stages:

```text
Applicant form and original documents
                 |
                 v
Raw OCR text
                 |
                 v
Structured extraction
                 |
                 v
Assessment findings and calculations
                 |
                 v
Initial and final HTML reports
                 |
                 v
Detailed review evidence and reviewer summary
```

This is a review model. A separate OCR-test response is not proof that a later assessment consumed that exact response. Run artifacts or a documented contract must establish that connection.

The runner prepares applicant-specific inputs and uses the following collection sequence:

1. Start a test case.
2. Generate an application JWT for API authentication.
3. Upload PDFs.
4. Request raw OCR and structured extraction.
5. Submit the analysis.
6. Retrieve analysis JSON.
7. Download the initial analysis HTML.
8. Request the final assessment without UPSIDA delivery.
9. Poll for assessment completion.
10. Download the final assessment HTML.

Collection generation and execution have separate confirmations. Generation saves `collection.json` and `details.json` in a timestamped run folder. Execution attempts to save `ocr.json`, `analysis.json`, `analysis.html`, and `final-assessment.html`. Failures can leave partial output.

## Concepts used and what they teach us

### OCR and structured extraction

OCR turns document content into machine-readable text. Structured extraction places selected information into named fields, such as investment, employment, or net worth.

These stages need separate checks. A number can be correct in raw OCR and wrong in a structured financial field. Checking only the final report can hide where the discrepancy first appeared.

The default OCR review covers all readable source content, including omissions, labels, tables, prose, and legible handwriting. The structured schema can intentionally select a smaller set of fields. Its contract determines which omissions are expected and which require investigation.

### Source evidence and provenance

Provenance means knowing which source produced a result. A review identifies the applicant, application ID, run, document variant, and available upload evidence.

SHA-256 hashes help establish whether two files contain the same bytes. Matching filenames alone is insufficient. An original PDF, an image-based copy, and a simulated scan must remain distinguishable when comparing results.

### Semantic comparison and unit normalization

A useful comparison checks meaning and context as well as text. Numeric `805` and `805.00` can agree when both refer to the same area and unit. Changed identity digits or a financial amount scaled by 100 are material discrepancies.

The runner converts some costs from lakhs to rupees and experience from months to years. For example, ₹25 lakh becomes ₹2,500,000, and 24 months becomes two years. Testing must verify both the value and the intended unit.

Missing, zero, unreadable, and uncertain values have different meanings. An unavailable value must not become a guessed zero.

### API automation and asynchronous processing

Postman defines the requests and response checks. Newman executes the collection from the command line. Python prepares applicant-specific payloads, checks documents, starts Newman, and saves selected responses.

Final assessment generation is asynchronous, so the runner polls for completion. Polling is bounded to 60 attempts, with a two-second request delay. A successful HTTP response alone does not establish that document processing or assessment generation succeeded.

### Input validation and controlled execution

Before generation, the runner checks document paths, PDF headers, sizes, hashes, checklist entries, and the presence of a project profile. It maps project-profile documents to `DPR` and other PDFs to `OTHER`.

These checks help detect incorrect test inputs before submission. They do not establish that every page is readable or every extracted value is correct. API execution can affect server-side state for the application ID, which is why saved-evidence review and execution remain separate actions.

### Business-rule and scoring validation

The review connects a finding to both a document fact and an identified rule. Relevant topics include entity-specific documents, financial periods, investment, employment, production timelines, experience, and land eligibility.

Scoring checks recalculate marks independently and test thresholds, caps, units, rounding, and totals. Exact boundary values matter when a rule says “greater than” rather than “greater than or equal to.”

The supplied rules contain unresolved conflicts, including some large-plot scoring and eligibility descriptions. The requirements remain drafts. A review records the selected rule baseline and preserves unresolved interpretations instead of treating one interpretation as settled policy.

### Traceability and failure attribution

Each check connects the source document and page, expected result, returned value, rule, verdict, and next action. Stable Check IDs connect detailed evidence to shorter summaries.

A discrepancy may first appear in input preparation, OCR, structured extraction, assessment, scoring, rendering, integration, or workflow execution. Evidence determines the attributed stage. If the stage cannot be established, it remains undetermined.

### Test verdicts and uncertainty

| Verdict | Meaning |
| --- | --- |
| Pass | Evidence and a settled rule support the observed behavior. |
| Fail | Evidence and a settled rule contradict the observed behavior. |
| Needs clarification | A source conflict, unreadable fact, or unresolved rule prevents a conclusion. |
| Not applicable | The requirement does not apply, with a recorded reason. |
| Not tested | Required evidence, access, or execution is unavailable, or the check remains unfinished. |

Application status and test verdict are separate. If an application contains a mismatch and the system correctly flags it, the mismatch-detection check passes.

### Regression testing and comparable measurements

Regression testing compares behavior across saved runs. A fair comparison uses the same source variants, fields, pages, stages, and expectations, and includes both fixes and new failures.

Routine OCR accuracy and weighted run percentages are excluded from new reviews. An explicitly requested selected-check percentage must state its denominator and scope. It cannot establish whole-document or whole-application correctness.

### Reporting and privacy

The reporting design keeps detailed local evidence and a shorter reviewer summary. The proposed standard review files are `review-context.json`, `report.csv`, and `review-summary.csv`. The current runner does not generate these automatically.

External publication occurs within the requested destination and scope. Written values, counts, and formulas need verification. Reviewer-facing reports mask sensitive identity and bank numbers, and exclude credentials and signed upload URLs.

## Work represented in the workspace

The dated output folders show work on important-value and full-content OCR comparisons, applicant document reviews, rule-input coverage, and issue-wise applicant clarifications. Revision folders preserve earlier reporting layouts and comparison calculations.

Their presence shows that evidence and reports have been produced. It does not establish that all 30 applicants received complete OCR, scoring, assessment, integration, and portal testing. Each report's scope and evidence determine what can be claimed.

## Main learning

Reliable assessment testing requires more than checking whether an API returns a response. We need to establish the exact input, verify extracted meaning, apply an identified rule, recalculate results, and preserve evidence for the verdict. Uncertainty must remain visible so reviewers can distinguish a confirmed defect from missing evidence or an unresolved requirement.

## Sources for this summary

This summary is based on local documentation, the current runner, the collection request names, and a folder inventory. No APIs were executed and no applicant findings were revalidated while preparing it.

- [Project instructions](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/AGENTS.md)
- [Testing requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/TESTING_REQUIREMENTS.md)
- [Reporting requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/REPORTING_REQUIREMENTS.md)
- [Runner documentation](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/applicant-runner/README.md)
- [Runner implementation](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/applicant-runner/run.py)
- [Applicant export provenance](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/applicants/README.md)

Requirements checked; no changes needed. This document summarizes the current process and does not change it.
