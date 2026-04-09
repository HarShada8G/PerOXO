# Contributing to PerOXO

Thanks for your interest in contributing.

This repository contains multiple Rust services that work together:

- `peroxo` (main WebSocket/chat gateway)
- `chat-service` (chat persistence + gRPC)
- `auth-service` (auth + token flows)
- `user-service` (user-related gRPC service)
- `rabbit_consumer` (background event/message consumers)

## What We Welcome

- Bug fixes
- Performance improvements
- Reliability and observability improvements
- Documentation updates
- Refactors that preserve behavior and improve clarity

## Before You Start

1. Open an issue (or comment on an existing one) for non-trivial changes.
2. Keep changes scoped to a clear problem.
3. Prefer small, reviewable pull requests.

## First-Time Setup (Beginner Friendly)

If this is your first open-source contribution, follow this exact order.

### 1. Install Required Tools

Install and verify these tools on your machine:

- Git
- Rust (stable toolchain)
- Docker Engine + Docker Compose plugin
- Protocol Buffers compiler (`protoc`)

Verify installation:

```bash
git --version
rustc --version
cargo --version
docker --version
docker compose version
protoc --version
```

If any command fails, install that tool first and retry.

### 2. Fork and Clone the Repository

1. Open the GitHub repository in your browser.
2. Click **Fork** to create your own copy.
3. Clone your fork locally:

```bash
git clone <your-fork-url>
cd PerOXO
```

4. Add the original repository as `upstream`:

```bash
git remote add upstream <original-repo-url>
git remote -v
```

### 3. Create a Feature Branch

Never work directly on `main`.

```bash
git checkout -b feat/short-description
```

Examples:

- `feat/improve-auth-docs`
- `fix/chat-service-timeout`
- `docs/contributing-pr-steps`

## Local Development Setup

### Prerequisites

- Rust toolchain (edition 2024 compatible)
- Docker + Docker Compose
- `protoc` (for protobuf/gRPC code generation used by `build.rs`)

### 0. Start in the Repo Root

Run all root-level commands from the project root (the folder containing
`docker-compose.yaml`, `Makefile`, and service directories):

```bash
pwd
ls
```

### Start Infrastructure/Services

From the repo root:

```bash
docker compose up --build
```

This uses `docker-compose.yaml` and starts core dependencies and services
including ScyllaDB, RabbitMQ, Redis, chat services, and monitoring stack.

To stop:

```bash
docker compose down
```

### Optional: Start Fresh if Something Looks Broken

If containers are in a bad state, reset local containers and volumes:

```bash
docker compose down -v
docker compose up --build
```

Note: `-v` removes local Docker volumes for this project (database data included).

### Sanity Check (Quick)

After startup, confirm containers are running:

```bash
docker compose ps
```

You can also check logs:

```bash
docker compose logs -f --tail=100
```

## Build, Format, Lint, Test

### Format

Run formatting across key service directories:

```bash
make fmt
```

Or format a specific crate:

```bash
cd peroxo && cargo fmt
```

### Build / Check

Run these commands in each changed crate directory (`peroxo`, `chat-service`,
`auth-service`, `user-service`, `rabbit_consumer`):

```bash
cargo check
cargo clippy -- -D warnings
cargo test
```

If a crate has no tests yet, still run `cargo test` to ensure test targets compile.

## Make Your Change Safely

Recommended workflow:

1. Pick one small task.
2. Make code or docs changes in your feature branch.
3. Run format, lint, and tests for changed crates.
4. Re-check what changed:

```bash
git status
git diff
```

5. Commit with a clear message:

```bash
git add .
git commit -m "feat: short summary of change"
```

Commit message examples:

- `fix: handle rabbitmq reconnect on startup`
- `docs: add beginner contribution setup`
- `refactor: isolate message router error handling`

## Environment and Secrets

- Do not commit secrets, tokens, or production credentials.
- Keep local secrets in environment files (for example, `auth-service/.env`) or shell env vars.
- If you add a new required env var, document it in `README.md`.

## Protocol Buffers and API Changes

If you change files under any `proto/` directory:

1. Regenerate/compile through normal crate builds (`cargo build` / `cargo check`).
2. Update all impacted services to keep gRPC contracts in sync.
3. Mention breaking API changes clearly in the pull request description.

## Create a Pull Request (Step by Step)

### 1. Push Your Branch

```bash
git push -u origin feat/short-description
```

### 2. Sync With Latest Main (If Needed)

If your branch is old or has conflicts:

```bash
git fetch upstream
git rebase upstream/main
```

Then push again:

```bash
git push --force-with-lease
```

### 3. Open the PR on GitHub

1. Go to your fork on GitHub.
2. Click **Compare & pull request**.
3. Set base repository/branch to original repo `main`.
4. Add a clear title and description.

Suggested PR template:

- Summary: what changed
- Motivation: why this was needed
- Testing: exact commands you ran
- Breaking changes: yes/no (+ details)

### 4. Respond to Review Feedback

If reviewers request changes:

1. Update your local branch.
2. Re-run checks.
3. Commit and push again.

The PR updates automatically.

## Code Style Guidelines

- Keep modules focused and cohesive.
- Prefer explicit error handling and meaningful logs.
- Avoid introducing global/shared mutable state where actor/message-passing patterns are expected.
- Preserve existing crate boundaries unless there is a strong reason to change them.

## Pull Request Checklist

Before opening a PR, ensure:

- [ ] Code is formatted (`cargo fmt` / `make fmt`)
- [ ] Lints pass (`cargo clippy -- -D warnings`)
- [ ] Tests pass for changed crates (`cargo test`)
- [ ] New behavior is documented (README/docs) when applicable
- [ ] Breaking changes are called out explicitly

In your PR description, include:

- What changed
- Why it changed
- How it was tested
- Any follow-up work or known limitations

## Keeping Your Fork Up to Date

Before starting a new contribution:

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

Then create a new feature branch from updated `main`.

## Reporting Bugs

Please include:

- Steps to reproduce
- Expected behavior
- Actual behavior
- Relevant logs/error messages
- Service(s) affected

## Security Issues

Do not open a public issue for sensitive vulnerabilities. Share details privately
with the maintainers/repository owner first.

Thanks for helping improve PerOXO.
