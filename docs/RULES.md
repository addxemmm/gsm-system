[English](RULES.md) | [简体中文](RULES.zh-CN.md)

# Operating rules

These rules describe release 2.1.

For step-by-step checks and incident evidence, use [OPERATIONS.md](OPERATIONS.md).
For imported collection settings and assertions, use [Postman README](../postman/README.md).

## 1. Control plane and native state

The project-owned control plane is Go-only and has no account database or job
queue. OpenBTS and Asterisk retain their native SQLite state.

| State | Location | Persistence |
|---|---|---|
| last cell profile | `/data/last_start.json` | persistent, mode `0600` |
| user/default presets | `/data/presets.json` | persistent v2, five defaults on first initialization, mode `0600` |
| OpenBTS databases | `/data/state/OpenBTS/` | persistent external volume |
| Asterisk registry | `/data/state/asterisk/sqlite3.db` | persistent external volume |
| current TMSI table | `/var/run/TMSITable.db` | volatile |
| API/native logs | `/data/log/` | persistent with rotation |
| Asterisk CDR | `/data/log/asterisk/cdr-csv/Master.csv` | persistent |

Profile writes use a same-directory temporary file, `fsync`, atomic rename, and
`0600`.

## 2. API-only operation

All public routes are below `/api/v1`. Retired root routes are intentionally not
registered; do not recreate wrappers for `/start`, `/stop`, `/sendsms`,
`/setphonenumber`, or `/iptables`.

Every response uses:

```json
{"code":0,"message":"ok","data":{},"request_id":"REQUEST_ID"}
```

- `code=0` means the HTTP operation succeeded; always inspect the HTTP status.
- Send `Authorization: Bearer TOKEN` only when `GSM_API_TOKEN` is configured.
- JSON mutation bodies are one object. Unknown fields and malformed/trailing
  JSON are rejected.
- Use `X-Request-ID`/`request_id` when correlating `/data/log/system.log`.

The YAML loader also rejects unknown keys and multiple documents. Release 2.1
removes `default_*`, `smqueue_seed_path`, and `max_upload_bytes`; copied configs
must delete them. `max_history_bytes` bounds SMS/CDR reads (default 8 MiB,
allowed 64 KiB..64 MiB).

## 3. Cell lifecycle

- Release 2.1 supports exactly one ARFCN: `arfcns="1"`.
- GSM 900: `c0=0..124` or `975..1023`; DCS 1800: `512..885`.
- `lac=1..65279` is the software-compatible range; `ci=0..65535`.
- First start may submit all required parameters or reference a user-created
  or default preset with `{"preset_id":"0"}`. Empty `{}` may reuse a valid
  saved profile. A new volume initializes IDs `"0"`..`"4"`. `preset_id` and
  explicit fields are mutually exclusive.
- `DELETE /api/v1/cell` is idempotent. Shutdown sends TERM before KILL so
  Asterisk can flush CDR data.
- `ready` means the five managed services are alive; it does **not** prove RF,
  handset attach, SMS delivery, or voice quality.
- `state` is `stopped`, `transitioning`, `degraded`, or `running`.

Preset IDs match `^[a-z0-9][a-z0-9_-]{0,63}$`. Create requires `id`, `name`,
and complete valid `params`; `description` is optional and omission stores an
empty string. Update replaces `name`, optional `description`, and complete
`params` while the path ID remains immutable.
Preset CRUD only changes `/data/presets.json`: it never changes, starts, stops,
or restarts the current cell, and deleting a used preset leaves the running
cell and last profile intact.

Default preset matrix (all also include
`arfcns/lac/ci="1"`, `network="eth0"`):

| ID | name / short_name | band | c0 | mcc | mnc |
|---|---|---:|---:|---:|---:|
| `"0"` | `addx` | `1800` | `540` | `001` | `01` |
| `"1"` | `ChinaMobile` | `900` | `55` | `460` | `00` |
| `"2"` | `ChinaMobile` | `1800` | `540` | `460` | `00` |
| `"3"` | `ChinaUnicom` | `900` | `70` | `460` | `01` |
| `"4"` | `ChinaUnicom` | `1800` | `668` | `460` | `01` |

The one-time v1→v2 migration fills only missing default IDs; it never
overwrites existing user records with those IDs. Once v2 is written, editing or
deleting any default is authoritative and does not regenerate it. Corrupt or
unsupported stores fail closed.

## 4. Connections, subscribers, and numbers

`GET /connections` is a view of current/volatile attach state.
`GET /subscribers` is the persistent registry. They are not interchangeable.
Number updates are scoped to one subscriber:

```text
GET    /api/v1/subscribers/{imsi}
PUT    /api/v1/subscribers/{imsi}/number
DELETE /api/v1/subscribers/{imsi}/number
```

A SIM must be provisioned externally and must exist in the native registries.
Binding updates the related native records transactionally; unbinding removes
number routing but does not erase or rewrite the SIM. Never use a production
IMSI for destructive tests. Use a dedicated test SIM/IMSI and retain a database
backup.

Do not bind `111`, `112`, or `911`. This isolated dialplan has no PSTN connection
and does not guarantee real emergency calling.

## 5. SMS and calls

SMS submission is intentionally narrower than “GSM-7 support”:

- safe ASCII/GSM-default-basic intersection only;
- at most 159 bytes (the upstream CLI appends a space);
- no UCS-2/Chinese, extension-table characters, single/double quotes, or
  backticks;
- `202 sms submitted` acknowledges upstream queue submission only, never
  handset delivery.

`GET /calls` reports active Asterisk channels. Its count is the number of
currently returned channels, not a lifetime call counter. `GET /calls/history`
parses the real Asterisk CSV CDR; it does not synthesize calls.

## 6. Network configuration

- `GET /api/v1/network?iface=eth0` inspects the managed MASQUERADE rule.
- `PUT /api/v1/network {"iface":"eth0"}` applies it idempotently.
- `network`/`iface` names the interface inside the container. Under the default
  Compose bridge this is `eth0`, not a host NIC such as `ens33`.
- A success payload reports `persisted:false`: the rule is runtime state and
  must be applied again after host firewall/network reset.
- `ipv4_forwarding` is a read-only `true|false|null` observation. The API does
  not change sysctl, and `rule_present` alone does not prove forwarding works.
- Interface names are passed as argv, validated, and never interpolated into a shell.

## 7. Logs

Go binds `/dev/log` only when it is a socket path it can safely own; it does not
overwrite an active socket or regular file. It routes messages into
`smqueue.log`, `openbts-syslog.log`, and `system.log`, each mode `0600`, rotated
at 16 MiB with one `.1` backup. OpenBTS startup stdout/readiness remains in
`openbts.log`.

## 8. Change discipline

- API changes must update `docs/API.md`, `docs/api/openapi.yaml`, Postman, and
  `internal/contract` tests together.
- `go test ./...` and `go vet ./...` are development-machine checks.
- Docker image build, image smoke test, cell start, and RF acceptance run only
  on the SDR host.
- Re-import the current Postman collection and use your configured environment
  or the example template. Old `enable_mutations`
  and `enable_rf_start` values are ignored
  and may be removed. `token` remains optional.
- Run only the Read-only group for read-only checks. Start exactly
  one preset/custom request under Cell start and send
  Mutations requests individually. Never run the
  full collection: start, delete, and SMS execute without an extra switch.
- Cell-start JSON validation and Console reasons remain. `verify_factory_defaults`
  is an independent response assertion and never gates sending.
- Never commit real IMSIs, numbers, tokens, IPs, PCAPs, logs, or databases.
