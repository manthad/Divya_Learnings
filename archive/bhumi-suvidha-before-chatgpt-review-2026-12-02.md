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

This automated request preparation, execution, and result collection. Reproducibility here means retaining the inputs and run evidence; it does not guarantee identical model output on every rerun. Document and rule correctness still required a separate review. We did not measure a reliable percentage of time saved, and reruns can affect server-side state.

## Interview terminology

Use the term, then explain what you actually did with it.

| Technical term | Meaning and our project example |
| --- | --- |
| Data-driven testing / parameterization | Reuse the same test workflow with different inputs. We populated a common collection from applicant folders. |
| Test oracle | The independent basis for an expected result. We used original documents and identified rules. |
| Integration testing | Check connected components together, such as upload, extraction, analysis, and report retrieval. |
| Request chaining | Pass one API response into a later request, such as uploaded document references into analysis. |
| JWT authentication | Use a JSON Web Token to authenticate API requests for the application. |
| Preflight validation | Check inputs before execution, including files, checklist entries, sizes, and hashes. |
| Schema mapping | Map source fields into the API's named fields. A missing comparison mapping can hide a value that exists elsewhere. |
| Data normalization | Convert values into comparable forms, such as months to years or lakhs to rupees. |
| Semantic validation | Compare meaning and context, rather than requiring identical strings. |
| OCR | Optical character recognition. Read text from document images. |
| Structured extraction | Organize selected facts into named fields, while preserving their units and subjects. |
| Asynchronous processing | A submitted job finishes later. Assessment generation required status checks. |
| Bounded polling / timeout | Check status repeatedly with a stopping limit, rather than waiting forever. |
| Fail-fast behavior | Stop a run when a request or assessment fails, instead of continuing as though it succeeded. |
| Test artifacts | Saved inputs, responses, and reports used to investigate or reproduce a run. |
| Provenance / SHA-256 checksum | Track a result's source and exact file version. A checksum detects byte changes, not factual correctness. |
| Traceability | Connect a finding to its run, document page, rule, and expected and actual results. |
| Regression testing | Check whether a change fixes earlier failures or breaks previously passing checks. |
| Failure triage | Identify the earliest supported failure stage and its impact before assigning a cause. |
| False positive | A check reports an error incorrectly. Exact matching once labelled an address missing because of a space. |
| Test coverage | State what was actually checked. Visiting every page does not prove every value was validated. |
| Synthetic test data | Artificially created inputs, including fictional applicant samples. Simulated scans and font-generated handwriting remain approximations. |
| PII masking | Partly hide personally identifiable information in reviewer-facing reports. |

Two related terms need qualification. **Boundary-value analysis** was part of test guidance, without proof that every boundary was executed. **Idempotency** means repeated execution has the same intended effect as one execution; our runner did not establish this property because reruns can change server state.

A natural interview sentence is: "We used data-driven API testing with request chaining, preflight validation, bounded polling, and saved test artifacts. We used an independent test oracle and semantic validation to review correctness."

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

### How did you avoid reporting false bugs?

> A comparison script once labelled an address missing because of a space before a comma. Another value was present under a different structured entry but had no comparison mapping. We checked the saved response and separated formatting or mapping problems from actual extraction omissions.

### What experiment taught you something?

> We compared document-type settings on a selected applicant. Changing the type enabled structured fields without improving the comparable raw OCR result. That showed that reading text and organizing it into fields are separate behaviors. The result applied to that experiment, so we did not generalize it to every applicant.

Review verdicts remain Pass, Fail, Needs clarification, Not applicable, and Not tested. Reviewer reports mask sensitive identifiers and exclude credentials.

## Claims to keep accurate

The runner was implemented. A fully automatic validation workflow using the Codex SDK was proposed but not implemented. Saved-run checks do not establish full portal, performance, load, or security testing. Historical percentages used different scopes and should not be quoted as overall application accuracy.

## Current limits

The current default requires checking all readable raw OCR content; explicitly selected checks and OCR-presence reviews have narrower scopes. The structured schema may intentionally select fewer fields.

The workspace contains partial runs and reviews with different scopes. It does not establish complete testing of all applicants or the entire portal. Routine OCR accuracy and weighted percentages are not used in new reviews. External publication happens only within the requested scope.

## What to keep if the local project folder is deleted

Preserve a small reusable kit outside the project folder before deleting it. These are recommendations; no kit or sanitized copies have been created.

| Keep | How it helps another project |
| --- | --- |
| `applicant-runner/run.py`, `run.sh`, and `README.md` | Examples of collection generation, input validation, command-line execution, polling, and result saving. Adapt the domain mappings and request names. |
| A sanitized copy of the Postman collection | A starting point for request chaining and response assertions. Remove real IDs, URLs that grant access, and applicant values. |
| Testing and reporting requirements | Reuse the evidence, verdict, and report structure after removing Bhumi-specific rules. |
| One redacted example report and synthetic sample inputs | Show how expected results, actual results, sources, and verdicts fit together. |
| Selected comparison scripts | Reuse the approach to matching runs and calculating counts after removing applicant-specific paths and assumptions. |
| This Markdown note | A standalone explanation of the methods and interview examples. |

Keep original documents, manifests, saved responses, and detailed reports in a separate private archive if you need to prove or reproduce historical findings. This note cannot replace that evidence. Keep credentials in a password manager; the reusable kit should contain only a blank configuration example, not `.env`, tokens, or signed URLs.

## Final review status

Reviewed on 2 December 2026 against the message histories of 24 relevant prior active and archived project chats, plus the current runner and local requirements. One unrelated Safari-support chat in the folder was excluded.

The retained interview claims need no further chat lookup. Earlier nine-request instructions, exact-match scoring, and weighted metrics are treated as historical. The current runner has ten requests; automatic correctness review remained separate, and the SDK validation runner remained a proposal.

Unresolved business rules remain unresolved, and historical findings are not claims about today's deployed application. No API tests or live spreadsheet checks were performed for this note. The note explains the concepts without the chats; original evidence remains in the local workspace, and source links below are optional references.

## Optional local source references

- [Runner guide](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/applicant-runner/README.md)
- [Testing requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/TESTING_REQUIREMENTS.md)
- [Reporting requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/REPORTING_REQUIREMENTS.md)

