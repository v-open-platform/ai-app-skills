# APIs Reference (`@v-miniapp/ai/apis`)

Use this module for imperative bridge access outside normal React hook flows.

## When to use

- Calling tools from service/adaptor layers (non-hook code).
- Integrating with custom state managers.
- Running bridge operations in non-React contexts.

Prefer `@v-miniapp/ai/web` for standard React widget code.

## Exported surface

Default export `apis` exposes:

- `toolInput`
- `toolResult`
- `toolOutput`
- `toolResponseMetadata`
- `widgetState`
- `error`
- `hostContext`
- `isConnected`
- `isConnecting`
- `callTool(...)`
- `requestDisplayMode(...)`
- `sendFollowUpMessage(...)`
- `openDeeplink(...)`
- `setWidgetState(...)`

## Behavior notes

- `toolOutput` is a convenience accessor to `toolResult.structuredContent`.
- `toolResponseMetadata` is a convenience accessor to `toolResult._meta`.
- `callTool(name, args)` returns raw MCP call result; use `getStructuredResult(...)` from `@v-miniapp/ai/web` when parsing structured payload.

## Example pattern

```ts
import apis from '@v-miniapp/ai/apis'
import { getStructuredResult } from '@v-miniapp/ai/web'

export async function loadProfile() {
  const result = await apis.callTool('get-user-profile', { force: false })
  return getStructuredResult(result)
}
```

## Guardrails

- Keep bridge calls behind one adaptor/service layer.
- Validate outgoing payloads before calling bridge functions.
- Share tool-name constants to prevent string drift across server and UI.
- Handle error and disconnected states (`error`, `isConnecting`, `isConnected`).
