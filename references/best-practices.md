## MCP App Best Practices (V AI App)

This guide defines practical best practices for building MCP apps with `@v-miniapp/ai` in a reusable, domain-agnostic way.

## Quick Reference

### Project Defaults

- Prefer `pnpm` and Node.js `>=22`
- Keep runtime split clear: `server/` for MCP logic, `web/` for widgets
- Start from `ai-app-blank` unless the user requests a specific template

### Tool Naming

- Use kebab-case for MCP tool names
- Prefer verb-first names: `list-items`, `create-item`, `update-item`, `delete-item`
- Keep names specific and discoverable; avoid ambiguous labels

### Response Contract

- Return stable `structuredContent` for machine use
- Return concise human-readable `content` for model/user readability
- Keep response shape consistent across successful calls
- Prefer `createStructuredResult(...)` over ad-hoc response objects to keep tool output consistent
- When returning data for `uiResource`, pass an empty second argument to `createStructuredResult(...)` to avoid fallback text content
- When using `sendFollowUpMessage(...)` to open an item detail view, include both the item display name and stable ID in the prompt to avoid ambiguity across similarly named records, for example: `Xem chi tiết todo "Làm việc nhóm" (ID: 123)`

### Transport

- Prefer Streamable HTTP for app-style deployments and multi-client usage
- Use stdio for local-only CLI or single-session integrations
- Avoid adding transport-specific logic into tool business handlers

### Pagination and Filtering

- Support `limit` (and `offset` or cursor) for list/search tools
- Prefer one list/search tool with as many optional filters as practical
- Typical optional filters include `search`, `sortBy`, `status`, `category`, and numeric/date ranges such as `pricingMin`/`pricingMax`
- Return pagination metadata (`has_more`, `next_offset`, `total_count`)
- Never fetch/process all records if a partial result is enough

---

## 1) Architecture and Boundaries

Follow clear responsibilities:

- `server/src/index.ts`: bootstrap transport/runtime
- `server/src/tools/*`: one focused handler per tool
- `server/src/resources/*`: UI/skill/resource registration
- `web/src/widgets/*`: React widget entry and interaction
- `skills/*/SKILL.md`: packaged usage guidance for the agent

Principles:

- Keep business logic close to tool handlers; extract shared services when logic repeats
- Do not mix widget rendering concerns into server business logic
- Treat server output as a contract consumed by widget and host

---

## 2) Tool Design and Naming

### Naming rules

- Use clear, action-oriented kebab-case names
- Keep a consistent pattern across related tools (`list-*`, `create-*`, `update-*`, `delete-*`)
- Choose names users and agents can infer from intent without reading source code

### Design rules

- One tool should do one clear job
- Keep `inputSchema` deterministic and strictly validated
- Write descriptions that match actual behavior and side effects
- If a tool can fail from common input mistakes, mention expected constraints in description

Examples:

- Good: `update-profile` (clear action + resource)
- Weak: `process-data` (unclear behavior)

---

## 3) Server-Widget Data Contract

Tool outputs should be predictable and stable.

Recommended contract:

- `structuredContent`: canonical typed payload for UI and machine logic
- `content`: concise text summary for conversational clarity
- Optional metadata fields only when actually consumed by client logic

Guidelines:

- Keep field names stable (for example: `items`, `id`, `status`, `updatedAt`)
- Do not return different top-level shapes for equivalent success paths
- Include enough data for widget hydration to avoid immediate follow-up tool calls

---

## 4) Transport Strategy

### Streamable HTTP (default for app templates)

Use when:

- Hosting as a service
- Supporting multiple concurrent clients
- Integrating with host, inspector, or remote environments

Benefits:

- Better fit for MCP app hosting flows
- Clear request/response lifecycle and extensibility

### stdio

Use when:

- Running local integrations as subprocesses
- Building desktop/local automation workflows

Note:

- Do not log operational output to stdout in stdio mode (use stderr for logs)

---

## 5) Pagination, Limits, and Context Control

For list/search style tools:

- Always honor `limit`
- Add `offset`/cursor support for scalable reads
- Keep filters optional unless they are truly required by the domain
- Combine pagination with flexible filters so users can query by different goals without needing extra tools
- Return `total_count` and continuation fields where feasible
- Keep default limit moderate (typically 20-50)

Why:

- Reduces model context load
- Improves responsiveness
- Prevents expensive full-dataset reads

---

## 6) Error Handling and Safety

### Error responses

- Provide actionable messages (what failed + likely fix)
- Avoid exposing internal stack traces or implementation details
- Keep error wording specific to tool intent and input constraints

### Input and operation safety

- Validate all tool inputs via schema-level validation
- Enforce size/range limits for text and numeric parameters
- Sanitize external identifiers/paths/URLs where relevant
- For destructive actions, clearly communicate what will be changed

---

## 7) Resource and Skill Integration

For apps with widget UI and packaged skills:

- Register UI resources intentionally and keep resource names stable
- Bind skills to the right tool set, avoiding broad/unrelated bindings
- Keep SKILL instructions procedural and trigger-oriented (when to use + how to use)
- Ensure skill examples match real tool names and response shapes

---

## 8) Testing and Verification Checklist

Minimum checks before delivery:

- Functional:
  - valid input path returns expected `structuredContent`
  - invalid input path returns actionable errors
- Contract:
  - output shape remains stable across code paths
  - widget can parse and render without fallback hacks
- Runtime:
  - dev server starts cleanly
  - no transport-level misconfiguration
- Quality:
  - no duplicated logic across tool files
  - clear naming and descriptions

---

## 9) Common Anti-Patterns

Avoid:

- Generic tool names that hide intent
- Returning only prose text without machine-usable structure
- Overloaded “do everything” tools
- Unbounded list endpoints with no pagination
- Widget logic depending on unstable server response fields

---

## 10) Practical Standard for New Tools

When adding a new tool in this repository, align with this baseline:

1. Define a clear, verb-first kebab-case name
2. Add strict `inputSchema` and concise description
3. Return stable `structuredContent` and readable `content`
4. Include pagination/filtering when listing data, with broad optional filters where possible
5. Verify end-to-end behavior with widget/host flow
