# Contributing to agent-browser

Thank you for your interest in contributing! This document covers everything you need to know to set up your development environment, follow our coding standards, and submit your first PR.

## Development Setup

### Prerequisites

- **Node.js** 20 or 22
- **pnpm** 9+
- **Rust** (optional, only needed for native CLI builds)
- **Chromium** (installed via `agent-browser install`)

### Setup Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/dextonai/agent-browser
   cd agent-browser
   ```

2. **Install dependencies**

   ```bash
   pnpm install
   ```

3. **Build the project**

   ```bash
   pnpm build
   ```

4. **Install Chromium (required for tests and local use)**

   ```bash
   pnpm exec playwright install --with-deps chromium
   # or via the CLI after a global install:
   agent-browser install --with-deps
   ```

5. **Run tests**

   ```bash
   pnpm test
   ```

6. **Typecheck**

   ```bash
   pnpm typecheck
   ```

### Optional: Build Native CLI

To build the native Rust CLI (much faster startup):

```bash
# Install Rust (https://rustup.rs) if you don't have it
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Build native binary
pnpm build:native

# Link globally
pnpm link --global
```

## Coding Style

- **No emojis in code or output.** Use Unicode symbols (checkmark, cross, arrow, warning) where needed.
- **CLI colored output** uses `cli/src/color.rs` — respects the `NO_COLOR` environment variable. Never use hardcoded ANSI escape codes.
- **CLI flags always use kebab-case** (e.g., `--auto-connect`, `--allow-file-access`). Never use camelCase for flags.
- **TypeScript formatting** is handled by Prettier. Run `pnpm format` before committing.

## Project Structure

```
agent-browser/
├── bin/              # Entry point scripts
├── cli/              # Rust CLI source
├── dist/             # Compiled TypeScript output
├── docs/             # Next.js documentation site
├── scripts/          # Build and utility scripts
├── skills/           # Claude skill definitions
├── src/              # TypeScript source (daemon, CLI wrapper)
└── test/             # Test fixtures and e2e tests
```

## Submitting a PR

1. **Fork the repository** and create a branch from `main`:

   ```bash
   git checkout -b feat/my-feature
   ```

2. **Make your changes** following the coding style above.

3. **Run checks** before committing:

   ```bash
   pnpm typecheck
   pnpm format
   pnpm test
   ```

4. **Commit** — use clear, concise commit messages. This project uses Conventional Commits.

5. **Push and open a PR** against `dextonai/agent-browser:main`.

6. **Reference the bounty** in your PR body if applicable:

   ```
   bounty:<bounty-id>
   ```

## Documentation Updates

When adding or changing user-facing features, update **all** relevant locations:

1. `cli/src/output.rs` — `--help` output
2. `README.md` — Options table and examples
3. `skills/agent-browser/SKILL.md` — AI agent workflow documentation
4. `docs/src/app/` — MDX documentation pages
5. Inline doc comments in source files

## Getting Help

- Open an issue for bugs or feature requests
- Check existing issues before duplicating
