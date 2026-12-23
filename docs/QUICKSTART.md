[English](QUICKSTART.md) | [简体中文](QUICKSTART.zh-CN.md)

# Quick start 2.1

> Run Docker, SDR, and RF commands only on the SDR host. The 2.1 management
> plane is deployed and non-RF acceptance passed. RF and handset acceptance are
> still pending.

Prerequisites: Ubuntu 22.04, Docker Compose, a USB3-connected B210,
Web port `18082` (optional standalone API `8082`), the external `docker_gsm-data` volume, and externally provisioned
test SIMs. Replace every placeholder; never commit real IMSIs, numbers, tokens,
or host addresses.

## 1. Deploy without transmitting

Set repository-root `.env` as described in [DEPLOY.md](DEPLOY.md): blank
`GSM_API_TOKEN` disables authentication; a non-empty value enables it.
First synchronize committed source as described in DEPLOY.md. A fresh server
also needs pinned vendor inputs; uncommitted working-tree edits are not deployed.

```bash
cd ~/gsm-system
docker volume inspect docker_gsm-data >/dev/null || docker volume create docker_gsm-data
./scripts/prefetch_vendor.sh
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live
```

Container creation does not start a cell. First inspect non-RF state:

```bash
BASE=http://HOST:18082/api/v1 # Web same-origin API
AUTH="" # or: AUTH="Authorization: Bearer TOKEN"
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/health"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/cell"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/profile"; echo
```

`health.data.ok=true` means the HTTP process is healthy. `cell.data.ready=true`
means all five managed processes are alive; neither value proves RF, attach,
SMS delivery, or voice quality.

Each explicit cell start now checks/repairs the runtime NAT rule before radio
launch. You can also inspect and apply it while stopped for diagnostics:

```bash
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/network?iface=eth0"; echo
curl -fsS -X PUT "$BASE/network" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"iface":"eth0"}'
```

`persisted:false` is expected: the rule itself is runtime-only, but preset,
custom and saved-profile starts all restore it if missing. A rule setup failure
returns 503 before RF launch.

## 2. Start one legal test cell

Confirm the antenna, permitted band/channel, RF kill path, and container
interface. With the default Compose bridge, required `network` is `eth0` (not a
host NIC such as `ens33`). The first start can use a complete profile:

```bash
curl -fsS -X POST "$BASE/cell" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' \
  -d '{"arfcns":"1","c0":"C0","band":"1800","mcc":"MCC","mnc":"MNC","lac":"LAC","ci":"CI","short_name":"LAB","network":"eth0"}'
```

- `arfcns` is exactly `"1"`.
- GSM 900 `c0`: `0..124` or `975..1023`; DCS 1800: `512..885`.
- `lac`: `1..65279`; `ci`: `0..65535`.
- Or inspect the five defaults and explicitly start default `"0"` (`addx`)
  after validating its band/channel for the lab:

```bash
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/presets"; echo
curl -fsS -X POST "$BASE/cell" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"preset_id":"0"}'
```

  IDs `"0"`..`"4"` are respectively `addx`, two `ChinaMobile`, and two
  `ChinaUnicom` presets (distinguished by ID/band); all use
  `arfcns/lac/ci="1"` and container `network="eth0"`. See [API.md](API.md) for
  the exact band/C0/MCC/MNC matrix.
- To add an independent user fixture without modifying or deleting a default:

```bash
curl -fsS -X POST "$BASE/presets" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' \
  -d '{"id":"lab-900","name":"Lab 900","description":"Indoor fixture","params":{"arfcns":"1","c0":"55","band":"900","mcc":"001","mnc":"01","lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
```

  Preset CRUD alone never starts/reconfigures the cell.
- A later `POST /cell` with `{}` reuses the saved last profile. It neither fills
  a partial body nor falls back to a default preset.

```bash
curl -fsS -X POST "$BASE/cell" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{}'
```

Poll `GET /cell`; expect `state=running`, `ready=true`, and inspect
`sms_ready`/`voice_ready` separately.

### Postman: choose one start mode

Re-import the current collection, then use your configured environment or the
**gsm-system 2.1 example** template, confirming that `baseUrl`
targets this host and setting the
optional `token` only when authentication is enabled. Open **Cell start**
and press **Send** on exactly one request.

- **POST /cell — Preset**: `start_preset_id=0` by default;
  replace it with any stored preset
  ID. `default_preset_id` is only for read-only default lookup, and `preset_id`
  remains the preset-CRUD fixture.
- **POST /cell — Custom**: provide every variable:
  `arfcns=1`, `band=1800`, `c0=540`,
  `mcc=001`, `mnc=01`, `lac=1`, `ci=1`, `short_name=addx`, `iface=eth0`.

The start pre-request check still explains unresolved variables, an empty or
mixed JSON body, and an incomplete custom body in the Console, then skips that
invalid start before RF is requested. There is no enable switch: **Send** sends
a valid request directly. Old `enable_mutations` and `enable_rf_start`
environment values may be deleted or left in place because they are ignored.

Do not run the full collection: start, delete, and SMS requests have real
effects. `verify_factory_defaults` is an independent response-assertion option
and does not affect sending.

A sent start can take up to 90 seconds. Then send `GET /cell` and inspect
`state`, `ready`, `sms_ready`, and `voice_ready`. The API also supports `{}` to
reuse a valid saved profile, but it is distinct from preset/custom and is not a
preset override.

## 3. Connections versus subscribers

After manual network selection and attach:

```bash
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/connections"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/subscribers"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/subscribers/IMSI"; echo
```

`connections` is a volatile registration/TMSI observation and may be empty or
contain rejected attempts; it is not an admitted or online-device list.
`subscribers` is the persistent Asterisk registry. During a rolling 2.1 upgrade,
connection rows may additionally contain nullable integer `auth` and
`reject_code` fields. Values are passed through from native records: AUTH is
`0=unauthorized`, `1=registrar-authorized`, `2=open-registration`, or
`3=fail-open`, and no recorded value is a live-online indicator.
`reject_code:4` alone does not identify a unique cause or prove a Ki
mismatch. `auth:0` means authentication has not succeeded, and rejection code 4
alone does not prove a Ki mismatch.

`ip:null` means no handset packet-data address was observed; it does not prove
NAT failure. Such an address is expected only after GPRS and PDP/SGSN setup are
ready, while SMS uses signalling and does not depend on it. The broadcast PLMN
`001/01` is not an IMSI-prefix allowlist: a `001/11` test SIM may attempt manual
selection but must satisfy the active admission policy. Strict registrar mode
requires matching provisioning/authentication; open registration instead needs
an explicit matching rule and is not enabled by an empty rule.
Automatic selection may also select a permitted roaming network rather than
matching only the IMSI prefix; see TS 23.122
[4.4.3.1.1/4.4.3.1.2](https://www.etsi.org/deliver/etsi_ts/123100_123199/123122/18.11.00_60/ts_123122v181100p.pdf).

Bind a unique test number only inside a controlled mutation window:

```bash
curl -fsS -X PUT "$BASE/subscribers/IMSI/number" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"number":"NUMBER"}'
```

The Asterisk update is transactional. `tmsi_projection` is best effort and may
be `updated`, `not_present`, `unavailable`, or `failed`; it does not roll back the
authoritative binding.

## 4. SMS and voice

```bash
curl -fsS -X POST "$BASE/sms" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"IMSI","sender":"NUMBER","text":"hello"}'
# HTTP 202, data.status == "submitted"

curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/sms"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/calls"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/calls/history"; echo
```

`POST /sms` accepts at most 159 bytes from the documented safe ASCII/GSM-default-basic
intersection. It rejects UCS-2/Chinese, extension-table characters, quotes, and
backticks. HTTP `202` means submitted directly through the OpenBTS CLI, not
delivered and not queued through an API-owned `smqueue` job.

`GET /sms` is a different path: patched smqueue observations support BMP UCS-2
Chinese. Unsupported encodings, malformed data and absent historical text may
remain `null`; long messages are observed as segments, not reassembled. Results
use `scope=current_start`: stop freezes the window, the next accepted start
creates a new one, and manager recreation leaves `session:null` until a start.
Logs and number bindings are not deleted. Default timezone is `Asia/Shanghai`,
customizable using root `.env` `TZ` before recreation.

Before peer calls, dial **2600** for echo (60-second cap, `#` exits) and **2602**
for a test tone (30-second cap). These built-in service numbers need no subscriber
binding. A route/module test passing is not proof of radio audio; if these fail,
inspect radio/channel/SIP evidence before changing peer routing.
See the [operations manual](OPERATIONS.md) and
[Postman guide](../postman/README.md).

An empty normal welcome-message setting submits nothing. `WELCOME_SENT` is a
native scheduling marker, not a phone number and not proof of delivery.

`GET /calls` lists current Asterisk channels. `/calls/history` reads real
Asterisk CSV CDR rows stored in UTC and displays them in the configured project
timezone; neither endpoint creates synthetic calls.

## 5. Network and stop

```bash
curl -fsS -X DELETE "$BASE/cell" ${AUTH:+-H "$AUTH"}; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/network?iface=eth0"; echo
curl -fsS -X PUT "$BASE/network" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"iface":"eth0"}'
```

Stop is idempotent and sends TERM before KILL, allowing Asterisk time to flush
CDR data. Only after stop, network `PUT` is idempotent and valid;
`persisted:false` means
the managed iptables rule must be reapplied after a host/firewall reset.
`ipv4_forwarding` is read-only (`true|false|null`); the API does not change
sysctl, and `rule_present` alone is not proof of forwarding. A running cell must
be stopped with DELETE before network GET/PUT; otherwise PUT returns `409`.

## Troubleshooting

| Symptom | Check |
|---|---|
| `40101` | configure the matching Bearer `TOKEN`, or omit auth when the server token is empty |
| `40901` | stop the cell before config/network mutation; do not start twice |
| `41201` | inspect `sms_ready`, `voice_ready`, or required native process state |
| `42201` | inspect `data.errors`; verify radio ranges, IMSI, number, SMS alphabet, and interface |
| `50301` | inspect the named native dependency on the SDR host; do not infer RF success from health |
| connection rows with `auth:0` | authentication has not succeeded; compare persistent `SIP_BUDDIES`/`DIALDATA` rows and `sipauthserve` logs; do not count rows as admitted handsets |
| `reject_code:4` | correlate native logs and subscriber provisioning; this code alone does not prove a Ki mismatch |
| `ip:null` | check `GPRS.Enable` and `SGSN.IPs=`/PDP readiness separately from a healthy NAT rule; SMS does not require this IP |
| empty connections | wait for/manual-select the test network; compare the persistent subscriber record |
| SMS not received | `202` and `WELCOME_SENT` are not delivery evidence; inspect `/data/log/smqueue.log` and handset state |
| no CDR | verify `/data/log/asterisk/cdr-csv/Master.csv`, CDR modules, and a completed call |

For a read-only inspection, run only **Read-only**. Send each
request under **Mutations** individually; cell start
still has no automated RF acceptance.

For a management-plane-only preset CRUD/error smoke test (no valid cell start
and no RF), run from the development checkout. The script reads the optional
token from `GSM_API_TOKEN` and cleans up its unique fixture in `finally`:

```powershell
.\scripts\tests\presets_smoke.ps1 -BaseUrl http://HOST:18082/api/v1
```

The script only verifies preset CRUD and `409/404/422`; it does not send a valid
cell start.

On the Ubuntu SDR server only, an already-built image can be checked without
RF hardware or host exposure:

```bash
./scripts/tests/test_presets_image.sh IMAGE
```

The script uses an isolated temporary volume, publishes no port, grants no USB
or privileged access, and mocks the UHD detector with `/bin/false`. It covers
the five exact defaults, optional-description CRUD, restart persistence,
non-respawn after deletion in v2, and both preset/explicit start paths ending
at expected `503 no hardware`, then cleans up. This Docker script runs only on
the Ubuntu SDR server; it uses an isolated temporary volume, publishes no port,
grants no USB/privileged access, and stops both start paths at the no-hardware
stage without transmitting.
