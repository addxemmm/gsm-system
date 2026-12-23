[English](MIGRATION.md) | [简体中文](MIGRATION.zh-CN.md)

# Migration to 2.1

## 1. What changed

| Before | 2.1 | Required action |
|---|---|---|
| project-owned Flask/Python management | one Go binary | remove old runtime and wrappers |
| root `/start`, `/stop`, `/ueinfo`, etc. | `/api/v1` resources | update every client |
| mixed “UE/subscriber” semantics | `/connections` + `/subscribers` | choose volatile vs persistent resource |
| set-number action endpoint | `PUT/DELETE .../{imsi}/number` | model number as a resource |
| SMS success looked final | HTTP `202`, `sms submitted` | track delivery outside this acknowledgement |
| appended iptables rules | `GET/PUT /network`, idempotent | use PUT and reapply after host reset |
| multiple Docker definitions/tags | one Dockerfile/Compose; versioned tags | use release script |
| numeric carrier presets/default fields | persistent `/api/v1/presets` with defaults `"0"`..`"4"` | remove deprecated YAML keys; verify/edit the v2 presets |

UHD still uses Python/Mako as an upstream **build-time** dependency. OpenBTS,
Asterisk, and UHD are not rewritten in Go. Only the project-owned control plane
is Go-only.

## 2. API client migration

| Removed | Replacement |
|---|---|
| `POST /start` | `POST /api/v1/cell` |
| `POST /stop` | `DELETE /api/v1/cell` |
| `POST /ueinfo` | `GET /api/v1/connections` |
| `POST /smsinfo` | `GET /api/v1/sms` |
| `POST /sendsms` | `POST /api/v1/sms` |
| `POST /setphonenumber` | `PUT /api/v1/subscribers/{imsi}/number` |
| `POST /getconfig` | `GET /api/v1/config` |
| `POST /allconfig` | `PATCH /api/v1/config` |
| `POST /iptables` | `PUT /api/v1/network` |
| `GET /healthz`, `/status`, `/profile` | versioned `/api/v1/health`, `/cell`, `/profile` |
| legacy preset IDs/root preset routes | `GET/POST /api/v1/presets`, `GET/PUT/DELETE /api/v1/presets/{id}` |

Do not retry old methods on `405`; update the client. Root paths intentionally
return `404`.

`PATCH /api/v1/config` now updates a map atomically at the API boundary:

```json
{"values":{"GSM.Identity.ShortName":"LAB","GSM.Radio.Band":"900"}}
```

Only the eight radio/identity keys listed in `API.md` are writable; arbitrary
native keys such as `Control.LUR.*` return `422`. The old `{name,value}` body is
rejected.

## 3. Configuration migration

The 2.1 YAML loader rejects unknown keys and multiple YAML documents. Before
deployment, remove these retired fields from copied/custom configuration:

- `default_arfcns`, `default_c0`, `default_band`, `default_mcc`, `default_mnc`,
  `default_lac`, `default_ci`, `default_short_name`, `default_network`;
- `smqueue_seed_path`;
- `max_upload_bytes`.

Use `max_history_bytes` for bounded SMS/CDR log reads. Its default is `8388608`
(8 MiB) and accepted range is `65536..67108864`. The removed `default_*` fields
were tied to pre-2.1 YAML fallback behavior and remain invalid. The independent
v2 preset store initializes IDs `"0"`..`"4"`; first start may reference one of
them, another user preset, or submit a complete valid profile.

User presets are stored in `/data/presets.json`; the independent last-start
profile remains `/data/last_start.json`. Existing saved profiles or manually
migrated presets must set required `network` to the **container** interface
`eth0`, not a host NIC such as `ens33`. Stop RF first and update the persisted
JSON atomically.

### Preset store v1→v2

On the first read of a valid version-1 `/data/presets.json`, the service adds
only missing default IDs and atomically writes version 2. An existing user item
under `"0"`..`"4"` wins and is never overwritten. Version 2 is authoritative:
later user edits or deletions, including deletion of a default, survive restart
and are not reseeded. Invalid/corrupt versions, I/O failures, or a migration
that would exceed 256 entries fail closed without overwriting the source.

## 4. Back up native state

Before recreating an older container, stop the cell and pause management writes.
Use SQLite `.backup` for OpenBTS, sipauthserve, smqueue, and Asterisk; also copy
`Master.csv` if present. Verify each database with `PRAGMA quick_check`.
For the full command steps, see [`DEPLOY.md`](DEPLOY.md).

Never delete `docker_gsm-data` during migration.

## 5. Deploy the stable runtime image

```bash
cd ~/gsm-system
docker volume inspect docker_gsm-data >/dev/null
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live
```

The script builds only `gsm-system:2.1` and records the 12-character source
revision in OCI/binary metadata. Only after container, HTTP, and binary-health
validation does it remove superseded GSM runtime objects and unused build cache.
After acceptance, only the active `gsm-system:2.1` image remains; stopped GSM
rollback containers are removed while the external business-data volume is
kept.

## 6. Validate in order

1. `go test ./...` and `go vet ./...` on the development checkout.
2. Server-side isolated image smoke test without RF.
3. `GET /api/v1/health`, `/cell`, `/profile`, `/network`.
4. Start one legal test cell and check `state`, `ready`, `sms_ready`,
   `voice_ready`.
5. Attach a dedicated test SIM; compare `/connections` and `/subscribers`.
6. Bind a test number; submit safe-ASCII SMS; verify reception separately.
7. Place a two-way call; compare active channels and `/calls/history` CDR.
8. Stop the cell and verify log/CDR/database persistence after recreation.

Steps 1–2 and the applicable non-RF portions of steps 3 and 8 passed on
2026-09-08. A local
Asterisk bridge fixture also verified the calls API and a real 18-column
`ANSWERED` CDR without SIP, handsets, or RF. Steps 4–7 and handset/RF portions
of step 8 remain pending.

## 7. Current retention policy

There is no retained previous image or stopped rollback container. Future
recovery uses a deliberately selected source revision and a fresh deployment of
the current version. The external `docker_gsm-data` volume remains
operator-owned and must not be deleted.

The former audit remains as historical context only: [`AUDIT-2026-09.md`](AUDIT-2026-09.md).
