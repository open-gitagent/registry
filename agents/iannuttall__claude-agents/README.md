# claude-agents

A curated collection of seven specialized Claude Code sub-agents by [@iannuttall](https://github.com/iannuttall). Each agent is a focused expert persona — with its own system prompt, tool access, and colored badge — that Claude Code activates automatically when the task matches its domain.

## Available Agents

| Agent | What it does |
|---|---|
| 🔵 **code-refactorer** | Improves code structure, readability, and maintainability without changing functionality |
| 🟦 **content-writer** | Creates compelling articles and blog posts; works in outline or write mode |
| 🟧 **frontend-designer** | Converts mockups and wireframes into detailed component specs and design systems |
| 🟩 **prd-writer** | Produces comprehensive Product Requirements Documents with user stories and acceptance criteria |
| 🟪 **project-task-planner** | Turns PRDs into detailed, phased development task lists covering full-stack implementation |
| 🔴 **security-auditor** | Systematically audits codebases for vulnerabilities with OWASP-aligned severity ratings |
| 🩷 **vibe-coding-coach** | Translates user visions and "vibes" into working applications, abstracting all technical complexity |

## Installation

### Per-project
```bash
mkdir -p .claude/agents
cp agents/*.md .claude/agents/
```

### Global (all projects)
```bash
mkdir -p ~/.claude/agents
cp agents/*.md ~/.claude/agents/
```

Once installed, Claude Code detects and invokes the right sub-agent automatically. No configuration needed.

## Example Usage

```
User: "I just shipped the auth system — can you clean it up?"
→ code-refactorer activates, analyzes structure, proposes improvements

User: "Create a PRD for our new checkout flow"
→ prd-writer activates, asks clarifying questions, produces full PRD

User: "Audit our API endpoints for security issues"
→ security-auditor activates, scans codebase, generates security-report.md
```

## Why These Agents?

Each sub-agent has a tightly scoped responsibility and clear boundaries — the code-refactorer never adds features, the PRD writer never implements code, the security auditor reports without patching. This makes the collection safe to use broadly, even in production codebases.

## GitAgent Protocol

This collection is [GAP-compliant](https://gitagent.sh) — it includes `agent.yaml` and `SOUL.md` at the repo root, making it compatible with any GAP runtime.

## License

MIT © [iannuttall](https://github.com/iannuttall)
