# CLI Reference (`@v-miniapp/cli`)

Use this reference when the task involves scaffolding projects, local development, inspector, build/deploy, auth, or tunnel workflows through `v-cli`.

## Core commands

### Create project

```bash
v-cli create [project-name] --ai-app --ai-template ai-app-blank --pm pnpm --install
```

Common options:

- `--ai-app`
- `--ai-template <ai-app-blank|ai-app-todo>`
- `--framework <react>`
- `--css <tailwind|none>`
- `--pm <pnpm|npm|yarn>`
- `--install`
- `--token <token>`

### List templates

```bash
v-cli list
# alias: v-cli ls
```

### Start dev runtime

```bash
v-cli dev
```

Common options:

- `-e, --env <env>`
- `--token <token>`
- `--framework-url <url>`
- `--simulator-url <url>`
- `--host <host>`
- `--host-port <number>`
- `--remote-host <host>`
- `--remote-port <number>`
- `--no-frame`
- `--no-open`
- `--no-toolbar`
- `--preview`
- `--config <path>`

### Launch MCP inspector

```bash
v-cli inspect
```

Common options:

- `-e, --env <env>`
- `--token <token>`
- `--server-port <number>`
- `--config <path>`
- `--ngrok`
- `--ngrok-token <token>`

### Build and deploy

```bash
v-cli build
v-cli deploy
```

Build options:

- `-e, --env <env>`
- `--framework-url <url>`
- `--token <token>`
- `--config <path>`

Deploy options:

- `-e, --env <env>`
- `--framework-url <url>`
- `--token <token>`
- `-t, --tool <cli|extension>`
- `--no-verify`
- `--clean-framework`

### Authentication

```bash
v-cli login
v-cli whoami
v-cli logout
```

### Utilities

```bash
v-cli healthcheck
v-cli version-check
v-cli tunnel -p <number>
```

Aliases:

- `v-cli health` -> `healthcheck`
- `v-cli vc` -> `version-check`

## Global options and behavior

- `-e, --env <env>` (default `prod`)
- `-d, --debug`
- `--no-version-check`

Notes:

- Version validation runs on `dev`, `login`, and `deploy` unless disabled.
- `--token` is command-scoped (not a global option).

## Recommended AI app bootstrap flow

```bash
v-cli login
v-cli create my-ai-app --ai-app --ai-template ai-app-blank --pm pnpm --install
cd my-ai-app
v-cli inspect
```

## Practical guidance

- Prefer `inspect` when validating MCP server + widget contracts.
- Use `dev` when you need simulator/runtime behavior, not only inspector.
- When troubleshooting, rerun with `--debug` and capture command output.
# CLI Commands

Command-line interface commands from `@v-miniapp/cli` (program name: `v-cli`).

---

## Important:

- Build and deploy is not yet supported for AI apps

## Global Options

These options are available at the root CLI level:

- `-e, --env <env>`: Target environment (default: `prod`)
- `-d, --debug`: Enable verbose logs
- `--no-version-check`: Skip CLI version validation in supported commands

Notes:

- Version validation runs only for `dev`, `login`, and `deploy` (unless disabled via `--no-version-check`).
- `--token <token>` is command-scoped (not global) and available on selected commands.

---

## Project Setup

### create

Create a new project from template.

```bash
v-cli create [project-name]
```

Options:

- `--ai-app`: Create an AI App
- `--ai-template <template>`: AI template (`ai-app-blank`, `ai-app-todo`)
- `--framework <framework>`: UI framework (`react`)
- `--css <framework>`: CSS framework (`tailwind`, `none`)
- `--pm <manager>`: Package manager (`pnpm`, `npm`, `yarn`)
- `--install`: Install dependencies
- `--token <token>`: Use this token instead of local credentials

### list (ls)

List available project templates.

```bash
v-cli list
# or
v-cli ls
```

---

## Development

### dev / inspect

Launch MCP Inspector for current project.

```bash
v-cli inspect
```

Options:

- `-e, --env <env>`: Target environment
- `--token <token>`: Use this token instead of local credentials
- `--server-port <number>`: MCP server port
- `--config <path>`: Vite config path
- `--ngrok`: Use ngrok tunnel
- `--ngrok-token <token>`: Ngrok auth token

Note:

- After running, read the script output to check whether the command has errors.

---

## Build & Deploy

### build

Compile and bundle project.

```bash
v-cli build
```

Options:

- `-e, --env <env>`: Target environment
- `--framework-url <url>`: Override framework runtime URL (non-production only)
- `--token <token>`: Use this token instead of local credentials
- `--config <path>`: Vite config path

### deploy

Deploy project.

```bash
v-cli deploy
```

Options:

- `-e, --env <env>`: Target environment
- `--framework-url <url>`: Override framework runtime URL (non-production only)
- `--token <token>`: Use this token instead of local credentials
- `--tool <tool>`: Deploy tool (`cli`, `extension`, default: `cli`)
- `--no-verify`: Deploy without scanning project
- `--clean-framework`: Remove framework runtime script

---

## Authentication

### login

Login with V-ID.

```bash
v-cli login
```

Options:

- `-e, --env <env>`: Target environment

### logout

Clear local credentials and logout.

```bash
v-cli logout
```

### whoami

Show current user information.

```bash
v-cli whoami
```

---

## Utilities

### healthcheck (health)

Verify status of system services.

```bash
v-cli healthcheck
# or
v-cli health
```

Options:

- `-e, --env <env>`: Target environment

### version-check (vc)

Check for CLI updates and new releases.

```bash
v-cli version-check
# or
v-cli vc
```

### tunnel

Open tunnel to expose a local port.

```bash
v-cli tunnel -p <number>
```

Options:

- `-p, --port <number>`: Local port to tunnel (required)
- `--app-id <id>`: Mini app ID (defaults to `appIdentifier` in `app-config.json`)
- `-e, --env <env>`: Target environment
- `--token <token>`: Use this token instead of local credentials

---

## Quick Workflows

Initial setup:

```bash
v-cli login
v-cli create my-app
cd my-app
v-cli inspect
```

Build and deploy:

```bash
v-cli build
v-cli deploy
```
