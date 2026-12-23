[English](README.md) | [简体中文](README.zh-CN.md)

# Postman 2.1

## 1. Import and configure

Import both files from the same repository revision:

- [Collection](gsm-system.postman_collection.json)
- [Example environment](gsm-system.postman_environment.example.json)

Select the environment before sending. Keep real values private and out of Git;
re-importing JSON does not update the server or its runtime configuration.

| Variable | Purpose |
|---|---|
| `baseUrl` | `http://HOST:18082` by default, or `http://HOST:8082` when independent API exposure is enabled; **without** `/api/v1` or a trailing slash |
| `token` | Empty if server auth is disabled; otherwise its configured Bearer token |
| `start_preset_id` | ID used by preset start, initially `0` |
| `default_preset_id` | Read-only lookup of a built-in preset, initially `0` |
| `preset_id` | Independent CRUD fixture, initially `lab-900`; not the selected start ID |
| `preset_name`, `preset_description` | CRUD fixture display text |
| `arfcns`, `band`, `c0`, `mcc`, `mnc`, `lac`, `ci`, `short_name`, `iface` | Complete custom start; iface is container `eth0` |
| `imsi`, `number` | Test subscriber/target IMSI; binding number or SMS sender, depending on request |
| `verify_factory_defaults` | Optional exact factory-value assertions, not a sending switch |

There are nine custom-start fields: `arfcns`, `c0`, `band`, `mcc`, `mnc`, `lac`,
`ci`, `short_name`, and `network` (rendered from `iface`). Keep MCC/MNC and other API fields as
strings so leading zeroes survive. Review every rendered request body before
sending: not every example field is an environment variable. The SMS example
uses `imsi` as target, `number` as sender and literal `hello` as text.

## 2. Choose requests, not a full collection run

| Folder | Use |
|---|---|
| Read-only | GET-only inspection; no RF start |
| Cell start | Send **one** preset or custom start |
| Mutations | Send one reviewed write at a time |
| Negative cases | Validation fixtures; confirm listed preconditions |

Do not run the entire collection: it includes real starts, stops, binding changes,
SMS submissions and deletion of the selected CRUD fixture. The old
`enable_mutations` and `enable_rf_start` values are ignored. No new enable switch
is needed.

Preset start sends only `{"preset_id":"{{start_preset_id}}"}`. Custom start
must include every field in its exported body; do not mix in `preset_id`.
The API also accepts `{}` to reuse an existing valid saved profile, but that is
a separate reuse form, not an override of a preset or a partial custom body.

## 3. No response versus a failed assertion

- **No response:** open the Postman Console. Invalid/unresolved/mixed start
  inputs log `[GSM NOT SENT / 未发送]` and skip before sending. Correct `baseUrl`,
  the selected environment and body variables. A valid input logs `[GSM SENDING`.
- **HTTP response but red Test Results:** the request was sent. Inspect the
  failing assertion and its fixture precondition, not just `1/3` or `2/3`.
- **401:** use the matching server token, or clear the effective `token` when
  server auth is disabled. An empty environment token overrides a collection
  value. Do not paste secrets into diagnostic screenshots.
- **404 on preset fixture:** expected before `lab-900` is created. The dedicated
  read-fixture request expects that initial 404; after creation inspect the JSON
  and use the CRUD flow rather than assuming every fixture assertion fits every
  lifecycle stage.
- **422 in negative cases:** expected validation result, not a server crash.

Health/cell assertions accept all documented states; profile assertions accept
both absent and saved profiles. This checks response consistency, not operational
readiness. A valid `degraded` response may pass its contract assertion while the
cell remains faulty. Inspect `state`, `ready`, `sms_ready`, `voice_ready` and the
Console warning; Docker's state-aware health probe is a separate gate.

Factory presets are editable and persistent. Leave `verify_factory_defaults=false`
for ordinary operation; enable it only when intentionally checking pristine
factory values. It never changes whether a request is sent.

## 4. SMS and call acceptance

- `POST /sms`: HTTP 202 / `submitted` means submission, not receipt. API outbound
  is safe ASCII only, at most 159 bytes; the Chinese/UCS-2 negative case still
  correctly expects rejection.
- `GET /sms`: patched native observations may contain BMP UCS-2 Chinese decoded
  as UTF-8. Unknown text stays null; long-message segments are not reassembled.
- Scope is `current_start`, not complete persisted history. After manager
  recreation before a cell start, an empty array and `session:null` are expected;
  subscriber bindings and raw logs are retained.
- System codes such as 101 need no fictitious handset IMSI. Identity provenance
  distinguishes log observations from current subscriber lookups.
- Test handset calls to 2600 (echo) and 2602 (tone), then two-way peer calls.
  Postman reads active calls/CDR; a green HTTP test cannot verify handset audio.

Detailed procedures: [OPERATIONS.md](../docs/OPERATIONS.md),
[API.md](../docs/API.md), [OpenAPI](../docs/api/openapi.yaml).

## 5. Offline maintenance checks

From the repository root:

```bash
node scripts/tests/postman_start_modes.test.cjs
go test ./internal/contract
```

These checks parse the exported JSON and execute scripts against local fixtures;
they do not contact the server or start RF. Re-import the updated collection to
use corrected scripts; an already imported older copy does not update itself.
