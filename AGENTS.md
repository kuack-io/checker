# Kuack Checker

Rust 2024 dual-target HTTP endpoint performance checker that serves as Kuack's reference native + browser WASM workload (`ghcr.io/kuack-io/checker`).

## Architecture and Key Paths

- `Cargo.toml` - Feature/target dependencies for native (`x86_64-unknown-linux-gnu`), WASI (`wasm32-wasip2`), and browser WASM (`wasm32-unknown-unknown` via `wasm-bindgen`).
- `src/lib.rs` - Shared checker logic and browser entry point (`window.runAgentMain`).
- `src/main.rs` - Native CLI entry point reading `TARGET_URL`.
- `tests/` - Integration tests (using `wiremock`).
- `docker/`, `test-browser.html`, `scripts/` - Container build targets (`runtime-linux`, `runtime-wasm`) and manual browser test harness.

## Cross-Repo Contracts

- Used as the primary demo and test workload in `../kuack`, `../helm`, and `../e2e`.
- Keep the `TARGET_URL` env var contract, `window.runAgentMain` signature, and image tags compatible with `../agent` and `../e2e`.

## Development and Verification

- `make check` - Runs `fmt`, `lint` (`clippy -D warnings`), `audit`, `deny`, `test`, and `coverage` (`cargo tarpaulin --fail-under 90`).
- `make build-all` - Builds both Linux and browser WASM (`wasm-pack build --target web`) artifacts.
- `make run-linux` / `make run-browser` - Local smoke tests.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust, this repo) | `.` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
