## Project Structure

```text
{project}/
├── server/                       # Server-side code
│   └── src/
│       ├── index.ts              # McpServer entry, register resources/skills/tools, run
│       └── tools/                # Tool handlers, one file per tool
├── web/
│   ├── src/
│   │   ├── widgets/              # Widget UI (React)
│   │   │   └── <widget-name>/
│   │   │       ├── index.tsx     # Widget entry component
│   │   │       └── index.css     # Widget styles
│   │   ├── locales/              # i18n resources
│   │   │   ├── en.json
│   │   │   ├── vi.json
│   │   │   └── index.ts
│   │   ├── styles/               # Shared global styles
│   │   ├── global.d.ts           # Frontend global type declarations
│   │   └── vite.config.ts        # Vite config for widget build
├── skills/
│   └── <skill-name>/SKILL.md     # Bundled skill definitions
├── app-config.json               # App metadata/config
├── package.json
├── eslint.config.js
├── tsconfig.json                 # Client/shared TypeScript config
└── tsconfig.server.json          # Server TypeScript config
```

## Mapping with project files

### `server/`

- `server/src/index.ts`: server entry point, typically initializes `McpServer`, registers resources/skills/tools, and starts the server.
- `server/src/tools/*.ts`: each file defines one tool handler (usually including config metadata and input/output logic).
- `server/src/<data-or-services>/*` (optional): data access layers, business services, or API adapters shared across multiple tools.

### `web/`

- `web/src/widgets/<widget-name>/index.tsx`: widget entry component; renders the UI and calls tools/resources to fetch data.
- `web/src/widgets/<widget-name>/index.css`: widget-specific styles.
- `web/src/locales/en.json`, `web/src/locales/vi.json`: language-specific i18n strings.
- `web/src/locales/index.ts`: i18n initialization entry point.
- `web/src/styles/*`: shared styles used across widgets.
- `web/src/global.d.ts`: global type declarations, often used to map contracts between web and server.
- `web/src/vite.config.ts`: frontend/widget build configuration.

### `skills/`

- `skills/<skill-name>/SKILL.md`: defines a packaged skill behavior; can bind relevant tools/resources per use case.

### TypeScript configs

- `tsconfig.json`: TypeScript config for web/widget code.
- `tsconfig.server.json`: TypeScript config for server code.

## `app-config.json` fields (general)

Example:

```json
{
  "name": "{{PROJECT_NAME}}",
  "appId": "ai-todo",
  "version": "1.0.0",
  "description": "A TODO app built as an AI App with React UI."
}
```

- `name`
  - Display name of the app.
  - Can be a template placeholder and replaced during project generation.
  - Commonly used by tooling to display app information.

- `appId`
  - App identifier: lowercase letters, numbers, hyphen (-) and underscore (\_) support, special characters are not supported.
  - Used as identity in local tooling, inspect, or tunnel flows.

- `version`
  - Metadata version of the app config.
  - Useful for app/release lifecycle management and runtime metadata synchronization.

- `description`
  - Short description of the app.
  - Used to provide app context in tooling/inspector views.

## Notes for Agent Skill

- When explaining project structure, prioritize generic patterns first and provide concrete examples only when requested.
- Do not explain `package.json` and `eslint.config.js` in detail by default.
- If the user asks about a specific command/flow, verify the actual field naming in that project (for example `appId`/`name` vs `appIdentifier`/`appName`).
