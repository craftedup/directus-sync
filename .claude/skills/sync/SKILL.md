---
name: sync
description: Run directus-sync pull, diff, or push operations to synchronize Directus configurations between environments
argument-hint: "[pull|diff|push] [options]"
allowed-tools: Bash, Read, Glob, Grep
---

# Directus Sync Skill

You are helping the user run directus-sync operations to synchronize Directus instance configurations (schema, collections, specs) between environments.

## Arguments

The first argument (`$0`) is the operation: `pull`, `diff`, or `push`. Additional arguments (`$ARGUMENTS`) may include CLI flags.

- If no operation is provided, ask the user which operation they want to run.

## Prerequisites Check

Before running any sync command:

1. **Check for connection config** — Look for a config file (`directus-sync.config.js`, `.cjs`, or `.json` in the working directory) or environment variables (`DIRECTUS_URL`, `DIRECTUS_TOKEN` or `DIRECTUS_ADMIN_EMAIL`/`DIRECTUS_ADMIN_PASSWORD`). Also check for `.env` files that may contain these variables.
2. **Check if CLI is available** — In this monorepo, run via `npx directus-sync` or `node packages/cli/bin/index.js`. If working in a project that has `directus-sync` as a dependency, use `npx directus-sync`. Otherwise if inside the directus-sync repo itself, use `node packages/cli/bin/index.js` (ensure the CLI is built first with `npm run build --workspace=packages/cli`).
3. If no Directus URL or credentials are found, ask the user to provide them before proceeding.

## Operations

### `pull` — Fetch configurations from Directus

Pull the schema, collections, and specifications from a Directus instance and store them locally.

```bash
npx directus-sync pull [options]
```

After pulling, show the user a summary of what was saved by listing the contents of the dump directory (default: `./directus-config/`).

### `diff` — Preview changes

Show what would change if a push were applied, without modifying anything.

```bash
npx directus-sync diff --pretty-diff [options]
```

Always include `--pretty-diff` for human-readable output unless the user explicitly requests raw JSON.

### `push` — Apply configurations to Directus

**IMPORTANT: Always run a diff first before pushing.** Show the user the diff output and ask for explicit confirmation before proceeding with the push.

```bash
# Step 1: Show diff
npx directus-sync diff --pretty-diff [options]

# Step 2: After user confirms, push
npx directus-sync push [options]
```

If the diff shows no changes, inform the user and skip the push.

## Common Options

Pass through any additional CLI flags the user provides. Common ones include:

| Flag | Description |
|------|-------------|
| `-u, --directus-url <url>` | Directus instance URL |
| `-t, --directus-token <token>` | Access token |
| `-c, --config-path <path>` | Path to config file |
| `--dump-path <path>` | Base output directory (default: `./directus-config`) |
| `-o, --only-collections <list>` | Comma-separated list of collections to include |
| `-x, --exclude-collections <list>` | Comma-separated list of collections to exclude |
| `--no-snapshot` | Skip schema sync |
| `--no-collections` | Skip collections sync |
| `-d, --debug` | Enable debug logging |
| `-f, --force` | Force diff/push despite version mismatch |

## Supported Collections

The tool syncs these Directus collections: dashboards, flows, folders, operations, panels, permissions, policies, presets, roles, settings, translations.

## Error Handling

- If the command fails with a connection error, suggest checking the Directus URL and credentials.
- If it fails with a version mismatch, suggest using `--force` if the user wants to proceed anyway.
- If push fails with dependency issues, the tool retries automatically (up to 20 times by default). If it exceeds retries, suggest checking for circular dependencies or missing referenced items.
- If the extension ping fails, remind the user that `directus-extension-sync` must be installed on the target Directus instance.
