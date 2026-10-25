# zrx-skills

Central repository for personal AI skills, tool definitions, agent instructions, and workflow capabilities.

## Overview

This repository acts as the single source of truth for:
- **Agent Skills**: Custom domain knowledge, execution playbooks, and procedural guidelines for AI coding assistants and autonomous agents.
- **Tools & Integrations**: Reusable tool schemas, helper scripts, and API wrappers.
- **Workflows & Prompts**: Standardized task prompts, system prompts, and task coordination patterns.

## Directory Structure

```
zrx-skills/
├── skills/             # Modular skill bundles (playbooks, rules, and reference guides)
│   └── template/       # Starter template for new skills
├── agents/             # Agent definitions, system prompts, and persona configurations
├── tools/              # Reusable CLI helpers, scripts, and MCP/function declarations
└── README.md
```

## Adding a New Skill

1. Create a dedicated folder under `skills/<skill-name>/`.
2. Include a `SKILL.md` (or `README.md`) describing:
   - **Purpose & Trigger**: When agents or LLMs should invoke this skill.
   - **Workflows**: Step-by-step procedures.
   - **Best Practices & Guardrails**: Edge cases, conventions, and requirements.
   - **References**: Relevant APIs, CLI commands, or documentation.
