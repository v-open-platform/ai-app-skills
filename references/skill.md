## MCP Skill Reference (`/skills/<skill-name>/SKILL.md`)

Use this reference when you need to create a new MCP skill file and register it in the server with `server.registerSkill('<skill-name>')`.

---

## How skill registration works

When server code calls:

```ts
server.registerSkill('<skill-name>')
```

the runtime will load this exact file:

```text
skills/<skill-name>/SKILL.md
```

So the `<skill-name>` passed to `registerSkill(...)` must match the folder name under `skills/`.

---

## Required file structure

```text
{project}/
├── server/
│   └── src/index.ts
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

---

## Required `SKILL.md` format

`SKILL.md` must contain YAML frontmatter with:

- `name`: skill identifier (should match `<skill-name>` folder)
- `description`: when/why the skill should trigger

Optional frontmatter:

- `metadata.binding-tools`: list of tool names that this skill uses

### Minimal template

```md
---
name: <skill-name>
description: <what this skill does and when to use it>
metadata:
  binding-tools:
    - <tool-name-1>
    - <tool-name-2>
---

# <Skill Title>

## When to use

- ...

## Steps

1. ...
2. ...
```

Important:

- `name` and `description` are required.
- `metadata.binding-tools` is optional but strongly recommended.
- Keep all skill instructions in one file only: `skills/<skill-name>/SKILL.md`.
- Do not split skill guidance into extra local docs for this workflow.
- Keep instructions action-oriented and easy to execute.

### Reference format (recommended)

You may use best practices from [agentskills.io](https://agentskills.io/) as reference material.
You can also refer to `skill-creator` examples from:

- Public raw file: `https://raw.githubusercontent.com/anthropics/skills/refs/heads/main/skills/skill-creator/SKILL.md`

When you do, add a short `Reference` section at the end of the same `SKILL.md` file.

Example:

```md
## Reference

- https://agentskills.io/
- https://raw.githubusercontent.com/anthropics/skills/refs/heads/main/skills/skill-creator/SKILL.md
```

---

## Create a new skill (step-by-step)

### 1) Pick the skill name

Use kebab-case and keep it specific:

- `list-todos`
- `search-docs`
- `summarize-report`

### 2) Create folder and file

Create:

```text
skills/<skill-name>/SKILL.md
```

### 3) Write frontmatter + instructions

Add:

- Trigger-focused description
- Binding tools used by the workflow
- Clear execution steps and output expectations
- A `Reference` section if you reused external best practices (for example from `agentskills.io`)

### 4) Register in server

In `server/src/index.ts`, register the same name:

```ts
const server = new McpServer().registerSkills(['<skill-name>'])
```

or:

```ts
const server = new McpServer().registerSkill('<skill-name>')
```

### 5) Verify quickly

- Ensure file exists at `skills/<skill-name>/SKILL.md`
- Ensure frontmatter is valid YAML
- Ensure `name` in frontmatter equals `<skill-name>`
- If `metadata.binding-tools` is provided, ensure each tool name is actually registered

---

## Practical example

### File: `skills/list-todos/SKILL.md`

```md
---
name: list-todos
description: Show all current todos. Use when user asks to list, view, or check pending/completed todos.
metadata:
  binding-tools:
    - list-todos
---

# Todo Listing Skill

## When to use

- User asks to see todo list
- User asks what is pending or completed

## Steps

1. Call `list-todos`.
2. Present items in readable checklist format.
```

### Server registration

```ts
const server = new McpServer().registerSkills(['list-todos'])
```

---

## Common mistakes

- Registering `server.registerSkill('a')` but creating `skills/b/SKILL.md`
- Splitting one skill into multiple instruction files instead of one `SKILL.md`
- Missing frontmatter delimiters (`---`)
- Missing required frontmatter fields (`name`, `description`)
- Skill binds tools that do not exist in server registrations
- Description is too vague, causing poor skill triggering

---

## Authoring checklist

Before finishing a new skill:

- [ ] `skills/<skill-name>/SKILL.md` exists
- [ ] Frontmatter includes `name` and `description`
- [ ] If `metadata.binding-tools` is used, it maps to real tool names
- [ ] Body explains when to use and concrete steps
- [ ] All guidance is in one file (`SKILL.md`)
- [ ] If external guidance is used, add `Reference` section (e.g. `agentskills.io` or `skill-creator` references)
- [ ] `server.registerSkill('<skill-name>')` (or `registerSkills([...])`) added
