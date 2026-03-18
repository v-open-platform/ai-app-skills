## TypeScript MCP Server Reference (`@v-miniapp/ai/server`)

This document provides TypeScript-specific guidance for implementing MCP servers with `@v-miniapp/ai/server`.
It focuses on practical server composition, tool/resource registration, `zod` input schemas, and stable structured outputs.

---

## Overview

Use `@v-miniapp/ai/server` to:

- Build MCP backend handlers in TypeScript.
- Register tools/resources/prompts/skills.
- Return stable server-widget contracts via `createStructuredResult(...)`.

---

## Quick Reference

### Key Imports

```ts
import {
  McpServer,
  McpTool,
  createStructuredResult,
} from '@v-miniapp/ai/server'
import cors from 'cors'
import { z } from 'zod'
```

### Tool Registration Pattern

```ts
const tool = new McpTool({
  name: 'list-items',
  resourceName: 'manage-items',
  config: {
    title: 'List items',
    description: 'Return all items in store',
  },
  handler: async () => createStructuredResult({ items: [] }),
})
```

### Server Initialization

```ts
const server = new McpServer()
  .registerResource('manage-items')
  .registerTool(tool)
  .registerSkill('list-todos')
```

---

## Core Exports

`@v-miniapp/ai/server` exports:

- `McpServer`
- `createStructuredResult(structuredContent, text?)`
- `McpResource`, `McpTool`, `McpPrompt`, `McpSkill`
- Server type exports from `types/mcp-server`

---

## `McpServer` Runtime Model

### Constructor

```ts
new McpServer(options?: IMcpServerOptions)
```

Behavior:

- Wraps MCP SDK server + Express transport.
- Server info fallback order:
  1. `options.serverInfo`
  2. environment (`MCP_APP_NAME`, `MCP_APP_SERVER_NAME`, `MCP_APP_VERSION`, `MCP_APP_SERVER_VERSION`)
  3. defaults (`mcp-server`, `1.0.0`)
- Supports loading `server/.env` when present.

### Startup and Middleware

- `server.use(middleware)` registers Express middleware (for example `cors()`).
- `server.run()` starts the server

### Registration APIs

- `registerTool(config)`
- `registerResource(config)`
- `registerPrompt(config)`
- `registerSkill(config)`
- Batch helpers: `registerResources([...])`, `registerSkills([...])`

Notes:

- `registerResource('name')` shorthand maps to `ui://widgets/<name>.html`.
- Registering a tool with `resourceName` links UI resource metadata for widget rendering.

---

## TypeScript Tool Design with `McpTool`

Use one file per tool under `server/src/tools/*`.
Define:

1. `name` (kebab-case, verb-first)
2. optional `resourceName` (when tool result maps to a widget)
3. `config` (`title`, `description`, optional `inputSchema`)
4. `handler` async function

Example with `zod` input schema:

```ts
import { McpTool } from '@v-miniapp/ai/server'
import { z } from 'zod'
import { createStructuredResult } from '@v-miniapp/ai/server'

export const addItemTool = new McpTool({
  name: 'add-item',
  resourceName: 'manage-items',
  config: {
    title: 'Add item',
    description: 'Create one new item',
    inputSchema: {
      text: z.string().min(1).max(200).describe('Item text'),
    },
  },
  handler: async ({ text }) => createStructuredResult({ text }),
})
```

---

## Response Contract: `createStructuredResult`

Use this helper for MCP-compatible output:

- `structuredContent`: canonical machine-readable payload for widget and model logic.
- `content`: optional human-readable text blocks.

```ts
return createStructuredResult({
  todos: [{ id: '1', text: 'Buy milk', completed: false }],
})
```

If `text` is omitted, content falls back to serialized `structuredContent`.

---

## Reference Implementation (From `ai-app-todo/server`)

The template server is composed from:

- `/server/src/index.ts`: server bootstrap + registrations + runtime start
- `/server/src/tools/*.ts`: focused handlers (`add`, `list`, `toggle`, `delete`)
- `/server/src/services/*.ts`: service to call to other service using Restful API or gRPC or ...

### `/server/src/index.ts` pattern

```ts
import { McpServer } from '@v-miniapp/ai/server'
import cors from 'cors'
import { addTodoTool } from './tools/add-tool'
import { deleteTodoTool } from './tools/delete-tool'
import { listTodoTool } from './tools/list-tool'
import { toggleTodoTool } from './tools/toggle-tool'

const server = new McpServer()
  .registerResources([
    {
      name: 'manage-todos',
      _meta: {
        ui: {
          csp: {
            resourceDomains: ['https://fonts.gstatic.com'],
          },
        },
      },
    },
  ])
  .registerSkills(['list-todos'])
  .registerTool(addTodoTool)
  .registerTool(listTodoTool)
  .registerTool(toggleTodoTool)
  .registerTool(deleteTodoTool)

server.use(cors())
server.run()
```

### Shared data/service layer pattern

`/server/src/service/todo.ts` centralizes reusable logic:

- `getTodos()`
- `addTodo(text)`
- `findTodo(id)`
- `removeTodo(id)`
- `todosResult()` returns `createStructuredResult({ todos })`

This keeps tool handlers thin and avoids code duplication.

### Tool behaviors in template

- `add-todo`: create a todo from `text`, return full list.
- `list-todos`: return full list.
- `toggle-todo`: flip `completed` flag by `id`, return full list.
- `delete-todo`: remove by `id`, return full list.

All four tools return the same top-level structure (`{ todos: Todo[] }`), which keeps the widget contract stable.

---

## Validation and Schema Guidance

Use `zod` in `config.inputSchema` for deterministic runtime validation:

- `z.string().min(...).max(...)` for bounded text inputs.
- `z.number().int().min(...)` for numeric controls.
- `z.enum([...])` for constrained options.
- Add `.describe(...)` for each field so agents/clients can infer usage.

For list/search tools, add pagination fields and prefer broad optional filters whenever possible so one tool can cover many user intents:

```ts
inputSchema: {
  limit: z.number().int().min(1).max(100).optional().describe('Maximum items to return'),
  offset: z.number().int().min(0).optional().describe('Pagination offset'),
  search: z.string().trim().min(1).optional().describe('Free-text search query'),
  sortBy: z
    .enum(['price-asc', 'price-desc', 'name-asc', 'name-desc'])
    .optional()
    .describe('Sort order'),
  pricingMin: z.number().min(0).optional().describe('Minimum price filter'),
  pricingMax: z.number().min(0).optional().describe('Maximum price filter'),
  status: z.enum(['draft', 'active', 'archived']).optional().describe('Product status'),
  category: z.string().min(1).optional().describe('Category identifier or slug'),
}
```

Guideline:

- Keep these filters optional unless the business rule truly requires them.
- Prefer a single discoverable `list-*` or `search-*` tool over multiple specialized variants like "list active products", "list cheap products", or "search products by category".
- When relevant, expose both text filters and range filters so users can ask naturally in different ways.

---

## Error Handling Strategy

Prefer actionable messages with likely fixes:

- Invalid input: state expected range/type.
- Missing record: mention missing identifier.
- Permission/external failure: include short next action.

Pattern:

```ts
try {
  // operation
  return createStructuredResult(result)
} catch (error) {
  return createStructuredResult({ error: 'Failed to update todo' })
}
```

Avoid leaking stack traces or internal implementation details.

---

## Naming Conventions

### Server

- Keep server identity generic and service-oriented.
- Avoid feature/version suffixes in names.

### Tools

- Use kebab-case names.
- Prefer verb-first and explicit intent:
  - `list-todos`
  - `add-todo`
  - `toggle-todo`
  - `delete-todo`

---

## Recommended File Layout

```text
server/
  src/
    index.ts
    services/
      todo.ts
    tools/
      add-tool.ts
      list-tool.ts
      toggle-tool.ts
      delete-tool.ts
```

Guideline:

- Keep shared business/data logic outside tool files when used by multiple handlers.
- Keep each tool file focused on schema + handler orchestration.

---

## Quality Checklist (TypeScript MCP Server)

Before finalizing:

- [ ] All tools have clear kebab-case names and accurate descriptions.
- [ ] `inputSchema` is explicit for tools that accept parameters.
- [ ] Tool outputs keep a stable `structuredContent` shape.
- [ ] Shared logic is extracted (no copy/paste across tool handlers).
- [ ] Resource registration is intentional and linked via `resourceName` when UI is needed.
- [ ] Runtime startup works with expected port fallback.
- [ ] Middleware setup (`server.use(...)`) does not break transport behavior.
- [ ] Dev run verifies basic tool calls and error paths.

---

## Minimal End-to-End Example

```ts
import {
  McpServer,
  McpTool,
  createStructuredResult,
} from '@v-miniapp/ai/server'

const listTodosTool = new McpTool({
  name: 'list-todos',
  config: {
    title: 'List todos',
    description: 'Return todo list',
  },
  handler: async () =>
    createStructuredResult({
      todos: [{ id: '1', text: 'Buy milk', completed: false }],
    }),
})

const server = new McpServer().registerTool(listTodosTool)
server.run()
```
