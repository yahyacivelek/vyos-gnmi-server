# Model-Driven VyOS (YANG + gNMI)

Exploring a model-driven management layer for VyOS using auto-generated YANG models and gNMI.

## Overview

This project is a prototype that demonstrates an end-to-end model-driven workflow for VyOS:

```
VyOS XML → YANG model → gNMI → Translation layer → VyOS config
```

Instead of implementing feature-specific logic, the goal is to explore how far a **generic mapping approach** can go when translating YANG paths into VyOS configuration commands.

## Goals

* Auto-generate YANG models from rendered VyOS XML
* Expose a gNMI interface for configuration
* Translate gNMI Set/Get requests into VyOS config operations
* Provide a reproducible end-to-end workflow
* Evaluate limitations of a generic model-driven approach

## Architecture

```
                +------------------+
                |   gNMI Client    |
                |  (e.g. gnmic)    |
                +--------+---------+
                         |
                         v
                +------------------+
                |   gNMI Server    |
                |  (this project)  |
                +--------+---------+
                         |
                         v
                +------------------+
                | Translation Layer|
                | (YANG → VyOS CLI)|
                +--------+---------+
                         |
                         v
                +------------------+
                |   VyOS Backend   |
                | HTTP API / CLI   |
                +------------------+
```

## How It Works

1. Parse rendered VyOS XML configuration
2. Generate a corresponding YANG model
3. Accept gNMI requests
4. Map YANG paths to VyOS CLI commands
5. Apply configuration via HTTP API or native mechanisms
6. Handle commit / rollback semantics

## Quick Start

### Requirements

* VyOS instance (local or remote)
* Python / Rust
* gnmic (for testing)

### Run

```bash
# start gNMI server
./gnmi-server

# example: set interface address
gnmic set \
  --path /interfaces/interface[name=eth0]/address \
  --value "192.168.1.1/24"
```

### Expected Behavior

* Request is translated into:

  ```
  set interfaces ethernet eth0 address 192.168.1.1/24
  ```
* Configuration is applied to VyOS
* Commit is executed (or rolled back on failure)

## Example Mapping

```
YANG Path:
  /interfaces/interface[name=eth0]/address

VyOS CLI:
  set interfaces ethernet eth0 address X
```

## Contributing

Feedback and suggestions are welcome, especially around:

* YANG model structure
* Mapping strategy
* Transaction handling
* Integration with VyOS internals

## License

Apache License 2.0

