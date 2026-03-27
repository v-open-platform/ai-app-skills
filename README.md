# AI App Skill

Build, scaffold, and extend MCP-based AI Apps with `@v-miniapp/cli` and `@v-miniapp/ai` modules — server, web widgets, and imperative APIs.

## Features

- **MCP Server** - Build tools, resources, prompts, and skills with `@v-miniapp/ai/server`
- **React Widgets** - Host-aware UI with hooks for tool results, state, and follow-up messages via `@v-miniapp/ai/web`
- **Imperative APIs** - Non-React bridge integration with `@v-miniapp/ai/apis`
- **CLI Tooling** - Scaffold from templates, dev server with inspector, build and deploy via `@v-miniapp/cli`
- **Skill Authoring** - Package and register bundled skills with `SKILL.md` frontmatter
- **Best Practices** - MCP design patterns, tool naming, response contracts, transport strategy

## Installation

### Option 1: Using skills CLI (Recommended)

```bash
# Install to current project
npx skills add https://github.com/v-open-platform/ai-app-skills

# Install globally
npx skills add https://github.com/v-open-platform/ai-app-skills -g

# Install for specific agent
npx skills add https://github.com/v-open-platform/ai-app-skills -a claude-code
```

### Option 2: Manual Installation

**For Claude Code:**

```bash
git clone <repo-url> ai-app-skills
cp -r ai-app-skills/skills/ai-app ~/.claude/skills/
```

**For Project-level:**

```bash
mkdir -p .claude/skills
cp -r ai-app-skills/skills/ai-app .claude/skills/
```

## Supported Agents

| Agent          | Skills Directory                         |
| -------------- | ---------------------------------------- |
| Claude Code    | `~/.claude/skills/` or `.claude/skills/` |
| Cursor         | `~/.cursor/skills/` or `.cursor/skills/` |
| OpenCode       | `~/.opencode/skill/`                     |
| GitHub Copilot | `.github/copilot/skills/`                |
| Windsurf       | `~/.windsurf/skills/`                    |

## Usage

Once installed, the skill activates automatically when you:

- Build MCP servers with tools, resources, and prompts
- Create React widgets for AI app UIs
- Work with `structuredContent` and server-widget contracts
- Scaffold AI apps from `v-cli` templates
- Author and register bundled skills

### Quick Start

```bash
npm install -g @v-miniapp/cli
v-cli create my-ai-app --ai-app --ai-template ai-app-blank
cd my-ai-app && pnpm install && pnpm run dev
```

### Example Prompts

- "Create an AI app with a todo list tool and widget"
- "Add a new MCP tool that fetches weather data"
- "Build a widget that displays search results from my tool"
- "Register a skill for my task management tools"
- "Add a follow-up message flow to my widget"

## Skill Structure

```
ai-app/
├── SKILL.md                          # Main skill file
└── references/
    ├── best-practices.md             # MCP design patterns & quality checklist
    ├── cli.md                        # v-cli commands & project bootstrap
    ├── server.md                     # McpServer, tools, resources, prompts
    ├── web.md                        # React widget hooks & rendering
    ├── apis.md                       # Imperative bridge API reference
    ├── skill.md                      # Skill authoring & SKILL.md format
    └── project-structure.md          # Project layout & app-config.json
```

## Architecture Overview

```
┌─────────────────────────────────────────┐
│              AI App Project             │
├──────────┬──────────┬───────────────────┤
│  server/ │   web/   │     skills/       │
│          │          │                   │
│ McpServer│  Widgets │  SKILL.md files   │
│ Tools    │  Hooks   │  Bundled skills   │
│ Resources│  State   │                   │
│ Prompts  │  i18n    │                   │
└──────────┴──────────┴───────────────────┘
     ↕            ↕
@v-miniapp/ai  @v-miniapp/ai
   /server        /web & /apis
```

## Key Modules

| Module     | Package                | Purpose                                                                |
| ---------- | ---------------------- | ---------------------------------------------------------------------- |
| **Server** | `@v-miniapp/ai/server` | MCP server with tools, resources, prompts, skills                      |
| **Web**    | `@v-miniapp/ai/web`    | React hooks for widgets (`useToolInfo`, `useCallTool`, `renderWidget`) |
| **APIs**   | `@v-miniapp/ai/apis`   | Imperative bridge for non-React integration                            |
| **CLI**    | `@v-miniapp/cli`       | Project scaffolding, dev server, inspector, build                      |

## Related Skills

| Skill                  | Purpose                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------- |
| **v-miniapp**          | CLI tooling, build/deploy, native APIs with `@v-miniapp/cli` and `@v-miniapp/apis` |
| **v-miniapp-ui-react** | UI components, routing, theming, design tokens with `@v-miniapp/ui-react`          |

## Resources

- [Developer](https://developer.v-app.vn/)
- [V-App](https://v-app.vn/)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [Agent Skills Specification](https://agentskills.io/specification)

## License

MIT
