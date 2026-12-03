# Apurva QA: project and interview notes

Reviewed: 2 December 2026. These are historical notes, not a new test run.

## Products and work

| Product | Purpose | QA focus |
| --- | --- | --- |
| Compass / Impact Studio | Surveys, assessments, reports. | Setup/deployment, WhatsApp responses, question order, locations, counts, CSV consistency. |
| Lens | Document-based answers with citations. | Suggested/custom questions, follow-ups, source routing/focus, filters, history, feedback, guests, exports, selected Plan Mode flows. |
| Curate | Knowledge assets, approvals, processing, analytics. | Roles, lifecycle, duplicates, filters, dashboards, funnels, exports. |
| Thread / Threads | Meeting discussions, transcripts, summaries, queries. | Test design, query errors, sorting/counts, single- versus cross-meeting scope. |
| Pulse | AI-led expert interviews and insights. | Transcript/response alignment; proposed voice tests with Threads. |
| MAP | Goals, programmes, activities, outcomes. | Product understanding; execution not established. |

**Remember the journeys:** survey → response → report; asset → approval → Lens answer → analytics; meeting/interview → transcript → summary → queries.

The reviewed Compass build required 30 verified responses for reporting, and its QR opened a WhatsApp survey. Treat that as a build-specific rule.

## Terminology with examples

| Term | Meaning in this work |
| --- | --- |
| E2E / integration testing | Follow complete journeys and data across connected screens/products. |
| RAG evaluation / groundedness | Check retrieved sources, answer support, citations, and follow-up context. |
| Question bank | Source-mapped questions; 50 basic questions were drafted across five files. Expected answers still need original-source checks. |
| Segmentation / speaker diarization | Separate conversation turns / identify speakers. Voice diarization was a proposed objective. |
| ASR / summary faithfulness | Speech-to-text accuracy / whether a summary matches the transcript. |
| Retrieval scope | Current discussion versus cross-meeting sources; do not assume shared retrieval between products. |
| RBAC | Role-based access control: Curator, Approver, Admin, Super Admin, Dashboard access. |
| State-transition testing | Draft/deployed surveys and asset review, processing, success, and failure states. |
| Data reconciliation | Match inputs, UI, exports, and totals using the same filters. |
| Event attribution / funnel validation | Connect actions to analytics; distinguish question events from people reaching stages. |
| Negative / persistence / regression testing | Invalid inputs / state after reload / previously working behavior after changes. |
| Risk-based testing / triage / traceability | Prioritize important cases; record reproducible findings with evidence. |

## Interview examples

- **Source routing:** Lens's second answer opened the first answer's sources, including after reload. This supported a navigation defect; its backend cause was not verified.
- **Analytics:** three eligible users asked one, two, and three questions. Six events produced funnel changes of **+3 / +2 / +1 people** after a delay. Existing users can add events without entering a stage again.
- **Reconciliation:** **215 submissions × 3 questions = 645 cells** matched between Learn and CSV. Unusual answers still needed review; generated-report validation was incomplete.
- **Test design:** Compass had **47 scenarios mapped to 192 cases**. Threads had **101 cases/nine journeys**, plus a separate **39-case manual-review copy**. Prepared cases and automation candidates were not completed runs or implemented automation.
- **Interview alignment:** one review found a duplicated final question, misplaced response, and merged closing; another's visible pairs aligned. An ending request should not become a substantive answer.
- **Threads:** user-reported query/sorting issues were recorded. Discussion, summary, and archive categories can overlap; differing totals alone did not prove a bug.

## How to explain my work

> I worked on QA across Apurva products, covering survey journeys, document retrieval, approval roles, transcript alignment, analytics, and exports. I designed scenarios and recorded findings with reproducible steps and evidence.

Adapt this to your own contribution. Browser agents and scripts assisted parts of the work. Be ready to explain a case personally.

## Reusable checks and limits

- Record environment, role, filters, baseline, and test marker. Use known fixtures and an independent test oracle.
- Use fresh files for duplicate checks; disappearance from a queue does not prove successful processing.
- Distinguish conversation-level sources from answer-specific citations, events from users, and completion from stored-data correctness.
- Allow for analytics delay. "Power User" is an activity label, not a permission role.
- Use isolated sessions despite SSO. Organisation/guest isolation was partly planned.
- Keep Pass, Fail, Blocked, and Not run separate. Proposed cases included the 29/30-response boundary and Pulse-to-Threads voice simulations.
- Guest quota/conversion, some approvals, attribution, and generated reports remained incomplete. Earlier Knowledge Source/Escape findings were excluded from the retest scope.
- These notes do not establish full coverage, backend implementation, or a maintained automation suite.

Record format: `Case | Environment/role | Preconditions | Steps | Expected | Actual | Status | Evidence | Date`.

Keep cases, reports, screenshots, audit inputs, and separately exported external records only if you want detailed evidence later.

[Threads cases](https://docs.google.com/spreadsheets/d/1eFV_KvBKIM_6x8iOquQie6AbZ0FfFFwBh_CFqPvJMP8/edit) · [Compass scenarios](https://docs.google.com/spreadsheets/d/1I4gVpl47nZHJKL_AQjhvJaN4D-rFPNztY4ffbTm1gL4/edit) · [QA report](https://docs.google.com/spreadsheets/d/1lqchG32iJz6ELyfRh0asFnn96BbonU1YPNw1lzeqlmQ/edit) · [Coverage review](https://docs.google.com/spreadsheets/d/1AZ3c9c0EEXNZKIqCMDW5YryRqCz8H6hthbRRt21yLFg/edit) · [SELCO report](https://docs.google.com/spreadsheets/d/17bXAOhIxWiY0ZnimN4hcr6YD3IfAnxFd3_Gb_a96orA/edit)

Prior review covered accessible Apurva, Threads, Compass V2, Lens/Curate chats, selected Codex chats, and local findings. Pulse evidence was limited to interview work and a proposed voice setup; MAP was conceptual. Attachments and live apps/sheets were not freshly validated.
