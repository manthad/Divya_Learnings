# HEC: local AI and evaluation

## Architecture to remember

`Ollama runs the model → Qdrant supports vector retrieval → MCP exposes tools → Docker packages services`.

The aim is a locally controlled AI setup that connects to client data. Local hosting still needs access controls, secure configuration, and checks for external services.

Interview wording, when it matches your work: "I build tailored AI-agent setups using local models, document retrieval, MCP tools, and Docker."

## Evaluating changes

1. Prepare JSON/YAML test cases, expected behavior, and a provider configuration.
2. Connect the evaluation tool to the intended model or application.
3. Run a configured suite, for example `promptfoo eval`.
4. Review results and investigate failures after changing skills, prompts, or model settings.

The example suite had 50 questions. A dashboard shows configured checks, not automatic proof that an AI is correct. Model settings include model choice, output-token limits, and temperature where supported.

![Evaluation example](../.gitbook/assets/image.png)

## Prompt caching versus compaction

**Caching** reuses processing for a matching prompt prefix. Claude API configurations can use `"cache_control": {"type": "ephemeral"}`; support, minimum token length, and expiry depend on the service/model. It is not "the first 5,000 characters stored in my RAM." [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

**Compaction** summarizes conversation context. It reduces context length and can lose details; it is not the same mechanism as caching.

**Memory cue:** caching = reuse unchanged input processing; compaction = shorten the conversation.

![Original file-hierarchy reference](../.gitbook/assets/image-1.png)

The integration steps are backend code/configuration: add the evaluator, connect the provider, define test cases, configure supported caching, then rerun and inspect results. Do not assume a skill or model change is better without comparison.
