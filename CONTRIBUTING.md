# Contributing to agent-browser

Thank you for your interest in contributing! This guide covers everything you need to set up your dev environment, understand the coding standards, and get your PR merged.

## Development Setup

### Prerequisites

- **Node.js** 20+
- **pnpm** 8+ (`npm install -g pnpm`)
- **Rust** (for native binary builds; [install via rustup](https://rustup.rs))
- **Chromium** (downloaded automatically via `agent-browser install`, or manually via `npx playwright install chromium`)

### Clone & Install

```bash
git clone https://github.com/dextonai/agent-browser
cd agent-browser
pnpm install
```

### Build

```bash
# Build TypeScript (daemon + CLI wrapper)
pnpm build

# Build native Rust binary (requires Rust toolchain)
pnpm build:native

# Build for all platforms
pnpm build:all-platforms
```

### Run Tests

```bash
pnpm test          # Run all tests (vitest)
pnpm test:watch    # Run tests in watch mode
```

### Type Checking & Formatting

```bash
pnpm typecheck     # TypeScript type check (no emit)
pnpm format        # Format code with Prettier
pnpm format:check  # Check formatting without rewriting
```

### Install Globally (for local CLI use)

```bash
pnpm build:native
pnpm build
npm run -w . link   # or: npx agent-browser install
```

## Coding Style

- **TypeScript**: Follow the existing conventions in `src/`. Use `pnpm format` before committing.
- **Rust**: Follow Rust idioms; run `cargo fmt` before committing.
- **Prettier** is configured via `.prettierrc` — all TypeScript files should be formatted before PR.
- **Husky** pre-commit hooks run `pnpm format:check` and `pnpm typecheck` on commit.

## Project Structure

```
src/           — TypeScript daemon and CLI source
cli/           — Rust CLI source (Cargo workspace)
dist/          — Compiled JavaScript output (gitignored)
test/          — Test files
skills/        — Claude Code skill definitions
docs/          — Documentation
bin/           — Built native binaries (gitignored)
```

## Submitting a PR

1. **Fork** the repository and create a feature branch:
   ```bash
   git checkout -b feat/your-feature-name
   ```

2. **Make your changes.** Ensure all tests pass and types are clean:
   ```bash
   pnpm build
   pnpm test
   pnpm typecheck
   pnpm format
   ```

3. **Commit** using [Changesets](https://github.com/changesets/changesets) for versioning:
   ```bash
   pnpm changeset
   ```
   Follow the prompts to describe your change. This creates a `.changeset/` file that handles versioning on merge.

4. **Push** and open a pull request against `main`. Reference the relevant issue (e.g., `Closes #123`).

5. CI runs automatically. All checks must pass before merge.

## Reporting Issues

- Search existing issues before opening a new one.
- Include: OS, Node.js version, `agent-browser --version`, and a minimal reproduction.
- For bugs, include debug output: `agent-browser --debug <command>`

## Code of Conduct

Be respectful and constructive. We follow the [Contributor Covenant](https://www.contributor-covenant.org/).
