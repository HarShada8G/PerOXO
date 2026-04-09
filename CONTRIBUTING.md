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

## Local Development Setup

### Prerequisites

- Rust toolchain (edition 2024 compatible)
- Docker + Docker Compose
- `protoc` (for protobuf/gRPC code generation used by `build.rs`)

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
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

If a crate has no tests yet, still run `cargo test` to ensure test targets compile.

## Environment and Secrets

- Do not commit secrets, tokens, or production credentials.
- Keep local secrets in environment files (for example, `auth-service/.env`) or shell env vars.
- If you add a new required env var, document it in `README.md`.

## Protocol Buffers and API Changes

If you change files under any `proto/` directory:

1. Regenerate/compile through normal crate builds (`cargo build` / `cargo check`).
2. Update all impacted services to keep gRPC contracts in sync.
3. Mention breaking API changes clearly in the pull request description.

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