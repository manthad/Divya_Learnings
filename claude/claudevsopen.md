# Claude Code, OpenCode, and local AI

## What each piece does

| Component | Role | Memory cue |
| --- | --- | --- |
| Claude Code | Coding-agent tool associated with Claude models. | Ready-to-use coding assistant. |
| OpenCode | Open-source coding agent supporting configurable model providers. It can edit files and run tools. | Choose the model and setup. |
| Ollama | Runs supported models locally, commonly through a local API. | Local model engine. |
| LM Studio | Visual interface and local model serving. | Try models and inspect hardware fit. |
| MCP | Protocol for connecting an AI host to exposed tools/resources. | Standard connector. |
| RAG | Retrieve relevant information and supply it to the model before answering. | Search your document library. |
| Dify | Platform for AI apps, knowledge retrieval, and workflows. | Assemble an AI application. |
| n8n | Node-based workflow automation connecting services and actions. | Define what happens after what. |

Both Claude Code and OpenCode can act on code. Open source does not mean every model call is free. Local models avoid cloud API fees but still use hardware, memory, and electricity. Offline operation requires the relevant models and dependencies to be available locally.

## Instructions, agents, skills, and tools

| Item | Meaning |
| --- | --- |
| `CLAUDE.md` / `AGENTS.md` | Human-readable instructions and project conventions for the relevant agent. |
| `opencode.json` / `opencode.jsonc` | OpenCode provider, model, permissions, and other configuration. |
| Agent | Model-driven worker with instructions, context, tools, and permissions. |
| Skill | Reusable task instructions, usually a folder with `SKILL.md`, metadata, and optional scripts/references. |
| Tool | Actual action, such as reading a file, running a command, or querying a database. |

**Memory cue:** agent = chef, skill = recipe, tool = utensil. Reading a skill does not itself execute its scripts. Different agents can share a skill while having different roles or permissions.

**Generative AI** produces content. **Agentic AI** can choose actions, use tools, inspect results, and continue toward a task.

## Local setup and execution loop

1. Install OpenCode and the packages required by the chosen project/plugins.
2. Start Ollama and download a suitable model.
3. Configure the model provider in OpenCode. A local Ollama endpoint commonly uses `localhost:11434`; another machine requires its reachable address and appropriate access controls.
4. Add project guidance, skills, and permitted MCP servers.
5. Ask for work, then review changes and results.

Example loop: goal → agent discovers a relevant `.opencode/skills/<name>/SKILL.md` → loads the recipe → requests `npm run build` through a tool → receives output → fixes or continues.

The model is not executing the shell itself; the host application runs the requested tool and returns its result. Provider selection is configurable, not inherently fixed to Claude. [OpenCode configuration](https://opencode.ai/docs/config/), [skills](https://opencode.ai/docs/skills/), [Ollama integration](https://github.com/ollama/ollama/blob/main/docs/integrations/opencode.mdx)

## How the local tools fit together

`Ollama supplies model inference → Dify supplies a searchable knowledge base → n8n triggers workflows → OpenCode helps with coding/actions`.

Example: n8n notices a file change, sends it for an AI review, then stores a result. OpenCode could query a Dify knowledge API or trigger an n8n workflow if those integrations are configured.

RAG often uses embeddings and vector search, but retrieval can use other methods. MCP can expose a retrieval tool or an action tool. Neither automatically grants computer access. In Dify and n8n, an MCP connection exposes capabilities; it is not inherently a skill.

## Choosing models with llmfit

`llmfit` inspects hardware and estimates which models fit, considering quality, speed, context, and memory.

```sh
brew install llmfit
llmfit
llmfit run deepseek-ai/DeepSeek-R1-Distill-Qwen-7B
```

Use the installed help/menu for search and filtering, download/run options, and themes. The exercise used keys such as `f` or `/`, `d`, and `t`; exact keys vary by version. [llmfit project](https://github.com/AlexsJones/llmfit)

The original small-machine budget was illustrative: `nomic-embed-text` for embeddings, Qwen2.5-Coder-3B for coding, and DeepSeek-R1-Distill-Qwen-1.5B for reasoning. It estimated about `0.5 + 2.2 + 1.1 + 3.0 = 6.8 GB`, including the OS. Actual memory depends on quantization, context, runtime, and concurrent models. Do not treat that total as a guaranteed safe fit.

**Remember:** reserve memory for the OS, prioritize the main task's model, and check real usage before running several models together.
