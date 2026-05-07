# Feature Specification: VyOS gNMI Translation Daemon

**Feature Branch**: `001-vyos-gnmi-daemon`  
**Created**: 2026-05-07  
**Status**: Draft  
**Input**: User description: "VyOS gNMI Translation Daemon - high-performance gNMI server acting as translation and orchestration layer for VyOS configuration system"

## Clarifications

### Session 2026-05-07

- Q: Which gNMI `Set` operation modes must be supported? → **A**: Support `delete`, `update`, `replace`. `union_replace` is rejected with `UNIMPLEMENTED`. (See FR-006a/b/c.)
- Q: Which actions of the `gnmi-commit-confirmed` extension must be supported? → **A**: Full surface — `commit`, `confirm`, `cancel`, `set_rollback_duration`. Default rollback duration = **10 minutes**. ID mismatch → `INVALID_ARGUMENT`; no on-going commit → `FAILED_PRECONDITION`. (See FR-013 through FR-015d.)
- Q: How are multi-key `PathElem` values ordered into the CLI token vector? → **A**: By the YANG `key` statement order from the VyOS-native model. (See FR-005a.)
- Q: What TLS / authentication posture is required? → **A**: TLS mandatory (no plaintext fallback); username/password supplied in gRPC metadata authenticated against local PAM; mTLS optional. (See FR-023, FR-024.)
- Q: Which `Get` encodings and path wildcards are supported? → **A**: `JSON_IETF` only; single-level `*` wildcards supported; multi-level `...` wildcards rejected with `UNIMPLEMENTED`. (See FR-004a, FR-025.)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Apply Configuration via gNMI Set (Priority: P1)

A network operator or SDN controller sends a gNMI `SetRequest` containing a JSON-IETF configuration payload (conforming to the VyOS-native YANG model) to the daemon. The daemon translates the gNMI path and payload into VyOS CLI `set`/`delete` commands using the operation mode (`update`, `replace`, or `delete`) carried by the request, applies them atomically via the VyOS configuration backend, commits the changes, and saves them persistently. The operator receives a gRPC OK response confirming the configuration has been applied.

**Why this priority**: Core value proposition — programmatic configuration of VyOS via standard gNMI. Without this, the daemon has no purpose.

**Independent Test**: Send a gNMI `SetRequest` with a simple configuration (e.g., setting an interface description) to a running VyOS instance and verify the configuration appears in the VyOS running config.

**Acceptance Scenarios**:

1. **Given** the daemon is running and the VyOS backend is unlocked, **When** a `SetRequest` arrives with `update` operations and a valid JSON-IETF payload for a new interface configuration, **Then** the daemon emits `set` commands, commits them, saves the config, and returns gRPC OK with one `UpdateResult` per operation.
2. **Given** the daemon is running and the VyOS backend is unlocked, **When** a `SetRequest` arrives with a `replace` operation targeting an existing subtree, **Then** the daemon first emits `delete <path>` for the subtree, then walks the new payload and emits `set` commands, commits, saves, and returns gRPC OK.
3. **Given** the daemon is running and the VyOS backend is unlocked, **When** a `SetRequest` arrives with a `delete` path for an existing configuration element, **Then** the daemon generates `delete` commands, commits the removal, saves the config, and returns gRPC OK.
4. **Given** the daemon is running, **When** a `SetRequest` contains a `union_replace` operation, **Then** the daemon rejects the request with gRPC `UNIMPLEMENTED` and does not modify the VyOS configuration.
5. **Given** the daemon is running, **When** a `SetRequest` arrives with an invalid path or malformed payload, **Then** the daemon returns a gRPC error (`INVALID_ARGUMENT`) and does not modify the VyOS configuration.
6. **Given** a `SetRequest` payload contains a JSON array (leaf-list, e.g., multiple IP addresses on an interface), **When** processed, **Then** the daemon emits one `set` command per array element targeting the same path.
7. **Given** a `SetRequest` payload contains a boolean `true` or empty object/null leaf, **When** processed, **Then** the daemon emits a valueless `set` command (presence node). For boolean `false`, it emits a `delete` command.
8. **Given** a `SetRequest` carries a top-level `prefix` path, **When** processed, **Then** each per-operation effective path is the concatenation of `prefix` and the operation `path` before tokenization.

---

### User Story 2 - Commit-Confirmed with Rollback (Priority: P2)

A network operator sends a `SetRequest` with the `gnmi-commit-confirmed` extension carrying a unique `id` and a `commit` action with a rollback duration. The daemon applies the configuration with delayed-rollback semantics, holds the internal lock, and waits for an explicit `confirm` (matching `id`). The operator may also issue `cancel` to roll back early or `set_rollback_duration` to extend/reduce the timer. If the timeout expires without confirmation, the daemon automatically rolls back, discards pending changes, and releases the lock.

**Why this priority**: Critical safety net for remote configuration changes — prevents lockouts from misconfigurations.

**Independent Test**: Send a `SetRequest` with the commit-confirmed extension, then either confirm, cancel, extend the timer, or let it expire, and verify the configuration state matches expectations in each case.

**Acceptance Scenarios**:

1. **Given** a commit-confirmed `commit` with `id=X` and a 120-second rollback duration has been applied, **When** the operator sends a `confirm` action with `id=X` before timeout, **Then** the configuration is saved persistently, the lock is released, and gRPC OK is returned.
2. **Given** a commit-confirmed `commit` with `id=X` and a 60-second duration has been applied, **When** the timeout expires without `confirm`, **Then** the daemon automatically rolls back to the pre-transaction configuration and releases the lock.
3. **Given** a commit-confirmed `commit` with `id=X` is on-going, **When** an explicit `cancel` action with `id=X` arrives, **Then** the daemon discards the pending changes, releases the lock, and returns gRPC OK.
4. **Given** a commit-confirmed `commit` with `id=X` is on-going, **When** a `set_rollback_duration` action with `id=X` and a new duration arrives, **Then** the daemon resets the rollback timer to the new value and returns gRPC OK.
5. **Given** a commit-confirmed `commit` with `id=X` is on-going, **When** any commit-confirmed action arrives whose `id` does not match `X`, **Then** the daemon returns `INVALID_ARGUMENT`.
6. **Given** no commit-confirmed transaction is on-going, **When** a `confirm`, `cancel`, or `set_rollback_duration` action arrives, **Then** the daemon returns `FAILED_PRECONDITION`.
7. **Given** a `SetRequest` carrying a `commit-confirmed` extension arrives without a `rollback_duration`, **When** processed, **Then** the daemon applies a default duration of 10 minutes.

---

### User Story 3 - Fail-Fast Concurrency Control (Priority: P2)

When multiple `SetRequest`s arrive concurrently, the daemon respects the single-writer nature of the VyOS configuration engine. If a request arrives while a commit is in progress or a commit-confirm rollback timer is active, the daemon immediately rejects it with `FAILED_PRECONDITION` rather than queuing.

**Why this priority**: Essential for predictable behavior under concurrent load and for correct interaction with the VyOS backend, which cannot accept overlapping configuration sessions.

**Independent Test**: Send two overlapping `SetRequest`s and verify the second is rejected immediately with `FAILED_PRECONDITION` and a message describing the locked state.

**Acceptance Scenarios**:

1. **Given** a `SetRequest` is currently being committed, **When** a second `SetRequest` arrives, **Then** the second is rejected immediately with `FAILED_PRECONDITION` and a message identifying the lock state.
2. **Given** a commit-confirmed transaction is holding the lock awaiting confirmation, **When** a non-extension `SetRequest` arrives, **Then** the new request is rejected with `FAILED_PRECONDITION`.
3. **Given** a commit-confirmed transaction with `id=X` is holding the lock, **When** a new commit-confirmed `commit` action with `id=Y` arrives, **Then** the new request is rejected with `FAILED_PRECONDITION`.
4. **Given** the daemon is processing many concurrent `Get` and `Capabilities` requests, **When** they execute in parallel with or without an active write lock, **Then** none of them block each other (read operations are not serialized by the write lock).

---

### User Story 4 - Discover Server Capabilities (Priority: P3)

A network operator or SDN controller sends a gNMI `CapabilitiesRequest` to discover the daemon's supported gNMI version, supported data models (the VyOS-native YANG model), supported encodings (`JSON_IETF`), and supported extensions (including `gnmi-commit-confirmed`).

**Why this priority**: Enables client interoperability and discovery, but does not directly deliver configuration value.

**Independent Test**: Send a `CapabilitiesRequest` and verify the response includes the correct gNMI version, the VyOS YANG model reference, `JSON_IETF` in supported encodings, and the commit-confirmed extension ID.

**Acceptance Scenarios**:

1. **Given** the daemon is running, **When** a `CapabilitiesRequest` is received, **Then** the daemon returns the supported gNMI version, the VyOS-native YANG model identifier, `JSON_IETF` as the supported encoding, and the list of supported extensions including the commit-confirmed registered extension ID.

---

### User Story 5 - Retrieve Configuration and Operational State (Priority: P3)

A network operator sends a gNMI `GetRequest` (encoding `JSON_IETF`) to retrieve the current configuration or operational state for a specified path. The daemon queries the VyOS backend and returns the data as `JSON_IETF`. Single-level wildcards (`*`) in path elements are supported; multi-level wildcards (`...`) are rejected.

**Why this priority**: Necessary for monitoring and validation but secondary to write capabilities.

**Independent Test**: Send a `GetRequest` for a known configuration path and verify the returned data matches the actual VyOS configuration.

**Acceptance Scenarios**:

1. **Given** a configuration has been applied to VyOS, **When** a `GetRequest` is sent for that path with encoding `JSON_IETF`, **Then** the daemon returns the current configuration data as `JSON_IETF`.
2. **Given** the daemon is running, **When** a `GetRequest` is sent with a single-level wildcard (`*`) in a path element, **Then** the daemon returns one notification per matching element.
3. **Given** the daemon is running, **When** a `GetRequest` contains a multi-level wildcard (`...`) in any path element, **Then** the daemon returns `UNIMPLEMENTED`.
4. **Given** the daemon is running, **When** a `GetRequest` requests an encoding other than `JSON_IETF`, **Then** the daemon returns `UNIMPLEMENTED`.
5. **Given** the daemon is running, **When** a `GetRequest` is sent for a non-existent path, **Then** the daemon returns an appropriate gRPC error indicating the path was not found.

---

### Edge Cases

- A `SetRequest` arrives while the VyOS backend is locked: daemon rejects immediately with `FAILED_PRECONDITION` — no queuing.
- gNMI `PathElem` carries multiple keys (e.g., `protocol[identifier=ISIS][name=65497]`): values are appended to the token vector in the order declared by the YANG `key` statement of the corresponding list.
- gNMI path with single-key list element: key value is appended to the token vector after the element name; key name is discarded.
- JSON payload contains a leaf-list (array): one `set` command is emitted per array element for the same path.
- JSON leaf is boolean `true`, empty object, or null: emits a valueless `set` command (presence node).
- JSON leaf is boolean `false`: emits a `delete` command instead of a `set`.
- `SetRequest` carries operations across multiple gNMI `origin` values: rejected with `UNIMPLEMENTED` (only the VyOS-native origin is supported).
- VyOS `commit` fails (validation error): daemon executes `discard`, releases the lock, returns a gRPC error containing the VyOS error message.
- A `Subscribe` RPC is invoked: daemon rejects with `UNIMPLEMENTED`.
- The VyOS backend becomes unreachable mid-transaction: daemon attempts `discard`, releases the lock, returns gRPC `INTERNAL`.
- `confirm` / `cancel` / `set_rollback_duration` arrives with no on-going commit: returns `FAILED_PRECONDITION`.
- `confirm` / `cancel` / `set_rollback_duration` arrives with mismatched `id`: returns `INVALID_ARGUMENT`.
- `set_rollback_duration` arrives with `rollback_duration` of 0 or absent: returns `INVALID_ARGUMENT`.
- A connection attempt is made over plaintext (no TLS): daemon refuses the connection.
- A request arrives without valid credentials when authentication is enabled: daemon returns `UNAUTHENTICATED`.

## Requirements *(mandatory)*

### Functional Requirements

**gNMI Service Surface**

- **FR-001**: System MUST expose a gNMI service implementing the `Capabilities`, `Get`, and `Set` RPCs over gRPC.
- **FR-002**: System MUST NOT implement the `Subscribe` RPC; invocations MUST return `UNIMPLEMENTED`.
- **FR-003**: System MUST advertise the OpenConfig `gnmi-commit-confirmed` registered extension in the `CapabilitiesResponse`.
- **FR-004**: System MUST advertise the VyOS-native YANG model in the `CapabilitiesResponse` `supported_models` field.
- **FR-004a**: System MUST advertise `JSON_IETF` as the only supported encoding in the `CapabilitiesResponse`.

**Path Model & Tokenization (Generic Tree Walker)**

- **FR-005**: System MUST treat each gNMI `Path` as an ordered sequence of `PathElem` messages (not a slash-string). For each `PathElem`, the daemon MUST emit the `name` token followed by the values of any keys in the `key` map; key names MUST be discarded.
- **FR-005a**: When a `PathElem` carries multiple keys, the daemon MUST emit the key values in the order declared by the corresponding YANG list's `key` statement in the VyOS-native YANG model. Wire-observed map iteration order MUST NOT be relied upon.
- **FR-005b**: System MUST concatenate the top-level `prefix` path of the `SetRequest` / `GetRequest` with each per-operation `path` to form the effective path before tokenization.
- **FR-005c**: System MUST accept paths whose `origin` is the VyOS-native model (or unset, defaulted to the VyOS-native model). Paths with any other `origin` MUST be rejected with `UNIMPLEMENTED`.

**Set Operation Modes**

- **FR-006**: System MUST recognize the four `SetRequest` operation kinds: `delete`, `replace`, `update`, and `union_replace`.
- **FR-006a**: For `update` operations, the daemon MUST recursively walk the `JsonIetfVal` payload and, for every leaf, emit a `set <effective-tokens...> <value>` command.
- **FR-006b**: For `replace` operations, the daemon MUST first emit a `delete <effective-tokens>` for the target subtree, then walk the new payload and emit `set` commands for every leaf.
- **FR-006c**: For `delete` operations, the daemon MUST bypass the JSON walker, tokenize the effective path, and emit a `delete <effective-tokens>` command.
- **FR-006d**: For `union_replace` operations, the daemon MUST reject the `SetRequest` with `UNIMPLEMENTED` and MUST NOT modify the VyOS configuration.
- **FR-006e**: Within a single `SetRequest`, the daemon MUST process operations in the order: `delete` → `replace` → `update` (per gNMI §3.4).
- **FR-006f**: A `SetRequest` containing both a `union_replace` and any of `delete`/`replace`/`update` MUST be rejected with `INVALID_ARGUMENT`.

**Payload Walker Semantics**

- **FR-007**: For JSON arrays (leaf-lists), the daemon MUST emit one distinct `set` command per array element targeting the same path.
- **FR-008**: For JSON leaves whose value is boolean `true`, an empty object, or null, the daemon MUST emit a valueless `set` command (presence-node semantics).
- **FR-009**: For JSON leaves whose value is boolean `false`, the daemon MUST emit a corresponding `delete` command instead of a `set`.
- **FR-011**: System MUST NOT use static path mapping or routing tables for translation; translation MUST be driven entirely by the generic tree-walking algorithm and the YANG-derived key ordering rules.

**Transaction Semantics**

- **FR-012**: For a standard `SetRequest` (no commit-confirmed extension), the daemon MUST execute: enter configure mode → apply ordered `delete`/`replace`/`update` translations → execute `commit` → on success execute `save`, release the lock, and return a gRPC OK `SetResponse` populated with one `UpdateResult` per operation; on failure execute `discard`, release the lock, and return a gRPC error.

**Commit-Confirmed Extension (full surface)**

- **FR-013**: System MUST recognize the `Commit` extension `oneof` actions: `commit`, `confirm`, `cancel`, `set_rollback_duration`. The extension's `id` field MUST be required for every action.
- **FR-013a**: For a `commit` action with no `rollback_duration`, the daemon MUST apply a default rollback duration of **10 minutes**.
- **FR-013b**: On a `commit` action, the daemon MUST: enter configure mode → apply translations → execute the underlying VyOS commit-confirm (or internally manage the rollback timer if VyOS-native commit-confirm is unstable) → hold the internal lock and remember the commit `id` until `confirm`, `cancel`, `set_rollback_duration` reset, or timeout.
- **FR-014**: On a `confirm` action whose `id` matches the on-going commit `id`, the daemon MUST execute `save` and release the lock.
- **FR-015**: On a `cancel` action whose `id` matches the on-going commit `id`, the daemon MUST trigger a rollback, execute `discard`, and release the lock.
- **FR-015a**: On a `set_rollback_duration` action whose `id` matches the on-going commit `id` and whose `rollback_duration > 0`, the daemon MUST overwrite the existing rollback timer with the new value (not append). `rollback_duration` of 0 or absent MUST be rejected with `INVALID_ARGUMENT`.
- **FR-015b**: If a `confirm`, `cancel`, or `set_rollback_duration` action arrives whose `id` does not match the on-going commit `id`, the daemon MUST return `INVALID_ARGUMENT`.
- **FR-015c**: If any commit-confirmed action other than `commit` arrives when no commit-confirmed transaction is on-going, the daemon MUST return `FAILED_PRECONDITION`.
- **FR-015d**: On rollback timer expiry, the daemon MUST automatically trigger rollback, execute `discard`, and release the lock. The pre-transaction VyOS configuration MUST be restored.

**Concurrency & Locking**

- **FR-016**: System MUST process gRPC requests asynchronously without blocking the underlying async runtime threads.
- **FR-017**: System MUST maintain an internal write lock that mirrors the VyOS configuration session state (held during commit and across active commit-confirm rollback windows).
- **FR-018**: System MUST reject any `SetRequest` arriving while the internal lock is held with `FAILED_PRECONDITION`, including a description of the locked state. Requests MUST NOT be queued.
- **FR-019**: System MUST allow `Get` and `Capabilities` RPCs to proceed concurrently with held write locks (read operations are not serialized by the write lock).

**Backend Execution**

- **FR-020**: System MUST apply translated CLI commands by interacting natively with the VyOS configuration backend (e.g., privilege-elevated subprocesses under the VyOS configuration group, or equivalent native interface).
- **FR-021**: System MUST surface VyOS commit/validation errors back to the gNMI client in the gRPC error message.

**Get Encoding & Wildcards**

- **FR-025**: For a `GetRequest`, the daemon MUST honor the requested `encoding` only if it is `JSON_IETF`; any other encoding MUST be rejected with `UNIMPLEMENTED`.
- **FR-025a**: System MUST support single-level wildcards (`*`) in `PathElem.name` and in `PathElem.key` map values.
- **FR-025b**: System MUST reject any path containing a multi-level wildcard (`...`) with `UNIMPLEMENTED`.

**Security**

- **FR-023**: System MUST require TLS for all gRPC connections. Plaintext fallback MUST NOT be permitted.
- **FR-024**: System MUST authenticate gNMI clients via username/password supplied in gRPC metadata, validated against local PAM. Requests with missing or invalid credentials MUST be rejected with `UNAUTHENTICATED`. Mutual TLS (client certificate authentication) MAY be supported as an additional/alternative mechanism but is not required.

**Observability**

- **FR-022**: System MUST log each incoming gNMI request (RPC type, peer identity, request id), each translated CLI command batch, each backend invocation, and the final outcome.

### Key Entities

- **gNMI Request**: An incoming gRPC message — `CapabilitiesRequest`, `GetRequest`, or `SetRequest`. Carries one or more `Path`s (and optional `prefix`), and for `Set` a JSON-IETF payload, an operation kind (`delete`/`replace`/`update`/`union_replace`), and optional gNMI extensions.
- **VyOS-Native YANG Model**: Pre-existing YANG schema with 1:1 structural mapping to the VyOS CLI hierarchy. Authoritative source of element names, list `key` statements (for multi-key ordering), and the canonical `origin` value.
- **Effective Path**: The concatenation of `SetRequest.prefix` (or `GetRequest.prefix`) and a per-operation `path`.
- **Path Token Vector**: Ordered list of strings derived from an Effective Path: each `PathElem` contributes its `name` followed by its key values (key names discarded; multi-key order from YANG `key` statement).
- **CLI Command**: A flattened VyOS command of the form `set <tokens...> [value]` or `delete <tokens...>`, generated by the tree walker.
- **Transaction**: A logical unit corresponding to one `SetRequest`. Carries either standard atomic semantics or commit-confirmed semantics. Commit-confirmed transactions are identified by the extension `id`. Holds the write lock for its lifetime.
- **Commit-Confirmed State Machine**: Per-server singleton tracking on-going commit `id`, remaining rollback duration, and the pre-transaction configuration snapshot. Transitions: idle → committed-pending-confirm → (saved | discarded). Actions: `commit`, `confirm`, `cancel`, `set_rollback_duration`, `timeout`.
- **Configuration Lock**: Internal mutex mirroring the VyOS single-writer constraint. Held during commit and across commit-confirm windows. Rejects competing `SetRequest`s fail-fast.
- **Authenticated Session**: A TLS-protected gRPC channel whose peer has presented valid PAM credentials (or, optionally, a trusted client certificate).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A standard `SetRequest` applying a representative configuration change (e.g., creating a new Ethernet interface with one IP address) completes end-to-end (request received → committed → saved → response returned) in under 5 seconds on a reference VyOS deployment under no contention.
- **SC-002**: When a `SetRequest` arrives while the configuration lock is held, the daemon rejects it with `FAILED_PRECONDITION` in under 50 ms (no waiting on the backend).
- **SC-003**: The daemon sustains at least 100 concurrent in-flight `Get` / `Capabilities` requests without measurable head-of-line blocking, regardless of whether a write lock is held.
- **SC-004**: 100% of valid `update`/`replace`/`delete` `SetRequest`s that map to legal VyOS configuration result in a committed and saved VyOS configuration matching the requested state, verified by reading back via `Get` and via direct VyOS CLI inspection. `replace` results MUST show that prior subtree contents not present in the new payload have been removed.
- **SC-005**: 100% of commit-confirmed transactions that are not confirmed within their rollback duration result in the VyOS running configuration being identical to the pre-transaction state (verified by configuration diff).
- **SC-006**: 0% of `SetRequest`s leave the system in an inconsistent state (i.e., no scenario where the lock is released without either a successful commit+save or a clean discard).
- **SC-007**: A network operator unfamiliar with the daemon can apply a basic configuration change (e.g., setting a hostname) using a standard gNMI client and the published YANG model on the first attempt, without consulting daemon-internal documentation.
- **SC-008**: All `Subscribe` RPC invocations are rejected with `UNIMPLEMENTED` (verified by automated conformance test).
- **SC-009**: All plaintext (non-TLS) connection attempts are refused at the transport layer, and 100% of authenticated requests with invalid credentials are rejected with `UNAUTHENTICATED` (verified by automated conformance test).
- **SC-010**: All `union_replace` operations and all `Get` requests with multi-level (`...`) wildcards or non-`JSON_IETF` encodings are rejected with `UNIMPLEMENTED` (verified by automated conformance test).

## Assumptions

- The VyOS-native YANG model is pre-existing and treated as authoritative; this feature does not include authoring or modifying that model. The model's list `key` statement order is the source of truth for multi-key token ordering (FR-005a).
- The deployment target is a VyOS system (Debian-based) where the daemon runs locally and can elevate privileges to the VyOS configuration group (`vyattacfg`) or use an equivalent native interface to the VyOS configuration backend.
- The `tokio` async runtime and `tonic` gRPC framework are acceptable foundations; this is an implementation choice surfaced by the user but does not impact the externally observable behavior described above.
- Local PAM is available on the VyOS target and exposes the operator account database used for VyOS CLI logins; the daemon will reuse it for gNMI authentication (FR-024).
- A single VyOS configuration session is active at any time across the system; no other process is expected to compete for the configuration lock outside this daemon during normal operation. If external contention occurs, the daemon's commit will fail and be surfaced as a gRPC error.
- The commit-confirmed extension behavior follows `gnmi-commit-confirmed.md` v0.1.0 semantics. The default rollback duration of 10 minutes is taken from that document.
- Rollback on commit-confirm timeout is best-effort relative to the VyOS backend's rollback capability; if the VyOS native `commit-confirm` is unstable on the target version, the daemon may internally manage the rollback timer by snapshotting and re-applying the prior configuration.
- Only one gNMI `origin` is supported in this iteration: the VyOS-native YANG origin (FR-005c). Multi-origin transactional `Set`s are out of scope.
- `union_replace` is intentionally out of scope for this iteration (decided in Clarifications session 2026-05-07); it may be added in a future iteration without breaking changes.
