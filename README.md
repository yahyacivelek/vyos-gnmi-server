# VyOS gNMI Translation Daemon

A high-performance gNMI server for [VyOS](https://vyos.io/) that exposes a standard gNMI interface to northbound controllers and translates incoming configuration into native VyOS CLI commands using a generic, model-driven tree-walker.

> **Status:** Specification phase. See [`specs/001-vyos-gnmi-daemon/spec.md`](specs/001-vyos-gnmi-daemon/spec.md) for the full feature specification.

## Overview

```
gNMI Client ──► gNMI Server (this project) ──► Generic Tree Walker ──► VyOS CLI ──► VyOS Backend
```

Instead of feature-specific routing logic, the daemon uses a **VyOS-native YANG model** (1:1 structural mapping with the VyOS CLI) and a generic JSON-to-CLI tree walker. There is no static path-mapping table — translation is driven entirely by the YANG schema and the incoming `JsonIetfVal` payload.

## Goals

- Expose a gNMI-conformant configuration & operational-state target on VyOS
- Translate gNMI `Set` / `Get` requests into VyOS CLI commands generically (no per-feature glue)
- Map gNMI transactional intent (atomic set, commit-confirmed) directly onto VyOS session commands
- Stay strictly fail-fast: respect VyOS's single-writer constraint without queuing

## Scope

### In scope

- gNMI **`Capabilities`**, **`Get`**, **`Set`** RPCs
- Set operation modes: **`delete`**, **`update`**, **`replace`**
- **`gnmi-commit-confirmed`** extension (full surface: `commit` / `confirm` / `cancel` / `set_rollback_duration`, default 10-min rollback)
- Generic JSON-IETF → VyOS CLI tree walker (leaf-list arrays, presence nodes, boolean handling)
- Fail-fast concurrency: `FAILED_PRECONDITION` when the configuration lock is held
- TLS-mandatory transport with PAM-backed username/password authentication (mTLS optional)

### Out of scope

- gNMI **`Subscribe`** (streaming telemetry) — returns `UNIMPLEMENTED`
- **`union_replace`** Set mode — returns `UNIMPLEMENTED`
- Encodings other than **`JSON_IETF`** — return `UNIMPLEMENTED`
- Multi-level (`...`) path wildcards — return `UNIMPLEMENTED`
- Multi-origin transactional Sets

## Technology Stack

- **Language:** Rust
- **gRPC:** [`tonic`](https://github.com/hyperium/tonic)
- **Async runtime:** [`tokio`](https://tokio.rs/)
- **Data model:** Pre-existing VyOS-native YANG model
- **Backend:** Native VyOS configuration interface (privilege-elevated subprocesses under `vyattacfg`, or equivalent native API)
- **Auth:** Local PAM via gRPC metadata; optional mTLS

## Architecture

```
              ┌──────────────────┐
              │   gNMI Client    │
              │  (gnmic, etc.)   │
              └────────┬─────────┘
                       │ gRPC + TLS (+PAM auth)
                       ▼
              ┌──────────────────┐
              │   gNMI Server    │  Capabilities / Get / Set
              │  (tonic + tokio) │  fail-fast write lock
              └────────┬─────────┘
                       │ effective path = prefix + path
                       ▼
              ┌──────────────────┐
              │  Generic Tree    │  PathElem + JsonIetfVal
              │     Walker       │  → set / delete tokens
              └────────┬─────────┘
                       │ ordered: delete → replace → update
                       ▼
              ┌──────────────────┐
              │  VyOS Backend    │  configure / set / delete
              │ (vyattacfg etc.) │  commit / commit-confirm / save / discard
              └──────────────────┘
```

## Translation Example

```
gNMI Path:  /interfaces/ethernet[name=eth0]/address
JSON value: ["192.168.1.1/24", "10.0.0.1/24"]

Emitted VyOS commands:
  set interfaces ethernet eth0 address 192.168.1.1/24
  set interfaces ethernet eth0 address 10.0.0.1/24
```

Multi-key list elements use the YANG `key` statement order:

```
gNMI Path:  /network-instances/network-instance[name=DEFAULT]/protocols/protocol[identifier=ISIS][name=65497]
Emitted token order:
  network-instances network-instance DEFAULT protocols protocol ISIS 65497
```

## Transaction Semantics

**Atomic Set (no extension):**
1. Enter configure mode
2. Apply ordered `delete` → `replace` → `update` translations
3. `commit`
4. On success: `save`, release lock, return gRPC OK with one `UpdateResult` per operation
5. On failure: `discard`, release lock, return gRPC error

**Commit-Confirmed (extension):**
1. `commit` action with `id` + `rollback_duration` (default 10 min) → apply changes, hold lock
2. `confirm` (matching `id`) → `save`, release lock
3. `cancel` (matching `id`) → rollback, `discard`, release lock
4. `set_rollback_duration` (matching `id`, > 0) → reset timer
5. Timeout → automatic rollback, `discard`, release lock

## Project Status

This repository currently contains:

- ✅ Feature specification: [`specs/001-vyos-gnmi-daemon/spec.md`](specs/001-vyos-gnmi-daemon/spec.md)
- ✅ Quality checklist: [`specs/001-vyos-gnmi-daemon/checklists/requirements.md`](specs/001-vyos-gnmi-daemon/checklists/requirements.md)
- ✅ Spec Kit clarifications session (2026-05-07)
- ⏳ Implementation plan (`/speckit.plan`) — pending
- ⏳ Tasks (`/speckit.tasks`) — pending
- ⏳ Implementation — pending

Driven via [Spec Kit](https://github.com/github/spec-kit). See `.specify/` and `.windsurf/workflows/` for the workflow definitions.

## Quick Start

> Implementation pending — the commands below describe the **target** developer workflow once the daemon is built.

```bash
# Build (once implementation lands)
cargo build --release

# Run on a VyOS host
sudo ./target/release/vyos-gnmi-server --tls-cert ... --tls-key ...

# Example: set an interface address with gnmic
gnmic -a vyos.local:9339 \
  -u admin -p admin \
  --tls-ca ca.pem \
  set --update-path /interfaces/ethernet[name=eth0]/address \
      --update-value '"192.168.1.1/24"'
```

## Contributing

Feedback and contributions are welcome on:

- The VyOS-native YANG model coverage
- Tree-walker edge cases (presence nodes, leaf-lists, multi-key lists)
- Transaction & commit-confirmed semantics on real VyOS targets
- gNMI conformance test results

When proposing changes that affect external behavior, please update or add a feature spec under `specs/` rather than editing `README.md` directly.

## References

- [gNMI Specification](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md)
- [`gnmi-commit-confirmed` extension](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-commit-confirmed.md)
- [gNMI Path Conventions](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-path-conventions.md)
- Local copies under [`reference/rpc/gnmi/`](reference/rpc/gnmi/)
- [VyOS](https://vyos.io/)

## License

Apache License 2.0
