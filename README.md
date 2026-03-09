# Google ADK Skill

A Claude Code skill for building AI agents with [Google's Agent Development Kit (ADK)](https://google.github.io/adk-docs/) in Python.

## Install

```bash
npx openskills install ifightcode/google-adk-skill
```

This installs the skill to `.claude/skills/google-adk/` in your project.

To install globally (available in all projects):

```bash
npx openskills install ifightcode/google-adk-skill --global
```

## What It Does

Once installed, your AI coding agent automatically uses this skill when you:

- Ask to create, modify, or debug Google ADK agents
- Work with ADK imports (`google.adk`, `google.adk.tool`, `google.adk.orchestration`)
- Reference ADK concepts like `Runner`, `FunctionTool`, `SessionService`, `LiteLLM`

## Topics Covered

| Topic | Description |
|-------|-------------|
| **Quick Start** | Install, project structure, `.env` setup, `adk web` |
| **Agent Definition** | `Agent()` constructor, model selection, `__init__.py` pattern |
| **Tools** | `FunctionTool`, `SearchTool`, `tool_context` state access |
| **Multi-Model** | LiteLLM + OpenRouter for Claude, GPT-4, Llama, etc. |
| **Structured Outputs** | Pydantic `output_schema`, `output_key`, enums |
| **Session & State** | `InMemorySessionService`, state interpolation, async runner |
| **Multi-Agent** | Root agent delegation, `sub_agents`, agent coordination |
| **Callbacks** | 7 lifecycle stages for logging and observability |
| **Workflows** | Sequential pipelines, parallel execution, looping refinement |
| **Deployment** | FastAPI, Docker, Cloud Run, GKE, CI/CD |
| **Best Practices** | Tool design, state management, error handling, database sessions |

## File Structure

```
google-adk/
├── SKILL.md                          # Main skill (core ADK patterns)
├── references/
│   ├── workflows.md                  # Sequential, parallel, looping workflows
│   ├── deployment.md                 # FastAPI, Docker, Cloud Run, GKE, CI/CD
│   └── best-practices.md            # Tool design, state, error handling
└── evals/
    └── evals.json                    # Test prompts for validation
```

## Source Material

Built from the [ADK Masterclass](https://github.com/ifightcode/adk-masterclass) — a 12-part series covering ADK from basics to production deployment.

## License

MIT
