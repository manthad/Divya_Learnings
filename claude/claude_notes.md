# Claude and Claude Code

## The distinction to remember

| Name | Meaning |
| --- | --- |
| Claude | Anthropic's models and assistant products for writing, explanation, and coding. |
| Claude Code | Coding-agent tool that can inspect files, edit code, and run commands with available permissions. |
| "Claude Code assistant" | The coding-helper role, not necessarily a separate product. A third-party VS Code extension is not automatically the official tool. |

**Memory cue:** model = brain, agent application = hands, tools = actions it can perform.

A model without file tools needs pasted/uploaded content. With an agent, it can find a CSS file, read it, change the background, and check the result. Access still depends on the environment and permissions; it does not read the entire project at once.

For "create an API to store users," an agent may create `app.py`, `models.py`, and `database.py`, add dependencies, configure the database, and run checks. For "add a POST endpoint," it can focus on the existing file.

## Starting the project

The npm installation used in this exercise was:

```sh
npm install -g @anthropic-ai/claude-code
cd <project-folder>
claude
```

Installation methods evolve; see [official setup](https://code.claude.com/docs/en/setup).

`npm run setup` and `npm run dev` belonged to the exercise's Node project. They install/start that project's tooling or UI only if defined in `package.json`; they are not universal Claude commands.

## Commands and reminders

| Command / key | Purpose |
| --- | --- |
| `/init` | Create a starting `CLAUDE.md` with project guidance. Review it yourself. |
| `/compact` | Summarize conversation context. This differs from prompt caching. |
| `/clear` | Start a fresh conversation context; not the same as shell `clear`. |
| `/resume` | Select a previous session. |
| `/terminal-setup` | Configure supported terminal shortcuts, such as multiline input. |
| `Esc` / double `Esc` | Interrupt / open rewind options, depending on mode and version. |
| `@path` | Mention a file or directory. |
| `!` / `?` | Shell-mode prefix / shortcut help in supported contexts. |
| `exit` | Leave the terminal session. |

Use the installed command menu for exact behavior. The older `#` memory shortcut and phrases such as "think harder" are version-specific; write durable instructions in memory files. [Interactive reference](https://code.claude.com/docs/en/interactive-mode)

## Project guidance and permissions

| File | What to remember |
| --- | --- |
| `CLAUDE.md` | Shared project context, commands, conventions, and instructions. Can be committed. |
| `CLAUDE.local.md` | Personal project instructions; keep them out of shared commits. |
| `~/.claude/CLAUDE.md` | User-level guidance across projects. |
| `.claude/settings.local.json` | Local configuration and permission choices. |

Keep guidance specific: target folder, task, expected result, and how to verify it. For an image task, identify the image path and desired change. "Plan first" is useful when the approach needs review. Persistent permission choices can affect future tool calls; scope them carefully. [Memory locations](https://code.claude.com/docs/en/memory)

## Reusable commands

The exercise used `.claude/commands/audit.md` for `/audit`. It instructed the agent to run `npm audit`, review dependency fixes, and rerun tests. `npm audit fix` changes dependencies, so review its effect rather than assume it is harmless.

The same pattern can hold a UI-card instruction, for example a `ui` command taking "component card" as input. A command file supplies instructions; tools perform the actual work.

## MCP, hooks, and GitHub

**MCP flow:** `Claude Code → MCP server → browser/database/API`.

An MCP server exposes permitted capabilities. Playwright can provide navigation, clicking, and screenshots. The exercise used:

```sh
claude mcp add playwright npx @playwright/mcp@latest
```

Configure allowed MCP tools in the appropriate settings; the tool namespace can include `mcp__playwright`. The exercise's `src/lib/prompts/generation.md` was application-specific prompting, not a universal MCP configuration path.

Hooks run at lifecycle events. `PreToolUse` runs before a tool; `PostToolUse` runs after successful execution. A matcher selects which tools trigger a hook. Configure hooks in settings; a `.claude/hooks/` folder alone does not register them. Exit `0` generally signals success; exit `2` can block a pre-tool action. [Hooks reference](https://code.claude.com/docs/en/hooks)

**Memory flow:** instructions → inspect relevant files → proposed tool action → pre-hook → tool → post-hook → result.

The GitHub exercise used `/install-github-app`, then an authorized `@claude` issue/PR mention to request work. Setup and repository permissions are required; merely writing a mention does not install the integration.

## API keys and `.env`

An API key identifies a caller; the service checks its permissions, usage limits, and billing context.

`Key in .env → loader such as dotenv → process memory → request header → service validation`.

Keep test/live keys separate, avoid hardcoding, and exclude `.env` from Git. A `.env` is plain text, not an encrypted vault; loading is framework-dependent. For new integrations, use the provider's required header rather than putting secrets in URLs. If a secret was already committed, `.gitignore` does not remove it from history.

[Interview notes](../interview.md) · [Contents](../index.md)
