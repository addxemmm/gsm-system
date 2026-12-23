# Troubleshooting and FAQ — gsm-system 2.1

[English](TROUBLESHOOTING.md) | [简体中文](TROUBLESHOOTING.zh-CN.md)

Start with read-only evidence collection; never replace containers or delete
volumes to "reset" a fault. Run host/Docker commands on the SDR server only.

## 1. First-response checklist

```bash
# Host
date -Is
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker inspect --format '{{.Config.Image}} {{.Image}} {{.State.Status}} {{.State.Health.Status}}' gsmsystem-uhd4
docker logs --tail 150 gsmsystem-uhd4

# In-container read-only checks
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --version
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --healthcheck
docker exec gsmsystem-uhd4 date -Is
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts-syslog.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/smqueue.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/system.log
```

`--healthcheck` intentionally exits non-zero for `transitioning`/`degraded`
states. Continue collecting the remaining evidence instead of looping restarts.

API-side checks (add the token header when configured):

```bash
BASE=http://127.0.0.1:18082/api/v1
curl -i -sS "$BASE/health"
curl -i -sS "$BASE/cell"
curl -i -sS "$BASE/profile"
curl -i -sS "$BASE/network?iface=eth0"
```

## 2. Symptom → check → action

### Access and authentication

| Symptom | Likely cause | Check and action |
|---|---|---|
| Web `18082` unreachable | Container stopped, port not published or wrong host address | `docker ps -a`; check `GSM_BIND_ADDRESS`, `GSM_WEB_PORT` in `.env`; confirm host firewall; after reboot `docker start gsmsystem-uhd4` |
| API `8082` connection refused | Standalone API not exposed | Set `GSM_EXPOSE_API=true` in root `.env` and run the deploy script with `--skip-build`, or merge `docker-compose.api.yml` directly; Web-origin `/api/v1` is always available on 18082 |
| `401` / `40101` | Token required and missing/wrong | Send `Authorization: Bearer TOKEN` matching `GSM_API_TOKEN`; in the console use `配置访问令牌`; an empty server token disables auth |
| Auth behavior changed unexpectedly | Container not recreated after `.env` edit | Recreate through the deploy flow with the cell stopped and the matching `.release-revision`; no hot reload |
| Browser requests blocked by origin | TLS proxy or different origin than configured | Use same-origin LAN access or set exact `GSM_WEB_PUBLIC_ORIGIN`; do not use arbitrary forwarded headers |
| Old URLs return `404` | 2.1 removed root routes such as `/start`, `/stop`, `/ueinfo`, `/sendsms`, `/iptables` | Use `/api/v1/*` documented in [API.md](API.md); removed methods return `405` |
| `405` with `Allow` header | Method not supported for this resource | Inspect `Allow`; e.g. `POST /subscribers` is retired; use existing subscriber/number endpoints |

### Cell lifecycle

| Symptom | Likely cause | Check and action |
|---|---|---|
| `POST /cell` returns `409` | Cell running or transitioning, or another start in progress | `GET /cell`; wait for transition to finish or `DELETE /cell` then retry explicitly |
| `POST /cell` returns `422` | Missing/mixed fields or out-of-range values | Inspect `data.errors`; custom start needs all nine fields; `arfcns="1"`; band/c0/lac/ci/mcc/mnc rules in [RULES.md](RULES.md) |
| `POST /cell` returns `404` | Preset ID not found | `GET /presets` or the console Presets page; a preset must exist before use |
| `POST /cell` returns `503` | SDR unavailable, native dependency missing or NAT setup failed | Check `lsusb`, UHD device ownership, stopped-state NAT, and container logs; do not probe SDR while the transceiver owns it |
| `POST /cell` with `{}` returns `422` | No complete valid saved profile | Start once with a complete profile or preset; subsequent `{}` reuse then works |
| Start hangs then fails | UHD receive timeout or native startup failure | Inspect `openbts.log` for `Receive timeout`, recovery messages or process errors; see [UHD-RX-RECOVERY.md](UHD-RX-RECOVERY.md) |
| `cell.state=degraded` | Only some of the five managed processes are alive | Compare process flags in `/cell`; inspect the corresponding native log; stop the cell explicitly before any recovery |
| Container restarts do not start cell | Intentional `restart: "no"` and explicit start policy | Start the cell via API/console after starting the container |

### Subscribers, SMS and calls

| Symptom | Likely cause | Check and action |
|---|---|---|
| `GET /subscribers` returns `404` | Asterisk registry DB missing/unreadable | Check `/data/state/asterisk/sqlite3.db` and Asterisk logs; verify volume is mounted |
| `GET /subscribers` returns `409` | Duplicate/inconsistent native rows | Inspect the registry privately, restore from backup before editing; never hand-edit while the cell runs |
| `PUT .../number` returns `409` | Number already bound elsewhere or conflict | Choose a unique test number; check `/subscribers` |
| `PUT .../number` returns `422` | Invalid IMSI/number or reserved code | 15-digit IMSI; reject `101`,`411`,`111`,`112`,`911`,`2600`,`2602` |
| `connections` empty | No registration observed yet, wrong SIM/PLMN or rejected attempts | Confirm test SIM is provisioned, manual network selection, compare with `subscribers`; empty rows are not proof of a software crash |
| `connections` shows `auth:0` or `reject_code:4` | Authentication/registration not successful | Compare native `SIP_BUDDIES`/`DIALDATA` and sipauthserve logs; `reject_code:4` alone does not prove Ki mismatch |
| `connections` shows `ip:null` | No handset data IP observed | Check GPRS/PDP state separately; SMS does not need this IP. Don't treat as SMS or NAT failure |
| `POST /sms` returns `422` | Unsupported text or field error | Only safe ASCII from GSM default basic alphabet, ≤159 bytes; no Chinese/UCS-2/quotes/backticks |
| SMS submitted (`202`) but not received | Upstream accepted submission; no delivery receipt exists | Inspect `/data/log/smqueue.log`, handset state, signal/paging; use test numbers/independent receipt checks |
| `GET /sms` empty / `session:null` | No cell start recognized since container recreation, or no messages yet | Start the cell (creates a new window) or check the current session; logs/bindings are not deleted |
| Chinese SMS text shows `null` | Unsupported DCS, malformed payload, surrogate/emoji or missing identity | Compare with [SMS-UNICODE.md](SMS-UNICODE.md); do not guess text from raw bytes |
| SMS/multipart appears as several records | Segments are intentionally not reassembled | Read segment metadata; this is observation behavior, not delivery confirmation |
| `GET /calls` empty | No active channels (normal while idle) | Place a test call or use `2600`/`2602`; `/calls` is current channels only |
| `GET /calls/history` `404` or `500` | CDR file missing or malformed / wrong column count | Check `/data/log/asterisk/cdr-csv/Master.csv`, Asterisk CDR modules and disks; restore from backup |
| No voice / audio problems | RF, channel allocation or SIP path; not proven by API | Run `2600` echo and `2602` tone, inspect processes, TCH/SIP logs; avoid tuning without evidence |

### Network and GPRS

| Symptom | Likely cause | Check and action |
|---|---|---|
| `PUT /network` returns `409` | Cell is running/transitioning | Stop the cell first; every explicit start also repairs the rule |
| `PUT /network` returns `503` | iptables unavailable or rule command failed | Check container privileges/network tools and logs; do not weaken host firewall |
| `rule_present:true` but no Internet | Rule presence is not forwarding or DNS reachability | Check `ipv4_forwarding`, GPRS/PDP IP, TUN/DNS reachability and handset HTTP separately |
| `persisted:false` after `PUT` | Rule lives in container namespace, runtime only | Expected; next explicit start restores it. Reapply after host firewall reset with cell stopped |
| GPRS disabled after upgrade | Existing native DB preserves previous settings | New volumes seed GPRS enabled; old volumes are intentionally preserved. Review native GPRS configuration and restart explicitly |
| Packet data slow/choppy or calls fail | RF/USB stability, channel allocation or timers | Collect `journalctl -k`, UHD logs and test with a single handset first; see [OPERATIONS.md](OPERATIONS.md), [GPRS-RECOVERY.md](GPRS-RECOVERY.md) |

### Timezone, volume and data

| Symptom | Likely cause | Check and action |
|---|---|---|
| Timestamps off by hours | `TZ` not set or container not recreated | Set IANA `TZ` in `.env`, recreate; CDR is stored UTC and displayed in project zone; never shift host clock |
| Timezone invalid / startup fails | Invalid IANA name in `TZ` or YAML | Fix to an installed IANA name such as `Asia/Shanghai` or `UTC` |
| Presets reverted/missing | Data volume not the expected one, or JSON v2 corrupted | Check `docker inspect` mount and `/data/presets.json`; restore backup. Deleting a preset is persistent |
| Data missing after Compose `down -v` | Volume was deleted | External `docker_gsm-data` is operator-owned; never use `down -v`. Restore SQLite/CDR backups only after verification |
| Container recreated but cell auto-started | Unexpected custom Compose override | Check Compose files and `restart`; default policy is `"no"`; stop cell and review overrides |

## 3. Logs, state and evidence

| Evidence | Location | Notes |
|---|---|---|
| Management/system log | `/data/log/system.log` | Go logs; correlate `request_id` |
| Captured native syslog | `/data/log/openbts-syslog.log` | From Go `/dev/log` collector |
| OpenBTS stdout / readiness | `/data/log/openbts.log` | Append and rotation; readiness from current output |
| SMS queue observations | `/data/log/smqueue.log` | Contains native SMS observations; handle privately |
| Asterisk CDR | `/data/log/asterisk/cdr-csv/Master.csv` | 18-column native CSV, UTC times |
| Kernel messages | `journalctl -k --since '-15 min'` | USB/FPGA/timeout clues; may need elevated read permission |
| Profile/presets | `/data/last_start.json`, `/data/presets.json` | `0600`, private configuration |
| Native DBs | `/data/state/OpenBTS/*.db`, `/data/state/asterisk/sqlite3.db` | Back up with SQLite `.backup` + `PRAGMA quick_check` |
| Dependency inventory | `/data` plus `/usr/local/bin`, container config | Use `docker inspect`/`docker exec` read-only |

Logs may contain private identifiers and message content. Inspect locally and
redact before sharing; never upload raw logs, captures or databases.

## 4. Safe recovery rules

1. Stop the cell before changing configuration, network rules, subscribers,
   SIM/authentication data or deployment files.
2. Preserve evidence first: logs, `GET /cell`, `GET /network`, container
   inspect output and timestamps.
3. Do not delete `/data` or the `docker_gsm-data` volume, do not run
   `docker system prune -a --volumes`, and do not kill native processes owned by
   another container or process.
4. Back up native databases with SQLite `.backup` and `PRAGMA quick_check` before
   any repair; restore only after verifying compatibility.
5. If UHD receive errors persist beyond the bounded recovery, stop the cell and
   check USB/FPGA ownership instead of repeatedly restarting RF.
6. Escalate with: version/revision, image ID/digest, Compose file and overrides,
   `GET /cell`/`GET /profile`/`GET /network` output, relevant redacted logs,
   timestamps, request IDs and what was already tried.

## 5. FAQ

**Does starting the container start the cell?**
No. Compose uses `restart: "no"`, and no cell starts automatically after boot,
container recreation or deployment. Start explicitly through the API/console.

**Does `ready=true` mean the cell is working?**
No. It only means five managed processes are alive. Verify RF, attach, SMS
receipt, voice and data separately.

**Why does `POST /sms` return `202` yet the phone shows nothing?**
`202 submitted` means OpenBTS CLI accepted the request; it is not a delivery
receipt. Check handset, smqueue log and signalling.

**Why is `persisted:false` returned by `/network`?**
The MASQUERADE rule lives in the container network namespace. Every explicit
cell start repairs it; container recreation needs a new start.

**Can I bind `101` or `2600` as a subscriber number?**
No. Service short codes and reserved emergency codes are rejected with `422`.
The lab has no real emergency calling.

**Why does `/sms` return empty after I restarted the container?**
The SMS view covers the latest known cell start. After management process
recreation before any start it returns `session:null`; raw logs/bindings remain.

**How do I change the token, timezone or DNS?**
Stop the cell, edit root `.env` on the server, then apply the gated deployment
flow without rebuilding when only configuration changed. DNS affecting existing
volumes must be changed in native configuration deliberately.

**Can I use the Web port without exposing 8082?**
Yes. The Web listener also serves the same `/api/v1` API with the same token
rules. Port isolation is not an authentication boundary.

**Why are connections empty even though phones are near the radio?**
`/connections` is a volatile registration observation, not an online scan.
Confirm SIM provisioning, network selection, RF state and sipauthserve logs.
