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

## Testing methods to explain in interviews

| Method | How we used it |
| --- | --- |
| Data-driven API testing | Reused one collection with each applicant's form values and documents instead of manually editing every request. |
| Integration testing | Checked the API sequence, including authentication, upload, extraction, analysis, and result retrieval. |
| Independent expected results | Used original documents and identified rules as the answer key, rather than trusting the generated assessment. |
| Stage-by-stage comparison | Compared source, raw OCR, structured fields, and displayed results to identify where a discrepancy first appeared. |
| Semantic validation | Compared meaning, units, periods, and table relationships. Accepted harmless formatting differences such as `805` versus `805.00`. |
| Rule and score validation | Recalculated applicable marks and totals. Kept unclear rules unresolved instead of guessing an expected score. |
| Regression testing | Compared the same checks and source versions across saved runs, including both fixes and new failures. |
| Document-format checks | Inspected text and image layers and used scan variants to investigate extraction behavior. Simulated scans were kept distinguishable from originals. |
| Evidence-based reporting | Linked findings to pages, rules, run IDs, and saved responses, with concise summaries for reviewers. |

Boundary-value analysis was also part of the review guidance: check values below, exactly at, and above a scoring threshold. Describe this as a test-design technique; the records do not establish that every boundary case was executed.

## How we made repeated testing easier

- One command can select one applicant or walk through the applicant folders, with confirmation for each valid applicant.
- A shared collection and automatic field mapping reduce repeated request editing and unit conversion.
- File, checklist, and hash checks catch input problems before execution.
- Automatic polling reduces manual status checking, and timestamped folders keep repeated results separate.
- Saved responses allow re-review and report changes without another API call when the evidence is sufficient. Reuse requires matching the document version and review scope.
- Common review instructions and report layouts make findings easier to compare across applicants.

From the project directory:

```sh
# Select one applicant folder
./applicant-runner/run.sh <applicant-folder>

# Walk through applicants with individual confirmations
./applicant-runner/run.sh
```

This automated request preparation, execution, and result collection. Document and rule correctness still required a separate review. We did not measure a reliable percentage of time saved, and reruns can affect server-side state.

## Interview answers you can adapt

### Tell me about the project

> I worked on testing Bhumi Suvidha, which assesses industrial land applications using form data and supporting documents. We checked document extraction, business rules, scores, and final reports. We used a Python runner with Postman and Newman for repeatable API execution, then reviewed saved outputs against original evidence. This helped us separate extraction problems from interpretation or scoring problems.

### How did you reduce repetitive testing work?

> We reused one collection and populated it from applicant folders. The runner checked inputs, mapped values, handled unit conversions, waited for completion, and saved each run separately. That reduced repeated setup and manual result collection. We could also investigate saved responses without rerunning the service, while keeping correctness review separate.

### What is a useful defect example?

> In a historical financial-document comparison, raw OCR captured an amount correctly, but structured extraction scaled it 100 times too high. Comparing stages showed that the discrepancy appeared during structured interpretation. The lesson was to verify units and intermediate outputs, even when the original text had been read correctly.

This is a historical finding, not a claim that the defect remains in the current application or that we fixed the backend.

### How did you handle unclear requirements?

> Some documents gave total employment while the scoring rule needed direct employment. We recorded the available value and requested clarification instead of assuming the counts were equivalent. We used the same approach for conflicting rules and financial periods, allowing independent checks to continue.

### What experiment taught you something?

> We compared document-type settings on a selected applicant. Changing the type enabled structured fields without improving the comparable raw OCR result. That showed that reading text and organizing it into fields are separate behaviors. The result applied to that experiment, so we did not generalize it to every applicant.

Review verdicts remain Pass, Fail, Needs clarification, Not applicable, and Not tested. Reviewer reports mask sensitive identifiers and exclude credentials.

## Claims to keep accurate

The runner was implemented. A fully automatic validation workflow using the Codex SDK was proposed but not implemented. Saved-run checks do not establish full portal, performance, load, or security testing. Historical percentages used different scopes and should not be quoted as overall application accuracy.

## Current limits

The workspace contains partial runs and reviews with different scopes. It does not establish complete testing of all applicants or the entire portal. Routine OCR accuracy and weighted percentages are not used in new reviews. External publication happens only within the requested scope.

## Project references

- [Runner guide](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/applicant-runner/README.md)
- [Testing requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/TESTING_REQUIREMENTS.md)
- [Reporting requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/REPORTING_REQUIREMENTS.md)

## Chat references for the interview examples

Reviewed active and archived project chats alongside the current runner and requirements. These links cover the main examples above.

- [Applicant analysis collection runner - Original](thread://01a188d3-2ae8-7a23-b9c8-6adce1356ec6?hostId=local)
- [Compare DPR extraction outputs](thread://01a19c16-6b43-7d41-b0fc-29c644ad90cd?hostId=local)
- [Map scoring rule data gaps](thread://01a216bd-c90e-70c2-b8a7-c028087a45d3?hostId=local)
- [Plan full application testing](thread://01a1a9a7-230f-7520-94e2-4816c88ab2ad?hostId=local)
- [Create Codex applicant analysis SDK](thread://01a1a5ec-4554-7733-a6dd-55fd9e1a3245?hostId=local)
