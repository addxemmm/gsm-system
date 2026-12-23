# Operator's guide — gsm-system 2.1

[English](USAGE.md) | [简体中文](USAGE.zh-CN.md)

This guide walks through everyday use of the Web console and the `/api/v1` API:
inspection, starting and stopping a cell, presets, subscribers, SMS, calls,
network NAT and shutdown. Exact field schemas live in [API.md](API.md); safety
boundaries live in [RULES.md](RULES.md) and [SDR.md](SDR.md).

> **Before any RF operation:** confirm local spectrum authorization,
> the correct antenna and band, a physical RF kill path and effective physical
> shielding. Use only dedicated test SIMs and terminals. Never leave a
> transmitting cell unattended.

## 1. Before you begin

| Item | What you need |
|---|---|
| Server | Ubuntu 22.04 SDR host reachable as `HOST`; Docker and Compose v2 available without interactive sudo |
| Hardware | USB3 B210 (genuine or compatible board with matching FPGA), antennas on TX/RX and RX2, dedicated test SIMs already provisioned in native databases |
| Deployment | `gsmsystem-uhd4` container created by [DEPLOY.md](DEPLOY.md); external volume `docker_gsm-data` mounted at `/data` |
| Ports | Web + same-origin API `http://HOST:18082`; standalone API `http://HOST:8082` only if `GSM_EXPOSE_API=true` |
| Language | Console supports Chinese/English; API fields and errors are stable English keys |

### Authentication

- `GSM_API_TOKEN=` empty (default) disables Bearer authentication on both
  entries. Anyone who can reach the Web port can operate the API, so restrict
  access to a trusted LAN.
- A non-empty value enables `Authorization: Bearer TOKEN` on Web same-origin API
  and standalone API. Tokens are never printed by the server; the console keeps
  a token only in current page memory and asks again after reload.
- Change tokens in the root `.env` on the server, then apply the gated deploy
  flow (`./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live --skip-build`)
  with the cell stopped. There is no hot reload.

```bash
BASE=http://HOST:18082/api/v1
AUTH=()                       # anonymous
# AUTH=(-H "Authorization: Bearer TOKEN")   # with token
```

## 2. Web console tour

Open `http://HOST:18082`. The console is embedded in the Go binary and calls the
same-origin `/api/v1`; it needs no external CDN or Node runtime.

| Page | What it shows |
|---|---|
| Dashboard | Control-plane health, cell state, SMS service readiness, voice/Asterisk readiness, five-process topology, version/revision |
| Cell control | Live process/state view; start from preset, start with complete custom parameters, reuse saved profile; stop cell; read/patch allowlisted native config |
| Presets | List, create, edit and delete editable cell profiles (`id`, `name`, optional `description`, complete `params`) |
| Connections & subscribers | Volatile connection observations plus persistent subscriber registry and number bind/unbind |
| SMS | Send safe-ASCII SMS and browse received observations for the current cell-start window |
| Calls | Active Asterisk channels and real CSV CDR history |
| Network | Inspect NAT rule and IPv4 forwarding; apply the managed rule while stopped |
| Help | Field guide, APN settings, short codes (`2600`/`2602`), token configuration |

Header controls: language switch (`中/EN`), theme, refresh, manual token entry
(`配置访问令牌`), and status indicator. Polling refreshes data but never starts
RF or submits mutations.

## 3. Inspect first

Run these read-only requests (or use the dashboard):

```bash
curl -fsS "${AUTH[@]}" "$BASE/health"; echo
curl -fsS "${AUTH[@]}" "$BASE/cell"; echo
curl -fsS "${AUTH[@]}" "$BASE/profile"; echo
curl -fsS "${AUTH[@]}" "$BASE/presets"; echo
curl -fsS "${AUTH[@]}" "$BASE/network?iface=eth0"; echo
```

Interpretation:

- `health.data.ok=true` means the management handler responded. Inspect the
  nested `cell` object (`state`, `ready`, `sms_ready`, `voice_ready`).
- `cell.state` is `stopped`, `transitioning`, `degraded` or `running`.
  `ready=true` means all five managed processes (OpenBTS, transceiver,
  sipauthserve, smqueue, Asterisk) are alive — not RF or handset acceptance.
- `profile.has_profile` tells whether `{}` reuse is available; presets `"0"`–`"4"`
  exist on a fresh volume.

## 4. Start a cell

Only one start form may be used per request. A cell must be stopped; a running
or transitioning cell returns `409`. A start can take up to about 90 seconds.

### 4.1 Start from a stored preset

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' \
  -d '{"preset_id":"0"}'
```

`preset_id` must exist in `/data/presets.json`; a missing ID returns `404`.
Presets are editable, so check the selected band/channel in the Presets page or
`GET /presets/{id}` before transmitting.

### 4.2 Start with custom parameters

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' \
  -d '{
    "arfcns":"1","c0":"540","band":"1800",
    "mcc":"001","mnc":"01","lac":"1","ci":"1",
    "short_name":"LAB","network":"eth0"
  }'
```

All nine fields are required and form one complete profile. `arfcns` must be
`"1"`. `network` is the interface **inside the container** (`eth0` on the
default Compose bridge), not the host NIC.

### 4.3 Reuse the saved profile

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

`{}` works only when a complete, valid `/data/last_start.json` exists. It does
not fill missing fields from a preset and does not accept partial overrides.

### 4.4 After starting

Poll `GET /cell` and confirm `state=running`, `ready=true`; check `sms_ready`
(SMS services) and `voice_ready` (voice services) separately. Every explicit
start checks and repairs the managed NAT rule before native services launch; a
rule failure returns `503` before RF is started.

### 4.5 Postman and Web console

- In the console, open `小区控制`, review the live state, choose a preset,
  a complete custom profile or the saved profile, confirm in the dialog, and
  watch the operation result.
- In Postman, re-import the current collection and example environment, set
  `baseUrl`, choose exactly **one** request under `Cell start / 小区启动（二选一）`
  and press **Send**. Never run the full collection; see
  [postman/README.md](../postman/README.md).

## 5. Presets and configuration

### 5.1 Manage presets

```bash
# Create
curl -fsS -X POST "${AUTH[@]}" "$BASE/presets" \
  -H 'Content-Type: application/json' \
  -d '{"id":"lab-900","name":"Lab 900","description":"Indoor fixture",
       "params":{"arfcns":"1","c0":"55","band":"900","mcc":"001","mnc":"01",
                 "lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
# Replace (path ID is immutable; params must still be complete)
curl -fsS -X PUT "${AUTH[@]}" "$BASE/presets/lab-900" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Lab 900 v2","params":{"arfcns":"1","c0":"55","band":"900",
       "mcc":"001","mnc":"01","lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
# Delete
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/presets/lab-900"
```

- IDs match `^[a-z0-9][a-z0-9_-]{0,63}$`; `id`, `name` and complete `params` are
  required on create. `description` is optional and defaults to an empty string.
- Preset CRUD only writes `/data/presets.json`. It never starts, stops,
  reconfigures or deletes a running cell's profile. Deleting a preset in use
  leaves the current cell and saved profile untouched.
- The five defaults (`"0"`–`"4"`) are editable and are not regenerated after
  deletion once v2 storage exists. Keep or replace them deliberately.

### 5.2 Read and patch native configuration

```bash
curl -fsS "${AUTH[@]}" "$BASE/config"; echo
curl -fsS -X PATCH "${AUTH[@]}" "$BASE/config" \
  -H 'Content-Type: application/json' \
  -d '{"values":{"GSM.Radio.Band":"900","GSM.Radio.C0":"55"}}'
```

Only these eight keys are writable while the cell is stopped:
`GSM.Radio.ARFCNs`, `GSM.Radio.C0`, `GSM.Radio.Band`, `GSM.Identity.MCC`,
`GSM.Identity.MNC`, `GSM.Identity.LAC`, `GSM.Identity.CI`,
`GSM.Identity.ShortName`. Empty native databases return `404`. Other keys read
by `GET /config` (including `Control.LUR.*`) are read-only through the API; use
native configuration tools deliberately if you must change them.

## 6. Connections and subscribers

`GET /connections` is a volatile view derived from native TMSI/SGSN observations
and live CLI queries. `GET /subscribers` is the persistent Asterisk registry
provisioned externally. They are different sources and are not interchangeable.

```bash
curl -fsS "${AUTH[@]}" "$BASE/connections"; echo
curl -fsS "${AUTH[@]}" "$BASE/subscribers"; echo
curl -fsS "${AUTH[@]}" "$BASE/subscribers/001010123456789"; echo

# Bind / replace number
curl -fsS -X PUT "${AUTH[@]}" "$BASE/subscribers/001010123456789/number" \
  -H 'Content-Type: application/json' -d '{"number":"10000"}'
# Unbind (does not delete subscriber or write SIM)
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/subscribers/001010123456789/number"
```

- `connections` may be empty, contain rejected registration attempts, and show
  `ip:null`. It is not an admitted or online list. `auth:0` means authentication
  has not succeeded; `reject_code:4` alone does not diagnose a Ki mismatch.
  `ip:null` does not prove NAT failure: handset packet-data addresses appear
  only after GPRS is enabled and PDP/SGSN setup succeeds, while SMS uses
  signalling and does not need that address.
- `PUT`/`DELETE` are transactional on the persistent registry. The response
  reports `tmsi_projection` (`updated|not_present|unavailable|failed`) separately;
  a projection failure does not roll back the authoritative binding.
- Reserved codes `101`, `411` (SMS services), `111` (local voicemail), `112`,
  `911` (reserved emergency) and `2600`, `2602` (voice diagnostics) cannot be
  bound. The lab has no PSTN and no real emergency-calling guarantee.
- Provisioning happens outside the API. SIM identity update requires a stopped
  cell for consistency with native databases; always back up first.

## 7. SMS

Two different paths share the SMS resource: API submission (`POST /sms`) and
native receive observations (`GET /sms`).

### 7.1 Submit an SMS

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/sms" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456789","sender":"10000","text":"hello"}'
# HTTP 202 -> {"status":"submitted","imsi":"..."}
```

- `text` is limited to the safe ASCII intersection of the GSM default basic
  alphabet, at most 159 bytes. UCS-2/Chinese, GSM extension-table characters,
  single/double quotes and backticks are rejected with `422`.
- HTTP `202 submitted` means the upstream OpenBTS CLI accepted submission. It is
  not a delivery receipt. Confirm receipt independently on the handset.
- A cell whose SMS service is not ready returns `412`; upstream CLI failure
  returns `500`.

### 7.2 View received observations

```bash
curl -fsS "${AUTH[@]}" "$BASE/sms?limit=50&offset=0"; echo
```

- Results cover only the current known cell-start window (`scope=current_start`).
  Stopping freezes the window; the next accepted start creates a new one.
  Management-process recreation before a start returns empty `sms:[]` and
  `session:null` without deleting logs or bindings.
- Patched smqueue can decode BMP UCS-2 (`DCS 0x08`/`0x18..0x1b`) to UTF-8
  Chinese text in observations. Unsupported DCS, malformed payloads and
  surrogate code units leave `text:null`; multipart SMS segments remain separate
  records and are not reassembled.
- Observed identities are taken from records; missing identities are filled only
  from a unique, consistent current subscriber binding, and
  `identity_resolution` reports provenance (`log_observation`,
  `current_subscriber_binding`, `unknown`). Service short codes such as `101`
  do not invent a subscriber identity.

## 8. Calls and test numbers

| Step | Action | Expected |
|---|---|---|
| 1 | Dial `2600` from a handset | Echo test, max 60 s, `#` exits |
| 2 | Dial `2602` | Test tone, max 30 s |
| 3 | Call between two bound test handsets | Ringing, bound caller number, two-way audio |
| 4 | Inspect `GET /calls/history` | Real Asterisk CDR with disposition and timing |

```bash
curl -fsS "${AUTH[@]}" "$BASE/calls"; echo
curl -fsS "${AUTH[@]}" "$BASE/calls/history?limit=50&offset=0"; echo
```

- `GET /calls` returns currently active Asterisk channels; its `count` is the
  number of returned channels, not lifetime calls.
- `GET /calls/history` parses `/data/log/asterisk/cdr-csv/Master.csv`. Native CDR
  timestamps are stored in UTC and converted to the startup `TZ` timezone on
  output; no synthetic calls are generated. Missing CDR returns `404`.
- A SIP/module test or a green API response is not proof of radio audio. If
  `2600`/`2602` fail, check processes, channel allocation and SIP evidence before
  changing peer routing.

## 9. Network and GPRS

```bash
curl -fsS "${AUTH[@]}" "$BASE/network?iface=eth0"; echo
# Only while the cell is stopped:
curl -fsS -X PUT "${AUTH[@]}" "$BASE/network" \
  -H 'Content-Type: application/json' -d '{"iface":"eth0"}'
```

- `GET` reports `iface`, `rule_present`, read-only `ipv4_forwarding` and
  `persisted`. `PUT` is idempotent (`changed:false` on repeat) and adds the
  managed MASQUERADE rule for `192.168.99.0/24` only if absent. Running or
  transitioning cells return `409`.
- `persisted:false` means the rule lives in the container network namespace and
  must be reapplied after a host firewall or network reset. Every explicit cell
  start checks/repairs a missing rule; if a reset happened while running, stop
  the cell before reapplication or restart.
- `ipv4_forwarding` is read-only: the API never modifies sysctl. Container
  Compose sets `net.ipv4.ip_forward=1`.
- `ip:null` on connections may be normal before GPRS/PDP setup. Validate packet
  data in layers: GPRS enabled and handset data settings → SGSN/PDP and observed
  handset IP → TUN traffic, forwarding/NAT → upstream DNS reachability → handset
  HTTP/HTTPS. New volumes seed `GPRS.Enable=1` and `GSM_GPRS_DNS`; existing
  volumes keep their native settings. See [GPRS-RECOVERY.md](GPRS-RECOVERY.md)
  and [SIM.md](SIM.md).

## 10. Stop, shutdown and maintenance

### Stop the cell

```bash
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/cell"; echo
curl -fsS "${AUTH[@]}" "$BASE/cell"; echo
```

`DELETE /cell` is idempotent and returns `stopped:true|false`. It sends TERM
before KILL so Asterisk can flush CDR data. Verify `state=stopped` and all
native process flags false before config, network, subscriber or deployment
changes.

### Shutdown the service

- Stopping the cell leaves the Web/API reachable. Stopping the whole system
  means stopping the verified `gsmsystem-uhd4` container manually; it will not
  restart automatically (`restart: "no"`).
- After a host/Docker reboot, manually `docker start gsmsystem-uhd4`, inspect
  state, then start the cell explicitly. No cell starts automatically.

```bash
docker inspect --format '{{.Name}} {{.Config.Image}} {{.State.Status}}' gsmsystem-uhd4
docker stop --time 90 gsmsystem-uhd4
docker start gsmsystem-uhd4
```

- Never use `docker compose down -v`, broad `docker system prune` or volume
  removal; they can delete data. Backup, upgrade and cleanup steps are in
  [DEPLOY.md](DEPLOY.md) and [OPERATIONS.md](OPERATIONS.md).

## 11. Reading results correctly

| Observation | Means | Does not mean |
|---|---|---|
| `health.data.ok=true` | Management handler responded | Radio, handset or Internet health |
| `cell.state=running, ready=true` | Five managed processes alive | RF lock, attach, SMS delivery, voice quality |
| `cell.state=degraded` | Native service set incomplete | A unique root cause |
| Container `healthy` | State-aware probe passed | Sustained RF stability |
| `POST /sms` HTTP `202` | OpenBTS CLI accepted submission | Handset delivery |
| `connections` row with `auth:0` | Authentication not successful | Admitted handset |
| `connections ip:null` | No handset data IP observed | SMS failure or proven NAT fault |
| `network persisted:false` | Runtime rule in namespace | Host firewall persistent rule |
| `GET /sms session:null` | No current-start window after restart | Data deleted |

## 12. API conventions

- Mutations require `Content-Type: application/json`; body must be exactly one
  JSON object. Unknown fields, `null`, arrays and trailing JSON are rejected.
- Every response carries `X-Request-ID` and a `request_id` in the body. Keep
  `request_id` when reporting problems; never publish tokens or real sections of
  logs containing IMSIs/SMS.
- Common error codes: `40001` malformed JSON, `40101` missing/bad bearer token,
  `40401` not found, `40501` method not allowed, `40901` state conflict,
  `41201` unmet precondition, `41301` body too large, `41501` wrong media type,
  `42201` validation failure (`data.errors`), `50001` internal/native error,
  `50301` hardware/native service unavailable. Full contract in
  [API.md](API.md).
- Lists (`/connections`, `/subscribers`, `/sms`, `/calls`, `/calls/history`)
  accept `limit` (`1..500`, default `100`) and `offset` (`0..1000000`);
  unknown or repeated query parameters return `422`. Each response includes
  `items`/`count`/`total`/`limit`/`offset` plus the listed arrays, `source`,
  `window` and `truncated`.

## 13. Verification checklist

1. Read-only: `health`, `cell`, `profile`, `presets`, `network`, logs collected.
2. Start one explicit test cell; verify state and process readiness.
3. Inspect `/connections` versus `/subscribers`; confirm test SIM provisioning.
4. Bind one unique test number; check persistent result and `tmsi_projection`.
5. Test `2600` and `2602`, then two-way peer calls and real CDR rows.
6. Test short Chinese SMS in both directions; test one ASCII API submission and
   record independent handset receipt separately.
7. Test packet data and DNS reachability in layers; do not treat an IP or NAT
   rule as Internet success.
8. Stop the cell; verify `stopped`; confirm no RF is emitted after container
   recreation and data persists.
9. Record date, image digest/revision, request IDs and logs privately; share only
   sanitized summaries.

See also [OPERATIONS.md](OPERATIONS.md), [DEPLOY.md](DEPLOY.md) and
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).
