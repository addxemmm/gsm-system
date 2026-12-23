[English](OPERATIONS.md) | [简体中文](OPERATIONS.zh-CN.md)

# Operations and troubleshooting 2.1

This is a workflow, not a live health report. For dated deployment evidence see
[RELEASE-2.1.md](RELEASE-2.1.md); for exact payloads see [API.md](API.md).

## 1. Startup settings

| Setting | Meaning |
|---|---|
| `GSM_API_TOKEN=` | Empty disables Bearer auth; nonempty enables it |
| `TZ=Asia/Shanghai` | Default UTC+08:00; another installed IANA zone is supported |
| `GSM_BIND_ADDRESS` | Host address publishing TCP 8082, preferably the intended LAN interface |
| `GSM_BRIDGE_SUBNET` | Must not overlap LAN/VPN/LTE or handset GPRS pool |
| profile `network=eth0` | Container uplink, not the host NIC |

Keep real values in the ignored root `.env` and private Postman environment.
Do not commit tokens, SIM keys or actual subscriber data. Use the gated deployment
flow in [DEPLOY.md](DEPLOY.md) for environment changes; changing a Postman variable
does not change the server configuration. Timezone controls display, not the
kernel clock. CDR storage remains UTC and API display uses the project zone.

## 2. Daily sequence

1. Read `GET /health`, `GET /cell`, `GET /profile` and `GET /presets`.
   Do not judge service health from the container being Up.
2. Inspect `/network?iface=eth0`; each explicit start repairs missing NAT before
   radio launch. For stopped-state diagnostics, `PUT /network` with
   `{"iface":"eth0"}` remains available; repeat PUT returns `changed:false`.
   Inspect read-only `ipv4_forwarding` separately.
3. Choose one `POST /cell` form: `{"preset_id":"0"}`, a complete custom
   profile, or `{}` for an existing valid saved profile. Never mix forms.
   Preset CRUD saves configuration without starting RF.
4. Inspect `GET /cell` for `running/ready`, then reattach the test handsets.
   Compare `/connections` observations with persistent `/subscribers` bindings.
   Connection rows are not online devices.
5. Validate service in layers: 2600 → 2602 → peer calls; Chinese handset SMS
   in both directions → ASCII API submission; GPRS separately.
6. Use **`DELETE /api/v1/cell`** to stop. Verify `state=stopped` and all native
   process flags false before network/configuration changes or deployment.

## 3. Status is not delivery

| Evidence | Proves | Does not prove |
|---|---|---|
| `/health` HTTP 200, `ok:true` | Management handler responded | Radio or handset health |
| `/cell state=stopped` | Native cell services stopped | Container failure |
| `/cell state=running, ready=true` | Five managed processes alive | Call quality, SMS receipt, Internet |
| `/cell state=degraded` | Incomplete native service set | A unique root cause |
| Docker `healthy` | State-aware management probe passed | Sustained radio stability |
| SMS HTTP 202 | OpenBTS CLI accepted submission | Delivery receipt |
| `/connections ip:null` | No packet-data IP observed | SMS failure or proven NAT fault |

Postman contract tests can pass on a well-formed degraded snapshot. Always read
the state and warning; a green schema test is not a deployment health gate.
See [Postman README](../postman/README.md).

## 4. SMS records, identity and latency

- **Chinese:** new native observations support BMP UCS-2 Chinese; API outbound
  remains safe ASCII, at most 159 bytes. See [SMS-UNICODE.md](SMS-UNICODE.md) for
  unsupported DCS, malformed data, emoji/surrogate and multipart limitations.
  Receive-side Chinese support does not mean the API can send Chinese.
- **Scope:** `scope=current_start` selects observations in the current known cell
  start window. Stop freezes it; a new accepted start resets it; manager recreation
  starts with `session:null`. Parameter rejection or duplicate-start 409 does not
  erase the window. Raw historical logs remain, and old queued messages processed
  now may appear as current observations.
- **Null identities:** service code 101/411/2600/2602 has no handset IMSI. Missing
  identities are filled only from a unique, consistent current binding; provenance
  distinguishes observed values from query-time lookup. Unknown stays null.
- **Deduplication:** identity/qtag within a process generation merges repeated
  observations. Different messages with identical text remain separate records.
  Multipart segments are not joined.
- **Delay:** fast 101 replies do not prove another handset's paging works. Pinned
  smqueue can wait 15 seconds for acknowledgement then 60 seconds before retry,
  while some lookup errors wait 300 seconds. These are possible amplification
  paths, not a measured explanation for every slow SMS. Do not merely change the
  read-but-unused `SIP.Timeout.MessageResend` setting and claim improvement.

For a reproducible test, use two private test devices named A/B in the report,
distinct short text per attempt, one message at a time. Record send/receive times,
API request_id and current session ID. Compare A→B, B→A and API→A/B separately.
Record missing receipts explicitly; observation presence is not a receipt. Share
redacted metadata, not actual IMSIs, SIM keys or private message bodies.

## 5. Calls and test numbers

| Order | Test | Expected |
|---|---|---|
| 1 | 2600 | Echo, max 60 seconds, # exits |
| 2 | 2602 | Test tone, max 30 seconds |
| 3 | A→B and B→A | Ringing, correct bound caller number, two-way audio |
| 4 | `/calls/history` | Actual CDR disposition and timing |

The service numbers are built in and reserved, not subscriber bindings. If both
diagnostics fail, inspect native process state, TCH assignment and SIP outcomes
before blaming peer-number routing. A SIP cause 3/no-route problem differs from
observed SIP 502/cause 27, L2 errors or a channel still awaiting release. For
caller-number issues compare the current binding with CDR and Asterisk routing;
do not substitute an arbitrary caller ID.
See [VOICE-DIAGNOSTICS.md](VOICE-DIAGNOSTICS.md).

### Packet data is a separate path

Check in order: GPRS enabled and handset data/roaming settings → SGSN/PDP
activation and observed handset IP → packet traffic through the container TUN
and forwarding/NAT → reachable upstream DNS → handset HTTP/HTTPS. An allocated
IP or `rule_present:true` alone is insufficient. New volumes seed GPRS enabled;
recreation preserves existing database settings, including explicit disablement.
Do not tune GPRS channel allocation solely from an SMS/voice delay report.
See [SIM.md](SIM.md).

## 6. Degraded and evidence collection

Run the following **read-only** checks on the SDR server, not the development
machine. Read logs before replacing a container. Log output may contain private
identifiers and SMS content; inspect locally and redact before sharing.

```bash
date -Is
docker inspect --format '{{.Config.Image}} {{.Image}} {{.State.Status}} {{.State.Health.Status}}' gsmsystem-uhd4
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --version
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --healthcheck
docker exec gsmsystem-uhd4 date -Is
docker logs --tail 150 gsmsystem-uhd4
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts-syslog.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/smqueue.log
journalctl -k --since '-15 min' --no-pager
```

`--healthcheck` deliberately exits nonzero for degraded/transitioning states;
continue collecting the other evidence. Kernel logs may require the server's
normal elevated log-reading permission. Do not run a competing UHD device scan
while the transceiver owns the radio.

Look for `Receive recovered after`, `Receive timeout persisted`, or
`Discontinuous receive after timeout`. The patch tolerates only bounded transient
waits with continuous samples. Real sample loss or persistent USB/FPGA trouble
still stops service; helper processes may remain, resulting in degraded.
Do not repeatedly restart RF to hide this state. After inspection, explicitly
stop the cell and verify stopped before an operator-chosen new start.
See [UHD-RX-RECOVERY.md](UHD-RX-RECOVERY.md).

## 7. Release and cleanup checklist

- Runtime tag stays `gsm-system:2.1`; implementation identity comes from OCI and
  binary revision. A newer documentation commit does not mean an older runtime
  implementation was accidentally deployed.
- Follow [DEPLOY.md](DEPLOY.md), run all four isolated image suites for code/image
  changes, then verify the new container before cleanup.
- Cleanup removes obsolete GSM runtime objects and unused build cache, not LTE,
  business volumes, bindings or SMS/CDR history. Go/Ubuntu build bases may remain.
  There is no retained rollback container/image.
- Documentation/Postman-only changes require offline checks and commit/push,
  not a rebuild, RF restart or a new runtime revision marker.

```bash
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker images --format '{{.Repository}}:{{.Tag}} {{.ID}}'
docker volume ls
docker system df
```

These inventory commands delete nothing. Avoid broad `docker system prune` or
volume pruning; use the release script's scoped cleanup after successful gates.
