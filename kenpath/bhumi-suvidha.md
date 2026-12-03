# Bhumi Suvidha: learning and interview notes

Reviewed: 2 December 2026.

## Project and workflow

Bhumi Suvidha assesses UPSIDA industrial land applications using form details and supporting documents. Our QA checked document reading, rules, scores, and reports.

The workspace held 30 exported applicant records, checklists, source PDFs, available runs, reference rules, review reports, and a Python/shell runner using Postman and Newman. Some rules and reviews remained incomplete.

**Memory flow:** `Form + documents → raw OCR → structured fields → analysis/scoring → JSON + HTML → independent review`.

OCR reads text. Structured extraction organizes selected facts. A correctly read number can still be interpreted or scored incorrectly.

## What the runner does

1. Checks applicant folders, document checklist, PDF headers, sizes, and hashes.
2. Maps form values to API fields and converts units.
3. Requests separate confirmation for collection generation and execution.
4. Runs ten requests covering authentication, uploads, extraction, analysis, and final assessment.
5. Polls for completion with a stopping limit.
6. Saves each run in a timestamped `analysis-runs/` folder. Failed runs can be partial.

| Artifact | Contains |
| --- | --- |
| `collection.json` | Prepared requests. |
| `details.json` | Mapped applicant inputs. |
| `ocr.json` | Raw OCR and structured extraction response. |
| `analysis.json` | Analysis response. |
| `analysis.html`, `final-assessment.html` | Initial/final rendered results. |

```sh
# From the project directory: choose one applicant
./applicant-runner/run.sh <applicant-folder>
# Or walk through applicants with individual confirmations
./applicant-runner/run.sh
```

**Remember:** the runner automates request preparation, execution, and saving. Correctness review is separate. Matching saved inputs makes runs comparable, but model responses need not be identical; reruns can change server state.

## Testing concepts

| Term | What it means here |
| --- | --- |
| Data-driven testing / parameterization | Reuse one collection with different applicants. |
| Integration testing / request chaining | Test connected stages and pass earlier results, such as upload references, to later requests. |
| JWT authentication | Use a JSON Web Token for API authentication. |
| Preflight validation / fail-fast | Check files and inputs before a run; stop on failures rather than continue as if successful. |
| Test oracle | Original documents plus identified rules provide independent expected results. |
| Schema mapping | Put source fields into the API's expected fields. A missing mapping can hide an available value. |
| Normalization / semantic validation | Compare meaning, units, periods, and tables. `805` and `805.00` can agree; lakhs/rupees or months/years need conversion. |
| OCR / structured extraction | Read document text / organize selected information into fields. Their expected coverage differs. |
| Asynchronous processing / bounded polling | A job finishes later; check status repeatedly with a timeout/attempt limit. |
| Provenance / SHA-256 / artifacts | Retain exact input versions and saved results. A hash detects byte changes, not factual accuracy. |
| Traceability | Link each finding to run, source page, rule, expected/actual result, and evidence. |
| Failure triage | Find the earliest supported discrepancy stage before assigning a cause. |
| Regression testing | Compare the same source versions, checks, and scope; include both fixes and new failures. |
| False positive | An error reported when behavior is actually acceptable. |
| Coverage | What was checked; visiting all pages does not prove every value was validated. |
| Synthetic test data | Artificial examples. Font-generated handwriting/simulated scans are not real handwriting/originals. |
| PII masking | Partly hide personal identifiers in reviewer-facing reports. |

Boundary-value analysis was part of test guidance, not proof every boundary was executed. Idempotency means repeating an operation has the same intended effect; it was not established for this runner.

## Designing useful scenarios

- **Baseline:** read a document pack, record source facts, prepare supported API inputs, and calculate expected findings/marks before execution. A real baseline can contain genuine contradictions.
- **Positive/negative tests:** compare matching inputs with deliberately invalid or mismatched inputs.
- **Controlled variation:** change one form value or document-quality factor while holding the rest fixed.
- **Real versus synthetic:** fictional scenario scores cannot be applied to unrelated real PDFs. Label both the test-data and expected-value sources.
- **Format variants:** rotation, blur, crops, missing pages, and signature-page patterns were proposed. Preserve originals and label variants.
- **Suite consolidation:** 30 validations were grouped into seven proposed runs: small plot, large plot, mixed-format stress, form mismatches, entity mismatch, financial boundary, missing/invalid documents. Rerun focused variants when grouped failures are unclear. These were planned counts, not executed coverage or measured savings.
- **API contract:** add only supported fields. Older chats called applicant submission "Step 4"; current runner step 4 is OCR. Identify requests by purpose and version.
- **Cross-output checks:** compare JSON, detailed HTML, summary, and score. HTML generation or a matching total does not prove consistent supporting facts. A visible signature or UDIN does not establish authenticity.

**Rule reminder:** retain conflicting rules, unclear employment definitions, and financial periods as unresolved. Do not guess an expected score.

## Interview stories to remember

| Example | What it taught me |
| --- | --- |
| Raw OCR read an amount correctly; structured output scaled it 100 times too high. | Compare stages and units before calling it an OCR defect. |
| A script flagged an address because of a space before a comma. | Formatting differences can create false positives. |
| A value existed under another structured entry but lacked comparison mapping. | Distinguish mapping gaps from extraction omissions. |
| Changing a document type enabled structured fields without improving comparable raw OCR. | Reading and organizing text are separate behaviors; this was one experiment, not a universal result. |
| A document gave total employment, while a rule needed direct employment. | Ask for clarification rather than treat the counts as equivalent. |

These are historical examples, not claims about current defects or backend fixes.

## Interview introduction

> I tested Bhumi Suvidha's document extraction, business rules, scoring, and reports. We used a Python runner with Postman/Newman for repeatable API execution, then compared saved outputs with original documents and rules. This helped separate extraction, interpretation, and scoring problems.

For repetitive work: "A shared collection, field mapping, preflight checks, unit conversion, polling, and timestamped results reduced repeated setup. We could also re-review saved evidence without another API call when source versions and scope matched."

Useful phrase: "We used data-driven API testing, request chaining, bounded polling, an independent test oracle, and semantic validation." Only claim your own contribution; no reliable time-saving percentage was measured.

## Verdicts and limits

Use **Pass, Fail, Needs clarification, Not applicable, Not tested** with reasons. Correctly detecting an applicant mismatch is a passing system check. Mask sensitive identifiers; exclude credentials and signed URLs. Publish only within the requested scope.

The runner was implemented. Full automatic correctness validation with the Codex SDK remained a proposal. The default review covered all readable raw OCR content; selected-check and presence reviews were narrower, and the structured schema intentionally selected fewer fields.

Partial runs and differing review scopes do not establish complete testing of all applicants, the portal, performance, load, or security. Routine OCR-accuracy/weighted percentages were excluded from new reviews; historical selected-check percentages are not overall application accuracy.

## Optional materials for later reuse

This note is enough for a learning refresher. If you want executable examples or evidence, retain runner `run.py`, `run.sh`, `README.md`, a sanitized collection, testing/reporting requirements, selected comparison scripts, a redacted report, and synthetic inputs. No sanitized kit has been created.

Keep original evidence privately if you need to reproduce findings. A reusable example should contain blank configuration, not `.env`, tokens, real IDs, applicant data, or signed URLs. Credentials belong in a password manager.

## Prior review scope

The previous review used 24 relevant active/archived Codex chats and the then-current runner/requirements. It excluded unrelated Safari support. Three ChatGPT histories were also reviewed: "Bhoomi Suvidha Scenarios," "Project Testing Workflow," and "testing."

Historical PDFs/Sheets were not independently revalidated for that addition; old scoring claims were not adopted as new findings. Nine-request instructions, exact-match scoring, and weighted metrics were historical. Unresolved rules remain unresolved. No new APIs or live spreadsheet tests were run for this note.

Optional original references, which may no longer exist if the project was removed: [Runner guide](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/applicant-runner/README.md), [testing requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/TESTING_REQUIREMENTS.md), [reporting requirements](/Users/divyamantha/Documents/Work/Kenpath/bhumi-suvidha/REPORTING_REQUIREMENTS.md).
