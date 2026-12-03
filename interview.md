# Interview reminders: QA, CI/CD, and DevOps

## My role in simple words

> My background is QA, with a focus on making builds and test execution repeatable through CI/CD. In the Django project, the backend developer built the core app; I handled containerization, local checks, and GitHub Actions deployment to AWS EC2.

The latest notes say I checked Linux logs and environments manually, rather than automating those checks with shell scripts. Keep this distinction when describing earlier roles.

**Memory cue:** developer writes app logic → I package and automate checks/deployment → we investigate failures together.

## CI and CD

| Stage | What I need to explain |
| --- | --- |
| CI | `.github/workflows/` YAML triggers on push/PR, checks out code, installs dependencies, builds, and runs tests. It can then build/push a Docker image. |
| Quality gate | Test failures, lint errors, or a configured coverage threshold fail the job. Required branch checks must be configured to block merging. |
| CD | Pull the approved image from Docker Hub or ECR, deploy to the intended EC2/service, and verify health and endpoints. Release ownership depends on the project. |

```text
Push or PR → build → tests/lint → configured coverage check
    Failure → investigate and fix
    Success → required review/checks → merge → deployment → verify
```

PR workflows may rerun tests independently; a successful workflow does not itself approve a PR. Coverage measures exercised code, not test quality or correctness. `80%` was an example gate in the draft; claim it as an enforced project rule only if it actually was.

## Short answers to practise

| Question | Answer to adapt |
| --- | --- |
| What did you do in GitHub Actions? | Wrote triggers and jobs, installed dependencies, ran build/test commands, collected reports, and controlled failure/deployment steps. |
| Who wrote the tests? | Developers wrote unit/integration tests in the described workflow; I automated their execution. Add tests I personally wrote only where applicable. |
| Unit versus integration testing? | Unit tests check a small component in isolation. Integration tests check interactions between components. |
| Docker experience? | Wrote Dockerfiles, built/tested images, and used Compose for connected services. |
| QA or DevOps? | QA provides the validation mindset; CI/CD turns those checks into repeatable build/release steps. |
| What problems did pipelines address? | Repeated setup, inconsistent test execution, late feedback, and unstable merges. Use measured outcomes only when recorded. |
| What happens when a gate fails? | The job fails; developers investigate code/test failures, and I investigate workflow, dependency, environment, or deployment problems. |
| Why hire me? | I combine testing experience with containerization and CI/CD skills, and can explain both the check and its place in delivery. |

If stuck: "My strength is making build, test, and deployment steps repeatable and easy to investigate."

## Career story without adding experience

- **Lead Quality Analyst, 2022–2024:** explain real Guidewire upgrade testing, smoke checks, and developer/operations collaboration. Mention Jenkins/GitHub gates or environment scripting only if performed; do not back-date responsibilities.
- **Opennets, 2025 onward:** discuss the AWS, Terraform, Docker/Compose, WordPress/SQL/Nginx, and GitHub Actions work you can demonstrate.
- **AI work:** explain Dify/n8n, Ollama/LM Studio, vector retrieval, MCP, and GitBook/GitHub documentation using the scope actually implemented.

The earlier draft suggested "3 days to 15 minutes," "60% smaller images," "40% less lead time," daily releases, GPU orchestration, and automatic compliance audits. These are **unverified examples**, not ready-to-use personal achievements. Likewise, RAG does not ensure 100% accuracy or certify GDPR/ISO compliance.

## Technical stories and questions

- **Terraform/state:** describe reusable resources/modules, remote state access controls and locking, and `plan` review. Remote state helps coordination; it does not itself prevent configuration drift.
- **Failed deployment:** explain detection, impact, safe recovery, verification, and prevention. Reverting Terraform or editing state cannot restore deleted database data; recovery needs suitable backups or service recovery features.
- **Destructive-change controls:** discuss reviews, policy checks such as Sentinel where available, access control, and resource protections. State locking prevents concurrent state writes, not every accidental deletion.
- **Secrets:** use GitHub Secrets or the relevant secret service; inject only where required and avoid logging keys.
- **RAG versus fine-tuning:** retrieval supplies changing reference material without retraining for each document change; still validate sources and answers.
- **Local versus cloud LLMs:** consider memory/GPU capacity, context size, latency, cost, data handling, and serving requirements.
- **Security scanning:** explain where Snyk/Trivy or another scanner could run and which failures should block delivery. Describe as a design option unless used.
- **Compose to Kubernetes:** map app/database services to appropriate workloads, Services, configuration, storage, and recovery plans.
- **Documentation:** GitBook + GitHub can track and publish Frugal AI notes; explain the actual sync/publish setup rather than promise every push instantly updates everything.

Use `docker run` for a suitable single-container exercise; Compose is convenient for related services. A database is not the only reason to choose Compose.

**Practice rule:** use a real example you remember, describe what you personally changed, and separate completed work from an approach you would try.
