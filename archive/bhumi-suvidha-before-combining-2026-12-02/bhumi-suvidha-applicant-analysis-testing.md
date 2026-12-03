# Bhumi Suvidha: applicant analysis testing notes

Study notes based on the four project chats and the project files, 2 November 2026. The examples describe the state of those reviews at the time; they are not a certification of current application quality.

## What we tested

Bhumi Suvidha takes an applicant's form details and supporting documents, analyzes them, and produces an assessment with document findings and scores. The testing question was: does the final assessment faithfully represent the submitted evidence and apply the appropriate scoring rules?

The work followed this path:

1. Export applicant details and documents from the staging portal.
2. Prepare and optionally run an applicant-specific Postman collection against the analysis service.
3. Inspect the saved assessment against the original documents and applicable rules.
4. Record evidence, discrepancies, unresolved questions, and review metrics in CSV reports and a shared spreadsheet.

The runner executes analysis requests. The later validation is a separate, read-only review of saved artifacts and does not call application APIs.

## 1. Build a trustworthy test dataset

The portal export captured 30 visible application records in separate applicant folders. Each folder includes a displayed assessment snapshot, source information, downloaded documents, and a document checklist manifest with file sizes and SHA-256 hashes. A hash provides a way to detect later file changes; it does not prove a file's contents are correct.

The inbox listed 101 uploads and 100 were downloaded. One listed item opened a viewer without a download link. The portal also displayed database errors, so the export cannot establish whether the inbox omitted applications. These gaps belong in the test record: a dataset can be internally organized and still be incomplete at its source.

**Concept: provenance and completeness.** Keep the source, application identifier, file inventory, unavailable items, and capture limitations with the test data. Preserve the original files so that a reviewer can return to the evidence.

## 2. Run the workflow reproducibly

The applicant runner validates each folder and asks whether to generate an applicant-specific collection. After generation, it asks separately whether to execute it; both prompts default to no. The generated files can therefore be inspected before any upload or analysis. A run has its own timestamped directory with the collection, mapped details, and, on success, JSON and HTML outputs.

The collection contains nine ordered requests. The runner polls for completion with a bounded retry limit and stops on a request failure, failed assessment, or timeout. It validates checklist entries, PDF signatures, sizes and hashes, maps known fields, omits missing values, and converts units where required. Slash-separated application references are converted to hyphens for API requests, while the source reference is preserved. The reported 404 was consistent with slashes being interpreted as URL path separators; the diagnosis was not proof of the server's internal routing.

**Concept: reproducible integration testing.** A saved input, collection, run identifier and outputs make it possible to reconstruct what was tested. Separate preparation from execution, especially when an API call uploads documents or can affect server state. Validate conversions and omissions because errors in test input can be mistaken for errors in the application.

## 3. Establish the expected answer

A reviewer reads the application, every relevant source PDF page, the final assessment, and the reference rules. Scanned pages may need rendering and visual inspection. For each check, capture the document and page, the fact visible there, the assessment's statement, and a verdict.

This human-reviewed evidence is the **test oracle**: the basis for deciding what the output should be. Record the rule version and whether its effective date or interpretation is uncertain. A missing document does not by itself prove a negative fact, and a visible signature or printed UDIN does not establish authenticity. Use `Review` where the source, rule or required external verification is unresolved.

**Concept: traceability.** A finding should let someone independently navigate from a claim in the HTML to the exact source page and rule. Record correct results too, not only defects, so the reviewed denominator is meaningful.

## 4. Test the assessment in layers

| Layer | Question | Example |
| --- | --- | --- |
| Input and document coverage | Are the expected files and pages available and readable? | Record the inaccessible upload and unreadable pages rather than assuming success. |
| Field representation | Does the HTML's stated value match the readable source? | Compare employment, power, investment and dates, including units and decimals. |
| Document interpretation | Does the report correctly identify what a document contains? | A DPR may contain a means-of-finance table even when the HTML calls it unclear. |
| Rule and score | Does the correct rule produce the marks shown? | Recalculate each criterion, then reconcile the total and threshold. |
| Cross-source consistency | Do the form, documents and summary agree? | Investigate a certificate with different amounts in words and figures. |
| Report and external checks | Does the report accurately describe uncertainty and skipped checks? | A skipped GST, MCA or history check must not be presented as verified. |

Check individual source values even when the final score matches. Two different values can fall in the same scoring band, producing the same marks. A displayed value may also come from the application form rather than the uploaded document.

The reviews found examples of missed information: one assessment did not recognize a visible CA net-worth certificate; another flagged documented employment and power values as missing. Other cases required review because a DPR contained conflicting experience figures, investment components did not reconcile, or figures and words disagreed. These are case findings, not a measured failure rate for all applicants.

## 5. Measure carefully

The project used two separate measures, plus coverage. Neither establishes raw OCR accuracy.

### Weighted assessment-output agreement

For each resolved review check, assign importance. Score checks use the maximum marks for that criterion; document and form-comparison checks use a fixed weight of 5. External-service availability, OCR-measurement observations, and non-applicable checks carry zero weight.

```text
Weighted agreement = correct resolved weight / (correct weight + incorrect weight)
Review coverage    = resolved positive weight / total eligible positive weight
```

Exclude `Review` from agreement but include its positive weight in eligible coverage. If nothing is resolved, leave agreement blank. For example, if 70 weight points are correct, 30 incorrect, and 50 unresolved, agreement is 70/100 = 70%, while coverage is 100/150 = 66.7%. Report both. This is a weighted check score; repeated checks can draw on the same source, and its weights are a project convention rather than a universal accuracy standard.

### Observable field agreement

Compare each field the HTML actually exposes with a human-read source. Where the HTML explicitly claims a readable field is missing, that claim can be incorrect. If the HTML makes no individual claim and does not show the field, mark it `Not observable`. Keep `Review`, `Not assessed`, and `Not applicable` distinct.

```text
Field agreement = correct field comparisons / (correct + incorrect field comparisons)
Field review coverage = resolved applicable review rows / applicable review rows
```

The project's coverage denominator includes rows marked Correct, Incorrect, Review, Not assessed or Not observable, and excludes Not applicable. It is checklist-row coverage, not page coverage or the proportion of every possible field. A grouped row counts once, so split fields where practical and avoid double-counting. A small resolved sample produces a provisional percentage.

### Why this is not raw OCR accuracy

An incorrect final answer could originate in OCR, document classification, extraction, rule logic, a form-data fallback, or presentation. Without saved OCR text and page-processing logs, the final HTML alone cannot isolate the cause or prove all pages were processed. Page coverage would require evidence of processed pages divided by submitted pages. Character error rate and word error rate would require aligned reference transcriptions and OCR output. The reference material discussed OCR confidence and coverage but did not define an agreed acceptance threshold or completed measurement procedure. Do not invent one.

## 6. Record and communicate the results

The shared review uses one row per check with the application and run IDs, check, exact HTML criterion, source and page, system result and marks, reviewed marks, verdict, comments, weight, document format, and field comparison. The pair of application ID and run ID identifies a run. Reports are saved as `report.csv` beside the assessment and also recorded in the shared **All Runs** sheet. Check for existing rows before appending, keep a blank row between runs, verify formulas against independent counts, and read back the result. CSV snapshots and the sheet can diverge after manual edits.

The workbook also has applicant and OCR review dashboards. They summarize visible, reviewed comparisons; dashboard percentages must retain the coverage and metric limitations. A reviewed total should remain pending when scoring checks are unresolved. A `Correct` verdict on an assessment's appropriate "Needs review" warning does not authenticate the underlying document.

The initial four-applicant review and subsequent reviews for two more applicants demonstrate the method. Some items remained unresolved, including policy interpretation and conflicting evidence. Earlier figures and counts in the chats are point-in-time snapshots and should not be presented as current totals without checking the live workbook.

## 7. A repeatable review checklist

1. Identify the applicant and run; inventory source files, missing uploads, output artifacts, and rule version.
2. Read all submitted pages and record source locations. Render scans where text extraction is insufficient.
3. Compare critical fields individually, including missing values, units, decimal places and identities.
4. Recalculate each applicable score from source evidence and the rule. Reconcile the total and threshold.
5. Check document completeness, contradictions, signatures, external checks and consistency of the final report.
6. Assign Correct, Incorrect or Review with evidence and next action. Do not turn uncertainty into a zero or a pass.
7. Compute agreement and coverage separately; independently check the arithmetic and flag limited samples.
8. Save the CSV, append the run once to the shared sheet, and verify both. Protect personal and financial information.

For broader testing, add cases at scoring boundaries, missing documents, poor scans, conflicting evidence and variations in document format. These are proposed additional tests; the cited reviews of saved runs do not by themselves establish that all such cases were executed. For future OCR diagnosis, save raw OCR output, page-processing status, model/version information, and human transcriptions for a representative sample.

## Project references

- [Testing procedure](../Work/Kenpath/bhumi-suvidha/TESTING.md)
- [Applicant runner instructions](../Work/Kenpath/bhumi-suvidha/applicant-runner/README.md)
- [Applicant export notes](../Work/Kenpath/bhumi-suvidha/applicants/README.md)
- [Applicant run review workbook](https://docs.google.com/spreadsheets/d/19QuCyDXT8bwQD4-QINmu_xJHYExpkUlfUJ8sTSkaaEo/edit)
- Chats: [Plan applicant analysis testing](thread://01a18ae5-bfd1-7b30-85ff-5db849aefc1c?hostId=local), [Create applicant analysis runner](thread://01a188d3-2ae8-7a23-b9c8-6adce1356ec6?hostId=local), [Create applicant analysis reports](thread://01a18bf5-351a-70f3-9c88-79c74b2e6dce?hostId=local), [Export applicant data and documents](thread://01a188bd-2115-72e0-bc3e-a87ec713ff98?hostId=local).
