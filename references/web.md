## TypeScript Web Reference (`@v-miniapp/ai/web`)

This document provides TypeScript + React guidance for building AI widgets with `@v-miniapp/ai/web`.
It focuses on hook usage patterns, server-widget contracts, and a concrete implementation based on `ai-app-todo/web`.

---

## Overview

Use `@v-miniapp/ai/web` to:

- Build widget UI in React.
- Read tool invocation/result state from host.
- Trigger user-driven MCP tool calls.
- Access host context (layout, display mode, user info).
- Persist lightweight widget-local state.

---

## Quick Reference

### Key Imports

```tsx
import {
  getStructuredResult,
  renderWidget,
  useCallTool,
  useToolInfo,
} from '@v-miniapp/ai/web'
import { useState } from 'react'
```

### Typical Widget Bootstrapping

```tsx
function App() {
  const toolInfo = useToolInfo<'list-todos'>()
  const data = getStructuredResult(toolInfo)

  if (toolInfo.status === 'pending') return <Skeleton />
  if (toolInfo.status === 'error') return <Error message={error.message} />
  return <div>{data?.todos?.length ?? 0}</div>
}

renderWidget(<App />)
```

### Active Tool Call Pattern

```tsx
const addTodoTool = useCallTool('add-todo')
const result = await addTodoTool.callTool({ text: 'Buy milk' })
const todos = getStructuredResult(result)?.todos ?? []
```

---

## Exports

`@v-miniapp/ai/web` exports:

- `callTool(name, args)` (imperative helper)
- `useCallTool(name)`
- `useToolInfo<'tool-name'>()`
- `useHostContext()`
- `useDisplayMode()`
- `useLayout()`
- `useUser()`
- `useWidgetState(defaultState?)`
- `useSendFollowUpMessage()`
- `getStructuredResult(stateOrResult)`
- `renderWidget(component, config?)`
- `IDeclareServer`, `IServer`, `ITools`, `IResourceName` (types)

---

## Core Hooks and Functions

### `useToolInfo<T>()`

Use for passive, host-provided initialization state:

- Reads initial tool input/result when widget opens.
- Returns status (`idle | pending | success | error`) and state fields.
- Best for initial hydration.

Important:

- This state is initialization-oriented.
- After active calls with `useCallTool(...).callTool(...)`, do not expect `useToolInfo` to auto-refresh with the new result.
- `T` should cover every tool that can initialize the widget. If the widget is used with multiple tools, pass a union of all supported tool names.

Example:

```ts
const toolInfo = useToolInfo<'list-todo' | 'add-todo'>()
```

For example, a todo list widget that is used by both the `list-todo` and `add-todo` tools should use `useToolInfo<"list-todo" | "add-todo">()`.

### `useCallTool(name)`

Use for user-driven actions (button click, form submit):

- Returns `callTool(input)` plus request status flags.
- Exposes pending/error state per action.
- Recommended: one `useCallTool` per interaction intent.

### `getStructuredResult(stateOrResult)`

Safe helper to extract `structuredContent` from:

- `useToolInfo()` state
- `useCallTool()` state
- Raw `callTool` result

Returns `undefined` when state is not successful or no structured payload exists.

### `useHostContext()`, `useLayout()`, `useDisplayMode()`, `useUser()`

Use for host-aware UI behavior:

- `useHostContext()`: full host context stream.
- `useLayout()`: size/safe-area/theme values for responsive layout.
- `useDisplayMode()`: request view mode updates.
- `useUser()`: session-stable user metadata.

### `useWidgetState(defaultState?)`

State synchronized with host widget state:

- Suitable for lightweight persisted UI flags.
- Avoid global mutable variables for this use case.

### `useSendFollowUpMessage()`

Request host to send a user-authored follow-up prompt/message.

### `renderWidget(component, config?)`

Widget entry mount helper:

- Call once in entry file (`index.tsx`/`main.tsx`).
- Wraps app with internal provider setup.

---

## Relationship with `@v-miniapp/ai/apis`

- Prefer `@v-miniapp/ai/web` for React widget code (hook-first API).
- Use `@v-miniapp/ai/apis` for non-React or imperative integration layers.
- Both modules share bridge concepts, but `web` adds React state ergonomics.

---

## Reference Implementation (From `ai-app-todo/web`)

The template demonstrates a complete widget flow:

- Initial hydration from `useToolInfo<'list-todos'>()`.
- Active operations via separate hooks:
  - `useCallTool('add-todo')`
  - `useCallTool('list-todos')`
  - `useCallTool('toggle-todo')`
  - `useCallTool('delete-todo')`
- Consistent parsing with `getStructuredResult(...)`.
- Local form and list state managed with React `useState`.
- `renderWidget(<TodoApp />)` as entrypoint.

### Structure used in template

```text
web/
  src/
    widgets/
      manage-todos/
        index.tsx
        index.css
    locales/
      en.json
      vi.json
      index.ts
    styles/
      global.css
    global.d.ts
    vite.config.ts
```

### Widget CSS entry pattern

Each widget should keep its stylesheet entry at `/web/src/widgets/<widget-name>/index.css` and import the shared `/web/src/styles/global.css` from there:

```css
@import '../../styles/global.css';
```

This ensures every widget gets the same global Tailwind and shared UI base styles before applying widget-local rules. Prefer importing `./index.css` from the widget entry component rather than importing `global.css` directly in the component file.

### `global.d.ts` typing contract pattern

The template augments module types so web code knows the actual server contract:

```ts
import type { IServer as ICustomServer } from '../../server/src'

declare module '@v-miniapp/ai/web' {
  interface IDeclareServer {
    server: ICustomServer
  }
}
```

This enables type-safe tool names and payloads in hooks like `useToolInfo` / `useCallTool`.

---

## End-to-End Example Pattern (Todo Widget)

```tsx
import {
  getStructuredResult,
  renderWidget,
  useCallTool,
  useToolInfo,
} from '@v-miniapp/ai/web'
import { useState, useEffect } from 'react'

function TodoWidget() {
  const toolInfo = useToolInfo<'list-todos'>()
  const initialTodos = getStructuredResult(toolInfo)?.todos ?? []

  const [text, setText] = useState('')
  const [todos, setTodos] = useState(initialTodos)
  useEffect(() => {
    setTodos(initialTodos)
  }, [initialTodos])

  const addTodoTool = useCallTool('add-todo')
  const toggleTodoTool = useCallTool('toggle-todo')
  const deleteTodoTool = useCallTool('delete-todo')

  const loading =
    addTodoTool.isPending ||
    toggleTodoTool.isPending ||
    deleteTodoTool.isPending

  const handleAdd = async () => {
    const value = text.trim()
    if (!value) return
    const result = await addTodoTool.callTool({ text: value })
    setTodos(getStructuredResult(result)?.todos ?? [])
    setText('')
  }

  const handleToggle = async (id: string) => {
    const result = await toggleTodoTool.callTool({ id })
    setTodos(getStructuredResult(result)?.todos ?? [])
  }

  const handleDelete = async (id: string) => {
    const result = await deleteTodoTool.callTool({ id })
    setTodos(getStructuredResult(result)?.todos ?? [])
  }

  return (
    <div>
      <button onClick={handleAdd} disabled={loading || !text.trim()}>
        Add
      </button>
      {todos.map(todo => (
        <div key={todo.id}>
          <span>{todo.text}</span>
          <button onClick={() => handleToggle(todo.id)}>Toggle</button>
          <button onClick={() => handleDelete(todo.id)}>Delete</button>
        </div>
      ))}
    </div>
  )
}

renderWidget(<TodoWidget />)
```

---

## Localization Pattern

Template setup on `/web/src/locales/index.ts`:

```ts
import { initLocales } from '@v-miniapp/ui-react'
import en from './en.json'
import vi from './vi.json'

initLocales({
  resources: { en, vi },
})
```

Guidelines:

- Keep translation keys stable and small.
- `en.json` and `vi.json` must use a flat `string: string` shape only; never use nested objects.
- Load locale setup once near widget entry imports.

---

## Build Setup Pattern (`vite.config.ts`)

Template uses:

- `@vitejs/plugin-react`
- `@tailwindcss/vite`
- `vite-plugin-singlefile`

This keeps widget output compact and host-embedding friendly.

---

## UI State and Interaction Best Practices

### State flow

- Use `useToolInfo` for initial hydration only.
- Store mutable UI data in component state with `useState`; use `useWidgetState` when that state must be persisted via host/server widget state.
- Update local state from each active `callTool` result.

### Tool calls

- Keep one `useCallTool` hook per action for clear status boundaries.
- Compute a combined loading state when multiple actions can run.
- Disable destructive or repeated actions while pending.

### Data contract

- Parse every tool result through `getStructuredResult(...)`.
- Keep expected top-level shape stable (for example `todos`).
- Avoid ad-hoc casting against unknown result objects.

---

## Common Pitfalls

Avoid:

- Assuming `useToolInfo` updates after active calls.
- Sharing one `useCallTool` for unrelated actions with different UX states.
- Reading raw `result.structuredContent` everywhere instead of `getStructuredResult`.
- Coupling widget rendering to unstable server field names.

---

## Quality Checklist (Web Widget)

Before finalizing:

- [ ] Widget mounts via `renderWidget(<App />)`.
- [ ] Initial data hydration uses `useToolInfo` + `getStructuredResult`.
- [ ] User actions use `useCallTool(...).callTool(...)`.
- [ ] Pending/error states are handled in UI.
- [ ] Server result parsing is centralized through `getStructuredResult`.
- [ ] Host-related behavior uses the correct hooks (`useLayout`, `useDisplayMode`, etc.).
- [ ] Type augmentation in `global.d.ts` is aligned with actual server exports.
- [ ] Locale initialization is loaded once and translation keys are valid.
