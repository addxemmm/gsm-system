# Documentation index — gsm-system 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

All active guides are available in English (canonical) and Chinese
(`.zh-CN.md`) and describe the single release line `2.1`. Start with the quick
start, then the usage guide, then the topic-specific references below. Dated
historical records, archived legacy notes, and legal notice/license files retain
their original format and are linked as-is. Commands that touch Docker, SDR
hardware or RF run only on the SDR host.

## Start here

| Document | Contents |
|---|---|
| [../README.md](../README.md) | Project overview, features, architecture, requirements, quick start, configuration summary, doc map |
| [QUICKSTART.md](QUICKSTART.md) | End-to-end first run: deploy without transmitting, inspect state, start one legal test cell, binding, SMS, voice, network, stop |
| [USAGE.md](USAGE.md) | Complete operator manual: prerequisites, console tour, every workflow, API snippets, what results mean, safe stop and verification |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Symptom → check → action tables, error codes, logs, safe recovery, FAQ |

## Reference

| Document | Contents |
|---|---|
| [CONFIGURATION.md](CONFIGURATION.md) | Every root `.env`/Compose variable, YAML key, port, overlay, storage path and precedence rule |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components, embedded console, cell lifecycle, process names, internal ports, logging, persistence and security boundaries |
| [API.md](API.md) | Complete `/api/v1` contract: envelopes, status codes, errors, fields and pagination |
| [api/openapi.yaml](api/openapi.yaml) | Machine-readable OpenAPI 3.0 contract |
| [../postman/README.md](../postman/README.md) | Postman import, environment variables, start modes, assertions and result interpretation |
| [../postman/gsm-system.postman_collection.json](../postman/gsm-system.postman_collection.json) | Read-only / Cell start / Mutations / Negative cases collection |
| [../postman/gsm-system.postman_environment.example.json](../postman/gsm-system.postman_environment.example.json) | Example environment with non-secret placeholders |
| [WEB-CONSOLE.md](WEB-CONSOLE.md) | Console and standalone API listeners, deployment flags, token, Host/Origin and TLS behavior |
| [RULES.md](RULES.md) | Operating rules: state locations, lifecycle rules, preset matrix, SMS/calls/network boundaries, change discipline |

## Operations

| Document | Contents |
|---|---|
| [DEPLOY.md](DEPLOY.md) | Preconditions, build and deploy gates, backups, upgrade, cleanup, rollback/recovery, timezone and vendor cache |
| [OPERATIONS.md](OPERATIONS.md) | Daily operation order, health versus delivery semantics, evidence collection, degradation handling |
| [RELEASING.md](RELEASING.md) | Version policy, tag-triggered release pipeline, publication contents and retry rules |
| [../docs/releases/2.1.0.md](releases/2.1.0.md) | Dated 2.1.0 release notes |
| [RELEASE-2.1.md](RELEASE-2.1.md) | Dated deployment and acceptance record with verified limits |
| [AUDIT-2026-09.md](AUDIT-2026-09.md) | Historical audit record |
| [MIGRATION.md](MIGRATION.md) | Migration from earlier layouts, removed routes/config fields and preset v1→v2 |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | How to propose changes, required checks, docs sync and commit style |
| [../SECURITY.md](../SECURITY.md) | Supported versions, threat model, reporting and secret handling |

## Radio and feature notes

| Document | Contents |
|---|---|
| [SDR.md](SDR.md) | Supported B210/genuine/compatible hardware, radio constraints, internal ports, ownership and evidence |
| [../firmware/uhd/README.md](../firmware/uhd/README.md) | Bundled UHD/FPGA firmware provenance and checksums |
| [SIM.md](SIM.md) | Connection observations versus persistent subscribers, registration evidence, number binding, GPRS notes |
| [SMS-UNICODE.md](SMS-UNICODE.md) | Native Chinese SMS decoding patch, supported encodings and boundaries |
| [VOICE-DIAGNOSTICS.md](VOICE-DIAGNOSTICS.md) | Test numbers `2600`/`2602` and voice evidence interpretation |
| [GPRS-RECOVERY.md](GPRS-RECOVERY.md) | GPRS identity exchange, NAT gate and packet-data verification boundaries |
| [UHD-RX-RECOVERY.md](UHD-RX-RECOVERY.md) | Bounded UHD receive timeout recovery and what logs mean |
| [THIRD-PARTY.md](THIRD-PARTY.md) | Bundled native components, source/notice obligations and firmware provenance |
| [API_LEGACY.md](API_LEGACY.md) | Historical note on retired v1 interfaces |
| [legacy/README.v1.md](legacy/README.v1.md) | Archived legacy overview; historical only |

## Documentation conventions

- Version labels stay `2.1` (runtime tag) / `2.1.0` (application version);
  `API v1` is the contract generation. Date-stamped records are historical
  evidence, not current instructions.
- "Healthy", `ready`, and "submitted" describe the control plane, managed
  processes and upstream submission respectively — never delivery, RF success or
  quality.
- Never commit real tokens, IMSIs, keys, numbers, host addresses, logs or
  captures. Use the `*.example` files as templates.
