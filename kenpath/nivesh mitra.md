# Nivesh Mitra / Nivesh Suvidha

## Project and interview introduction

Nivesh Suvidha answers questions about Uttar Pradesh business policies, documents, and approvals using official sources. Our workspace held a tracker, PDFs, question banks, reports, screenshots, and processing scripts across 13 policy areas.

> I worked on QA for a RAG-based policy assistant. I prepared source-backed questions, checked answers and citations, tested follow-ups and out-of-scope questions, and recorded evidence. I also reviewed amendments and OCR errors in scanned Hindi documents.

Adapt this to your own work, including where AI tools or scripts assisted.

## Concepts to remember

| Term | Plain meaning |
| --- | --- |
| RAG | Retrieval-augmented generation: find document passages, then use them to answer. |
| Black-box testing | Test visible behavior without inspecting internal code. |
| Ground truth / test oracle | Independent source information used to judge the answer. |
| Groundedness / faithfulness | Claims are supported by the retrieved source. |
| Correctness, relevance, completeness | Accurate, on topic, and detailed enough. |
| Retrieval relevance | Retrieved information addresses the question. |
| Citation accuracy / source attribution | Correct document and clause support the claim. |
| Source precedence / temporal validity | Use the applicable rule and relevant amendment. |
| Coverage matrix | Map questions to sources to find untested documents. |
| Multi-document reasoning | Combine relevant facts from related documents. |
| Multi-turn testing | Check context across follow-up questions. |
| Negative testing / hallucination | Test unsupported requests / detect invented claims. |
| OCR | Optical character recognition: read text from page images. |
| Acceptance criteria | What an answer must contain to pass. |
| Traceability / evidence provenance | Link findings to questions, sources, and original screenshots. |
| Defect classification / retesting | Separate failure types / repeat failed cases. |

## Three interview examples

- **MSME source mismatch:** similar notifications had different scope. A summary matched one but not the attached PLEDGE document. Check source identity separately from content; an attachment mismatch alone does not prove an internal retrieval bug.
- **Textile OCR:** extraction read `10` as `70`. Original page images and the revised-provision column helped distinguish OCR errors from answer errors. Remember numeric fidelity and table reading order.
- **Process completeness:** questions covered applicant journey, post-submission steps, and department workflow. Expected answers needed ordered steps, roles, decisions, outputs, and stated timelines.

## Testing flow and lessons

**Read source → define expected facts → ask → check answer and citation → save result/evidence.**

- Use natural, varied questions from actual clauses.
- Cover base policies and related orders, procedures, and notifications across the question set.
- Check applicable amendments, numbers, translations, and table layout against originals.
- Preserve original screenshots; put explanations beside them.
- Separate wrong facts, wrong sources, missing citations, stalled attempts, and unexecuted tests.
- Hash files to identify duplicates with different names.
- **"No source found" does not mean "not eligible."**

Record: `ID | Question | Expected | Actual | Source + page/clause | Result | Explanation | Evidence | Environment + date`.

## Automation concepts discussed, not completed

The ChatGPT chat "LLM Evals For Nivesh Mitra" outlined a learning/automation plan:

| Term | Meaning |
| --- | --- |
| Evaluation dataset | CSV/JSON questions, expected facts, and references. |
| Context precision / recall | How much retrieved content is useful / whether needed information was retrieved. |
| Noise sensitivity | Whether irrelevant retrieved material causes errors. |
| LLM-as-a-judge | Another model evaluates against criteria, with human reliability checks. |
| Deterministic checks | Fixed rules for values, fields, or citations. |
| Regression testing | Repeat cases after changes to detect lost quality. |
| Prompt-injection testing | Test malicious instructions attempting to override intended behavior. |

Plan: `Dataset → API runner → rule/model checks → results/logs → rerun after changes`.

Learning topics included Postman, Python, pytest, RAG metrics, timeouts, error handling, and optional CI/CD. The actual API contract would be needed. Say "I explored converting manual cases into an automated evaluation dataset," not that Ragas or automation was implemented unless completed separately.

## Scope and retained notes

Checks were qualitative; automated metric scores were not established. Some questions were only prepared, translations remained unfinished, and results are historical. Reconcile incentive probes in the draft protocol with the original no-incentive requirement before reuse.

The reviewed work establishes RAG QA, not implementation of embeddings, vector databases, model training, or the production pipeline. Structured JSON with layout metadata was a design idea.

This note is sufficient for a refresher. Reports, PDFs, screenshots, and scripts are optional if you want original evidence. No backup was created/verified; a local ZIP excludes chats and external Drive files.

Prior review on 2 December 2026 covered 10 earlier Codex chats and five candidate ChatGPT chats. "nivesh suvidha latest" concerned Bhumi scoring; "Invest UP testing" contained an unrelated infrastructure review, so these were kept separate. This is a learning summary, not full transcripts, unavailable attachments, or every test result.
