[English](API.md) | [简体中文](API.zh-CN.md)

# gsm-system API 2.1

Machine-readable contract: [`api/openapi.yaml`](api/openapi.yaml)
Postman: [`../postman/gsm-system.postman_collection.json`](../postman/gsm-system.postman_collection.json)
Usage and result interpretation:
[`../postman/README.md`](../postman/README.md) ·
[Operations](OPERATIONS.md)

## 1. Conventions

- Base URL: `http://HOST:18082/api/v1` (Web default entry);
  optional independent API: `http://HOST:8082/api/v1`.
- JSON media type: mutations require `Content-Type: application/json`.
- Optional auth: when `GSM_API_TOKEN` is configured, send
  `Authorization: Bearer TOKEN`; otherwise omit it.
- Every response is JSON and includes `X-Request-ID` plus:

```json
{
  "code": 0,
  "message": "ok",
  "data": {},
  "request_id": "REQUEST_ID"
}
```

`code=0` means the HTTP operation succeeded, including HTTP `202`. Error codes
use `HTTP*100+1` (for example `42201`). Error details use
`data.errors:[{"field":"FIELD","reason":"REASON"}]` when applicable.
`data` may be absent when an error has no structured detail.

JSON bodies must contain exactly one object. Unknown fields, `null`, arrays, and
trailing JSON are rejected. Cell start permits 1 MiB, preset create/update
permits 16 KiB, and every other JSON mutation permits 64 KiB.

List endpoints (`/connections`, `/subscribers`, `/sms`, `/calls`, and
`/calls/history`) accept `limit` (default `100`, range `1..500`) and `offset`
(default `0`, range `0..1000000`). Unknown or repeated query parameters return
`422`. Each payload contains its named array plus `count` (this page), `total`
(within the observable/bounded source), `limit`, `offset`, `source`, `window`,
and `truncated`.

Common errors:

| HTTP | code | Meaning |
|---:|---:|---|
| 400 | 40001 | malformed/wrong-shape JSON |
| 401 | 40101 | missing or bad Bearer token |
| 404 | 40401 | path or resource not found |
| 405 | 40501 | method not allowed; inspect `Allow` |
| 409 | 40901 | state/resource conflict |
| 412 | 41201 | unmet precondition |
| 413 | 41301 | request body too large |
| 415 | 41501 | unsupported media type |
| 422 | 42201 | validation failed |
| 500 | 50001 | internal/native command or data error |
| 503 | 50301 | hardware/native service unavailable |

Retired root routes (`/start`, `/stop`, `/ueinfo`, `/smsinfo`, `/sendsms`,
`/setphonenumber`, `/config`, `/getconfig`, `/allconfig`, `/iptables`,
`/healthz`, `/status`, `/profile`, `/preset`, `/presets`) are not registered and
return `404` envelopes.

## 2. Cell

### `GET /cell`

Returns process lifecycle state without an exclusive SDR probe.

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "state": "running",
    "ready": true,
    "sms_ready": true,
    "voice_ready": true,
    "transitioning": false,
    "running": true,
    "openbts": true,
    "transceiver": true,
    "sipauthserve": true,
    "smqueue": true,
    "asterisk": true,
    "started_at": "2026-09-08T00:00:00Z"
  },
  "request_id": "REQUEST_ID"
}
```

`state` is `stopped|transitioning|degraded|running`. `ready` means all five
managed processes are alive, not RF/handset acceptance. `started_at` is optional.

### `POST /cell`

Every explicit start form shares a pre-radio network gate: after parameter and
hardware checks, the manager idempotently ensures the GSM `192.168.99.0/24`
MASQUERADE rule on the selected container interface. A missing rule is added;
an existing rule is not duplicated. Failure returns `503` before launching native
services. This does not enable sysctl, prove Internet reachability or create
automatic container/RF startup. Explicit stopped-state `PUT /network` remains.

```json
{
  "arfcns": "1",
  "c0": "C0",
  "band": "1800",
  "mcc": "MCC",
  "mnc": "MNC",
  "lac": "LAC",
  "ci": "CI",
  "short_name": "LAB",
  "network": "eth0"
}
```

Exactly one of the following forms is accepted:

1. the complete explicit object above;
2. `{"preset_id":"0"}` to resolve a stored preset;
3. `{}` to reuse the existing valid last profile.

`preset_id` is mutually exclusive with every explicit cell field. A missing
preset returns `404`; mixed or invalid input returns `422`. Starting from a
preset copies its `params` into the normal start path and last-profile storage.
It does not modify the preset.

The nine explicit fields form one complete custom profile: partial objects are
not patches. There is no preset-plus-override mode. `{}` is a third, distinct
mode and succeeds only when a complete valid last profile has already been
saved.

Validation:

- `arfcns` must equal `"1"`;
- band `"900"`: `c0=0..124` or `975..1023`;
- band `"1800"`: `c0=512..885`;
- `mcc`: exactly 3 digits; `mnc`: 2 or 3 digits;
- `lac=1..65279`; `ci=0..65535`;
- `network` is required and names an interface **inside the container**, not a
  host NIC. The default Compose bridge interface is `eth0`; existence is not a
  schema-level check.

Success: HTTP `200`, message `cell started`,
`data:{"band":"...","mcc":"...","mnc":"...","short_name":"..."}`.
Important failures: `409` running/transitioning, `422` invalid profile,
`404` missing preset, `503` SDR unavailable, `500` process startup failure.

#### Postman manual start

1. Re-import the current collection, then use your configured environment or
   the **gsm-system 2.1 example** template so `baseUrl` points at
   the chosen host. Configure `token` only when Bearer auth is enabled. Existing `enable_mutations` and
   `enable_rf_start` environment values may be deleted or left in place; they
   no longer have any effect.
2. The groups are **Read-only**, **Cell start
   (choose one)**, and **Mutations**. Running only
   the GET group provides a read-only check; mutation requests are sent
   directly when **Send** is pressed.
3. Open **Cell start (choose one)** and press
   **Send** on exactly one clearly named request: **POST /cell — Preset**
   uses `start_preset_id` (default `0`, any stored ID is
   allowed); **POST /cell — Custom** uses all
   of `arfcns`, `band`, `c0`, `mcc`,
   `mnc`, `lac`, `ci`, `short_name`, and `iface`. `default_preset_id` remains a
   read-only default-query variable, while `preset_id` remains a preset-CRUD
   fixture.
4. The start pre-request check remains active: unresolved variables, an
   empty/mixed JSON body, or an incomplete custom body are explained in the
   Postman Console and skipped before any RF request is sent. This uses Postman's documented
   [`pm.execution.skipRequest()` behavior](https://learning.postman.com/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm-execution/).
5. Never run the full collection: cell start, deletion, and SMS submission
   have real effects, with no additional enable switch. `verify_factory_defaults`
   is an independent response-assertion option and does not control whether a
   request is sent.
6. A sent start may take up to 90 seconds. When it returns, send `GET /cell` and
   inspect `state`, `ready`, `sms_ready`, and `voice_ready`; HTTP success alone
   is not RF or handset acceptance.

### `DELETE /cell`

Idempotent: HTTP `200`,
`data:{"stopped":true}` when a running stack was stopped, or `false` when it was
already stopped. TERM precedes KILL to allow CDR flush. A stop request against an
already stopped cell still succeeds.

## 3. Presets

Presets are non-secret named cell profiles. A new data volume is initialized
with the five editable defaults below. They persist at `/data/presets.json`
using the same private, atomic-file discipline as the last profile.

| ID | `name` / `short_name` | `band` | `c0` | `mcc` | `mnc` |
|---|---|---:|---:|---:|---:|
| `"0"` | `addx` | `1800` | `540` | `001` | `01` |
| `"1"` | `ChinaMobile` | `900` | `55` | `460` | `00` |
| `"2"` | `ChinaMobile` | `1800` | `540` | `460` | `00` |
| `"3"` | `ChinaUnicom` | `900` | `70` | `460` | `01` |
| `"4"` | `ChinaUnicom` | `1800` | `668` | `460` | `01` |

Every default also has `arfcns="1"`, `lac="1"`, `ci="1"`, and
`network="eth0"`. Operators must still verify that the selected band/channel is
legal and suitable before explicitly starting RF.

Preset IDs are stable slugs matching `^[a-z0-9][a-z0-9_-]{0,63}$` (lowercase
letters, digits, underscores and hyphens, up to 64 characters).

### `GET /presets`

HTTP `200`; no pagination or query parameters:

```json
{"items":[{"id":"0","name":"addx","description":"","params":{"arfcns":"1","c0":"540","band":"1800","mcc":"001","mnc":"01","lac":"1","ci":"1","short_name":"addx","network":"eth0"}}]}
```

The example abbreviates the array to one item; a fresh store returns all five
defaults.

Each item is a full preset object. A fresh installation returns the five
defaults above, sorted by ID.

### `POST /presets`

```json
{
  "id": "lab-900",
  "name": "Lab 900",
  "description": "Indoor fixture",
  "params": {
    "arfcns": "1", "c0": "55", "band": "900",
    "mcc": "001", "mnc": "01", "lac": "1", "ci": "1",
    "short_name": "LAB", "network": "eth0"
  }
}
```

`id`, `name`, and `params` are required; omitted `description` is stored as an
empty string. `name` is 1..128 UTF-8 bytes, `description` is at most 2048 UTF-8
bytes, and `params` must contain every valid explicit `CellStart` field.
Success is HTTP `201`, returns the created preset object in
`data`, and sets `Location: /api/v1/presets/lab-900`. Duplicate ID: `409`;
invalid ID, metadata, or params: `422`.

### `GET /presets/{id}`

HTTP `200` returns `data` as the preset object itself (not a nested `preset`
property). Missing ID: `404`; invalid slug: `422`.

### `PUT /presets/{id}`

```json
{
  "name": "Lab 900 updated",
  "description": "Updated fixture",
  "params": {
    "arfcns": "1", "c0": "60", "band": "900",
    "mcc": "001", "mnc": "01", "lac": "1", "ci": "1",
    "short_name": "LAB", "network": "eth0"
  }
}
```

The path ID is immutable: the body accepts only `name`, optional `description`,
and a complete `params` object; a body `id` is rejected. Omitted `description`
becomes empty because PUT replaces the resource. HTTP `200` returns the
updated preset object. Missing ID: `404`; invalid input: `422`.

### `DELETE /presets/{id}`

HTTP `200`, `data:{"deleted":true}`. A missing preset returns `404`.

Creating, editing, or deleting a preset never starts, stops, or reconfigures a
running cell. Deleting the preset used for a previous start does not change the
running cell or `/data/last_start.json`. There is no autostart.

The store accepts at most 256 presets. Its versioned on-disk document is capped
at 1 MiB and kept sorted. The one-time v1→v2 upgrade adds only missing default
IDs and never overwrites a user value already stored under `"0"`..`"4"`.
After the file is v2, user edits and deletions are authoritative and defaults
are not regenerated. Corruption, unsupported versions, or I/O failure return
`50001` rather than silently resetting data.

Management-plane smoke test (CRUD plus duplicate/missing/invalid cases, no
valid cell start and no RF):

```powershell
$env:GSM_API_TOKEN = "TOKEN" # omit when authentication is disabled
.\scripts\tests\presets_smoke.ps1 -BaseUrl http://HOST:18082/api/v1
```

The script always removes its unique fixture in `finally`.

An isolated image-level defaults/persistence/start-routing check is available on the
Ubuntu SDR server only: `./scripts/tests/test_presets_image.sh IMAGE`. It uses a
temporary volume, no published port/USB/privilege, and a failing mock UHD probe,
so both start modes stop at `503` before RF. This image-level test runs only on
the Ubuntu SDR server and does not transmit RF.

## 4. Configuration and profile

### `GET /config`

HTTP `200`: `data.config` is an array of `{"key":"KEY","value":"VALUE"}`.
Missing database: `404`; query failure: `500`.

### `PATCH /config`

Updates one or more allowlisted radio/identity values while the cell is stopped.
The exact writable keys are `GSM.Radio.ARFCNs`, `GSM.Radio.C0`,
`GSM.Radio.Band`, `GSM.Identity.MCC`, `GSM.Identity.MNC`, `GSM.Identity.LAC`,
`GSM.Identity.CI`, and `GSM.Identity.ShortName`:

```json
{"values":{"GSM.Radio.Band":"900","GSM.Radio.C0":"55"}}
```

HTTP `200`: `data.updated` is an array of updated key names. Empty/invalid values
return `422`; a running/transitioning cell returns `409`; missing DB returns
`404`. `GET /config` exposes the native database, but other keys—including
`Control.LUR.*` welcome/admission settings—are read-only through this API.

### `GET /profile`

HTTP `200`: `data:{"has_profile":false}` or
`data:{"has_profile":true,"profile":{...CellStart fields...}}`. Subscriber and
connection data are not embedded.

## 5. Connections and subscribers

### `GET /connections`

HTTP `200` even when empty:

```json
{
  "connections": [
    {
      "imsi":"IMSI",
      "imei":null,
      "number":null,
      "number_source":"subscriber_registry",
      "ip":null,
      "auth":0,
      "reject_code":4
    }
  ],
  "count": 1,
  "total": 1,
  "limit": 100,
  "offset": 0,
  "source": "openbts_tmsi_sgsn",
  "window": "current_snapshot",
  "truncated": false
}
```

`imei`, `number`, and `ip` are nullable and use JSON `null`, not an empty
string. `number_source` is an optional nullable field. Its values are
`subscriber_registry`, `openbts_tmsi`, or `inconsistent_registry`. A matching
subscriber-registry row is authoritative: a current binding overrides a stale
or empty native TMSI value, and an authoritative unbind keeps `number:null`
even if the TMSI cache still contains an old number. An inconsistent registry
row also yields `number:null` with `number_source:"inconsistent_registry"`
rather than choosing one conflicting value. If the registry is unavailable or
has no matching IMSI, the observed TMSI value is used and identified as
`openbts_tmsi`; no evidenced value leaves the source null. The top-level
`source` remains `openbts_tmsi_sgsn` because rows and attachment diagnostics
still originate from the live observation snapshot.

`auth` and `reject_code` are additive, optional response fields during
a rolling 2.1 upgrade; when present they are nullable integers that preserve
the native values. AUTH maps to `0=unauthorized`, `1=registrar-authorized`,
`2=open-registration`, and `3=fail-open`; none of these recorded values is a
real-time online indicator. In particular, `auth:0` is not authorized.
`reject_code:4` is a native registration rejection result with more than one
possible cause, so it does not by itself diagnose a Ki mismatch. The parser
reads `number` from its fixed native column and the packet-data address from
`SGSN.IPs=`; unrelated tokens such as `WELCOME_SENT` are not phone numbers.

Rows originate from volatile TMSI/SGSN observations and may represent
registration attempts without an allocated TMSI. They are not an admitted or
online-device list. `ip:null` only means that no handset packet-data address was
observed: it does not prove a NAT failure. A handset data IP is expected only
after GPRS is enabled and PDP/SGSN setup succeeds; SMS uses signalling and does
not depend on that handset IP. Native CLI/read failures return `500`; a stopped
OpenBTS process returns `412`; an empty result is normal `200`.

### `GET /subscribers`

```json
{
  "subscribers": [
    {"imsi":"IMSI","number":null,"binding_consistent":true}
  ],
  "count": 1,
  "total": 1,
  "limit": 100,
  "offset": 0,
  "source": "asterisk_registry",
  "window": "full",
  "truncated": false
}
```

Missing registry DB: `404`; duplicate/inconsistent native rows: `409`; other
query failures: `500`.

### `GET /subscribers/{imsi}`

HTTP `200`: `data.subscriber` has `imsi`, nullable `number`, and
`binding_consistent`. Invalid IMSI: `422`; absent subscriber: `404`.

### `PUT /subscribers/{imsi}/number`

```json
{"number":"NUMBER"}
```

Binds/replaces one number transactionally in persistent native registries.
`101`/`411` (SMS services), `111` (local voicemail), `112`/`911` (reserved
emergency codes), and `2600`/`2602` (local voice diagnostics) are reserved and
rejected with HTTP 422. These service numbers cannot be bound to a handset.
The lab has no PSTN interconnection or real emergency-calling guarantee.
HTTP `200`:

```json
{
  "subscriber":{"imsi":"IMSI","number":"NUMBER","binding_consistent":true},
  "tmsi_projection":"updated"
}
```

`tmsi_projection` is `updated|not_present|unavailable|failed`; it reports the
best-effort volatile TMSI projection separately from persistent commit.
Important failures: invalid IMSI/number `422`, subscriber missing `404`, number
already owned/conflict `409`, transactional failure `500`.

### `DELETE /subscribers/{imsi}/number`

Idempotently removes number routing without deleting the subscriber or writing
the SIM. HTTP `200` returns the same structure with `subscriber.number:null`.
Invalid IMSI `422`; missing subscriber `404`; native transaction failure `500`.

`POST /subscribers` is removed and returns `405` with `Allow: GET`.

## 6. SMS

### `GET /sms`

HTTP `200`, including an empty current-start observation window:

```json
{
  "sms": [{
    "time":null,
    "text":null,
    "sender_number":null,
    "sender_imsi":null,
    "receiver_number":null,
    "receiver_imsi":null,
    "identity_resolution":{
      "sender_number":"unknown",
      "sender_imsi":"unknown",
      "receiver_number":"unknown",
      "receiver_imsi":"unknown"
    }
  }],
  "count":1,
  "total":1,
  "limit":100,
  "offset":0,
  "source":"smqueue.log",
  "scope":"current_start",
  "timezone":"Asia/Shanghai",
  "session":{
    "id":"SESSION_ID",
    "started_at":"2026-09-08T16:00:00+08:00",
    "ended_at":null,
    "state":"running"
  },
  "window":{"bytes":1024,"max_bytes":8388608,"truncated":false},
  "truncated":false
}
```

The scope is always `current_start`; there is no all-history query switch.
Only observations within the latest known cell-start boundary are returned.
Stopping or degrading a cell preserves that round until the next accepted start;
failure of an accepted start attempt clears the observation session. Parameter
validation rejection and duplicate-start `409` preserve the existing boundary.
Recreating the management process does not
adopt old log history: with no known start, return `200`, `sms: []`, `count: 0`,
`total: 0`, and `session: null`, even if an old log exists. Original logs are not
deleted. One rename rotation to `.1` is supported. If the boundary is lost or
cannot be verified (for example, after multiple rotations), return `200` with
empty observations and `session.state: boundary_lost`,
never another log's history; genuine I/O failures such as permission errors return
`500`. Session states are `starting`, `running`, `stopped`, or `boundary_lost`.
`running` only means the observation window is not frozen; it does not guarantee
cell readiness (query `GET /api/v1/cell`). This scope selects the current log
observation window, not the message's original creation time: messages in a
persistent queue can appear when reprocessed or replayed during this round.
Pagination and the bounded tail window apply after session scoping, not
to all historical messages. `window` retains only `bytes`, `max_bytes`, and
`truncated`; excluded bytes from prior starts do not themselves mean truncation.

`timezone` is the project's startup-configured IANA time zone, default
`Asia/Shanghai` (UTC+08:00), overridable with `TZ` before launching the project.
Native SMS timestamps without an offset are interpreted in that zone. Non-null
message `time` is RFC3339Nano with a zone offset (UTC may use `Z`); session
`started_at` and nullable `ended_at` are RFC3339 timestamps with a zone offset.
These settings control time-zone interpretation/display, not the host clock.

New images preferentially emit and
parse the keyed structured NOTICE observation `GSM_SMS_V1` with
`qtag_hex`/`from_hex`/`to_hex`/`text_hex`. Hex encoding preserves the exact
parties and body without allowing message content to inject log lines; the
qtag merges the observation with a matching legacy NOTICE in the same smqueue
process generation. Older `Got SMS rqst qtag ...` events are conservatively
supported for their timestamp and evidenced parties, but an unkeyed
`Decoded text:` line is never associated with them: without message identity,
`text` remains null rather than risking fabricated cross-message content. An
explicitly keyed decoded line may still merge by qtag. Legacy complete local
`Request Message Delivery` / `Decoded text` / `Deliver message` blocks also
remain supported. Records are deduplicated by message identity (qtag scoped to
one smqueue process generation), never by text or party content; two different
messages with identical content remain two records. The six observation fields
keep their existing nullable shape. A missing number or IMSI is completed only
when the other identifier has exactly one globally unique, internally consistent
mapping in the current subscriber registry. Duplicate IMSIs/numbers,
inconsistent/unbound entries, and service shortcodes such as `101` and `411`
remain unresolved. An observed log value is never overwritten. The four fixed
`identity_resolution` keys report `log_observation`,
`current_subscriber_binding`, or `unknown` for each identity field. A
`current_subscriber_binding` value is query-time context and must not be treated
as the binding that existed when the message was logged. These are observations,
not delivery receipts. If the registry is unavailable, current-start observations remain
available and missing identity fields stay `null` with `unknown` provenance.

Only complete entries inside the bounded tail window are exposed;
`window.truncated` and top-level `truncated` report excluded older bytes.

`GET /sms` observations from patched native smqueue can contain UTF-8 Chinese
decoded from uncompressed UCS-2 `DCS 0x08` / `0x18..0x1b`. The decoder checks
octet lengths and skips bounded UDH bytes; concatenated SMS remain separate
segment observations, not reassembled messages. Malformed payloads, unsupported
DCS and surrogate code units (including UTF-16 emoji pairs) leave text unknown
(`null`), never guessed from raw hex. Native TPDU forwarding preserves original
DCS/UDHI/user-data bytes. This receive-side support does not expand `POST /sms`.

### `POST /sms`

```json
{"imsi":"IMSI","sender":"SENDER","text":"hello"}
```

HTTP **`202`**, message `sms submitted`:

```json
{"status":"submitted","imsi":"IMSI"}
```

The acknowledgement means the upstream OpenBTS CLI accepted submission; it does
not prove delivery. Supported text is the safe ASCII intersection of the GSM
default basic alphabet, maximum 159 bytes. UCS-2/Chinese, GSM extension-table
characters, single/double quotes, and backticks are rejected with `422`.
Cell/SMS service not ready: `412`; upstream rejection/CLI failure: `500`.

The normal welcome path does not submit an SMS when the configured message is
empty. A native `WELCOME_SENT` scheduling marker records neither API submission
nor handset delivery; likewise, HTTP `202` is not delivery evidence.

## 7. Calls

### `GET /calls`

Returns active Asterisk channels:

```json
{
  "calls":[{
    "channel":"CHANNEL",
    "context":"CONTEXT",
    "extension":"EXTENSION",
    "state":"STATE",
    "application":"APPLICATION",
    "caller_id":"CALLER_ID",
    "duration_seconds":12,
    "bridge_id":null,
    "unique_id":null
  }],
  "count":1,
  "total":1,
  "limit":100,
  "offset":0,
  "source":"asterisk_active_channels",
  "window":"current_snapshot",
  "truncated":false
}
```

`count` is active returned **channels**, not lifetime calls or necessarily bridged
call pairs. Asterisk CLI unavailable/failing: `503`. `count` is the number of
active channel entries. `bridge_id` is Asterisk's bridge UUID when present, not
a bridged-channel name.

### `GET /calls/history`

Reads the real Asterisk CSV CDR (`Master.csv`):

```json
{
  "calls":[{
    "account_code":"ACCOUNT_CODE",
    "source":"SOURCE",
    "destination":"DESTINATION",
    "destination_context":"CONTEXT",
    "caller_id":"CALLER_ID",
    "channel":"CHANNEL",
    "destination_channel":"DESTINATION_CHANNEL",
    "last_application":"APPLICATION",
    "last_data":"DATA",
    "started_at":"RFC3339_TIME",
    "answered_at":null,
    "ended_at":"RFC3339_TIME",
    "duration_seconds":20,
    "billed_seconds":0,
    "disposition":"NO ANSWER",
    "ama_flags":"DOCUMENTATION",
    "unique_id":null,
    "user_field":null
  }],
  "count":1,
  "total":1,
  "limit":100,
  "offset":0,
  "source":"Master.csv",
  "window":{"bytes":2048,"max_bytes":8388608,"truncated":false},
  "truncated":false
}
```

Each item maps all 18 configured `cdr_csv` columns. The three native GMT values
are interpreted as UTC and returned as RFC3339 in the startup-configured project
time zone (`TZ`, default `Asia/Shanghai`); native CDR storage remains UTC.
`answered_at`, `unique_id`, and `user_field` are
nullable. Missing CDR: `404`; non-18-column/malformed/time/read failure: `500`.
No records are synthesized.

## 8. Network

### `GET /network[?iface=eth0]`

With no query, uses the saved profile interface; without either, returns a
precondition/validation error. HTTP `200`:

```json
{"iface":"eth0","rule_present":true,"ipv4_forwarding":true,"persisted":false}
```

Invalid interface: `422`; iptables inspection unavailable: `503`.
`ipv4_forwarding` is `true`, `false`, or `null` when the read-only
`/proc/sys/net/ipv4/ip_forward` value is unavailable. The API never changes this
sysctl. `rule_present` describes only the managed MASQUERADE rule and does not by
itself prove forwarding works.

### `PUT /network`

```json
{"iface":"eth0"}
```

`iface` is required on `PUT`; only `GET` may fall back to the saved profile.

Checks before adding the managed `192.168.99.0/24` MASQUERADE rule, so repeated
requests do not append duplicates. The cell must be stopped. HTTP `200`:

```json
{"iface":"eth0","rule_present":true,"changed":false,"ipv4_forwarding":true,"persisted":false}
```

`persisted:false` means the rule remains runtime-only. Every subsequent explicit
cell start now checks/repairs it automatically; if a firewall reset occurs while
the cell is running, stop it before explicit reapplication or restart.
Running/transitioning cell: `409`; invalid interface: `422`; iptables unavailable
or command failure: `503`. `POST /network` is removed and returns `405` with
`Allow: GET, PUT`.

## 9. Health

### `GET /health`

```json
{
  "ok":true,
  "version":"2.1.0",
  "revision":"REVISION",
  "cell":{"state":"stopped","ready":false,"sms_ready":false,"voice_ready":false},
  "time":"2026-09-08T08:00:00+08:00"
}
```

The handler does not take the start/stop transition lock and does not run an
exclusive SDR scan. Health remaining responsive during a long transition is by
design.
`time` uses RFC3339 in the startup-configured project time zone (`TZ`, default
`Asia/Shanghai`).

HTTP `200` and `ok:true` describe a responsive management handler, even if
`cell.state=degraded`. Inspect the nested cell state separately. The container's
read-only `gsm-system --healthcheck` accepts intentionally stopped or fully ready
running cells; it rejects transitioning/degraded states. Neither check proves
handset delivery, audio quality or Internet connectivity. `/health` uses the same
optional Bearer authentication as other endpoints.

## Web entry point

The same `/api/v1` API is available at the Web listener (default `18082`) with
identical Bearer-token rules. The independent `8082` port is published only when
explicitly selected at deployment. Hiding that port does not remove the Web API.
See [Web guide](WEB-CONSOLE.md).
