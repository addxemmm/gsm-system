# Troubleshooting and FAQ / 故障排查与常见问题 — gsm-system 2.1

Start with read-only evidence collection; never replace containers or delete
volumes to "reset" a fault. Run host/Docker commands on the SDR server only.
先做只读取证；不要用删卷或反复重建掩盖故障。涉及宿主机的命令仅在 SDR 服务器执行。

## 1. First-response checklist / 第一步检查

```bash
# Host / 宿主机
date -Is
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker inspect --format '{{.Config.Image}} {{.Image}} {{.State.Status}} {{.State.Health.Status}}' gsmsystem-uhd4
docker logs --tail 150 gsmsystem-uhd4

# In-container read-only checks / 容器内只读检查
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
降级/切换态探针返回非零属预期，继续取证，不要自动反复重启。

API-side checks (add the token header when configured):

```bash
BASE=http://127.0.0.1:18082/api/v1
curl -i -sS "$BASE/health"
curl -i -sS "$BASE/cell"
curl -i -sS "$BASE/profile"
curl -i -sS "$BASE/network?iface=eth0"
```

## 2. Symptom → check → action / 现象、检查与处理

### Access and authentication / 访问与鉴权

| Symptom / 现象 | Likely cause / 可能原因 | Check and action / 检查与处理 |
|---|---|---|
| Web `18082` unreachable | Container stopped, port not published or wrong host address | `docker ps -a`; check `GSM_BIND_ADDRESS`, `GSM_WEB_PORT` in `.env`; confirm host firewall; after reboot `docker start gsmsystem-uhd4` / 检查容器、端口映射与防火墙 |
| API `8082` connection refused | Standalone API not exposed | Set `GSM_EXPOSE_API=true` in root `.env` and run the deploy script with `--skip-build`, or merge `docker-compose.api.yml` directly; Web-origin `/api/v1` is always available on 18082 / 独立 API 需显式开放 |
| `401` / `40101` | Token required and missing/wrong | Send `Authorization: Bearer TOKEN` matching `GSM_API_TOKEN`; in the console use `配置访问令牌`; an empty server token disables auth / 核对令牌或服务端配置 |
| Auth behavior changed unexpectedly | Container not recreated after `.env` edit | Recreate through the deploy flow with the cell stopped and the matching `.release-revision`; no hot reload / 修改后需经部署门禁重建 |
| Browser requests blocked by origin | TLS proxy or different origin than configured | Use same-origin LAN access or set exact `GSM_WEB_PUBLIC_ORIGIN`; do not use arbitrary forwarded headers / 核对同源与 public origin |
| Old URLs return `404` | 2.1 removed root routes such as `/start`, `/stop`, `/ueinfo`, `/sendsms`, `/iptables` | Use `/api/v1/*` documented in [API.md](API.md); removed methods return `405` / 旧根路径已移除 |
| `405` with `Allow` header | Method not supported for this resource | Inspect `Allow`; e.g. `POST /subscribers` is retired; use existing subscriber/number endpoints / 按 Allow 与 API 文档调整方法 |

### Cell lifecycle / 小区启停

| Symptom / 现象 | Likely cause / 可能原因 | Check and action / 检查与处理 |
|---|---|---|
| `POST /cell` returns `409` | Cell running or transitioning, or another start in progress | `GET /cell`; wait for transition to finish or `DELETE /cell` then retry explicitly / 等待或先停止再重试 |
| `POST /cell` returns `422` | Missing/mixed fields or out-of-range values | Inspect `data.errors`; custom start needs all nine fields; `arfcns="1"`; band/c0/lac/ci/mcc/mnc rules in [RULES.md](RULES.md) / 检查字段错误 |
| `POST /cell` returns `404` | Preset ID not found | `GET /presets` or the console Presets page; a preset must exist before use / 确认预设存在 |
| `POST /cell` returns `503` | SDR unavailable, native dependency missing or NAT setup failed | Check `lsusb`, UHD device ownership, stopped-state NAT, and container logs; do not probe SDR while the transceiver owns it / 检查硬件、NAT 与依赖 |
| `POST /cell` with `{}` returns `422` | No complete valid saved profile | Start once with a complete profile or preset; subsequent `{}` reuse then works / 首次需完整参数或预设 |
| Start hangs then fails | UHD receive timeout or native startup failure | Inspect `openbts.log` for `Receive timeout`, recovery messages or process errors; see [UHD-RX-RECOVERY.md](UHD-RX-RECOVERY.md) / 查看 UHD 与原生启动日志 |
| `cell.state=degraded` | Only some of the five managed processes are alive | Compare process flags in `/cell`; inspect the corresponding native log; stop the cell explicitly before any recovery / 检查各进程标志与日志 |
| Container restarts do not start cell | Intentional `restart: "no"` and explicit start policy | Start the cell via API/console after starting the container / 容器与小区均需显式启动 |

### Subscribers, SMS and calls / 签约、短信与通话

| Symptom / 现象 | Likely cause / 可能原因 | Check and action / 检查与处理 |
|---|---|---|
| `GET /subscribers` returns `404` | Asterisk registry DB missing/unreadable | Check `/data/state/asterisk/sqlite3.db` and Asterisk logs; verify volume is mounted / 检查签约库与挂载 |
| `GET /subscribers` returns `409` | Duplicate/inconsistent native rows | Inspect the registry privately, restore from backup before editing; never hand-edit while the cell runs / 备份后再修复原生库 |
| `PUT .../number` returns `409` | Number already bound elsewhere or conflict | Choose a unique test number; check `/subscribers` / 选择唯一测试号码 |
| `PUT .../number` returns `422` | Invalid IMSI/number or reserved code | 15-digit IMSI; reject `101`,`411`,`111`,`112`,`911`,`2600`,`2602` / 检查格式与服务短码 |
| `connections` empty | No registration observed yet, wrong SIM/PLMN or rejected attempts | Confirm test SIM is provisioned, manual network selection, compare with `subscribers`; empty rows are not proof of a software crash / 核对测试卡与选网 |
| `connections` shows `auth:0` or `reject_code:4` | Authentication/registration not successful | Compare native `SIP_BUDDIES`/`DIALDATA` and sipauthserve logs; `reject_code:4` alone does not prove Ki mismatch / 查看原生注册与鉴权日志 |
| `connections` shows `ip:null` | No handset data IP observed | Check GPRS/PDP state separately; SMS does not need this IP. Don't treat as SMS or NAT failure / 数据 IP 需 GPRS/PDP 就绪 |
| `POST /sms` returns `422` | Unsupported text or field error | Only safe ASCII from GSM default basic alphabet, ≤159 bytes; no Chinese/UCS-2/quotes/backticks / 仅安全 ASCII |
| SMS submitted (`202`) but not received | Upstream accepted submission; no delivery receipt exists | Inspect `/data/log/smqueue.log`, handset state, signal/paging; use test numbers/independent receipt checks / 提交不代表送达 |
| `GET /sms` empty / `session:null` | No cell start recognized since container recreation, or no messages yet | Start the cell (creates a new window) or check the current session; logs/bindings are not deleted / 启动小区创建新的观察窗口 |
| Chinese SMS text shows `null` | Unsupported DCS, malformed payload, surrogate/emoji or missing identity | Compare with [SMS-UNICODE.md](SMS-UNICODE.md); do not guess text from raw bytes / 不支持编码或数据保持空 |
| SMS/multipart appears as several records | Segments are intentionally not reassembled | Read segment metadata; this is observation behavior, not delivery confirmation / 长短信按片段记录 |
| `GET /calls` empty | No active channels (normal while idle) | Place a test call or use `2600`/`2602`; `/calls` is current channels only / 空闲时为空属正常 |
| `GET /calls/history` `404` or `500` | CDR file missing or malformed / wrong column count | Check `/data/log/asterisk/cdr-csv/Master.csv`, Asterisk CDR modules and disks; restore from backup / 检查话单文件与模块 |
| No voice / audio problems | RF, channel allocation or SIP path; not proven by API | Run `2600` echo and `2602` tone, inspect processes, TCH/SIP logs; avoid tuning without evidence / 先做测试短码并按层排查 |

### Network and GPRS / 网络与数据业务

| Symptom / 现象 | Likely cause / 可能原因 | Check and action / 检查与处理 |
|---|---|---|
| `PUT /network` returns `409` | Cell is running/transitioning | Stop the cell first; every explicit start also repairs the rule / 先停止小区 |
| `PUT /network` returns `503` | iptables unavailable or rule command failed | Check container privileges/network tools and logs; do not weaken host firewall / 检查容器与日志 |
| `rule_present:true` but no Internet | Rule presence is not forwarding or DNS reachability | Check `ipv4_forwarding`, GPRS/PDP IP, TUN/DNS reachability and handset HTTP separately / 分层检查转发、DNS 与手机 |
| `persisted:false` after `PUT` | Rule lives in container namespace, runtime only | Expected; next explicit start restores it. Reapply after host firewall reset with cell stopped / 运行态规则属预期 |
| GPRS disabled after upgrade | Existing native DB preserves previous settings | New volumes seed GPRS enabled; old volumes are intentionally preserved. Review native GPRS configuration and restart explicitly / 旧卷不会被新默认覆盖 |
| Packet data slow/choppy or calls fail | RF/USB stability, channel allocation or timers | Collect `journalctl -k`, UHD logs and test with a single handset first; see [OPERATIONS.md](OPERATIONS.md), [GPRS-RECOVERY.md](GPRS-RECOVERY.md) / 先收集证据 |

### Timezone, volume and data / 时区、卷与数据

| Symptom / 现象 | Likely cause / 可能原因 | Check and action / 检查与处理 |
|---|---|---|
| Timestamps off by hours | `TZ` not set or container not recreated | Set IANA `TZ` in `.env`, recreate; CDR is stored UTC and displayed in project zone; never shift host clock / 核对 TZ 与重建 |
| Timezone invalid / startup fails | Invalid IANA name in `TZ` or YAML | Fix to an installed IANA name such as `Asia/Shanghai` or `UTC` / 使用已安装 IANA 时区 |
| Presets reverted/missing | Data volume not the expected one, or JSON v2 corrupted | Check `docker inspect` mount and `/data/presets.json`; restore backup. Deleting a preset is persistent / 检查卷与预设文件 |
| Data missing after Compose `down -v` | Volume was deleted | External `docker_gsm-data` is operator-owned; never use `down -v`. Restore SQLite/CDR backups only after verification / 禁止 `down -v` |
| Container recreated but cell auto-started | Unexpected custom Compose override | Check Compose files and `restart`; default policy is `"no"`; stop cell and review overrides / 检查 override 与 restart |

## 3. Logs, state and evidence / 日志、状态与证据

| Evidence / 证据 | Location / 位置 | Notes / 说明 |
|---|---|---|
| Management/system log | `/data/log/system.log` | Go logs; correlate `request_id` / 用请求 ID 关联 |
| Captured native syslog | `/data/log/openbts-syslog.log` | From Go `/dev/log` collector / 原生 syslog 采集 |
| OpenBTS stdout / readiness | `/data/log/openbts.log` | Append and rotation; readiness from current output / 当前进程输出 |
| SMS queue observations | `/data/log/smqueue.log` | Contains native SMS observations; handle privately / 含敏感观察，私下保存 |
| Asterisk CDR | `/data/log/asterisk/cdr-csv/Master.csv` | 18-column native CSV, UTC times / 原生 18 列，UTC |
| Kernel messages | `journalctl -k --since '-15 min'` | USB/FPGA/timeout clues; may need elevated read permission / 可能需要普通读取权限 |
| Profile/presets | `/data/last_start.json`, `/data/presets.json` | `0600`, private configuration / 私有配置 |
| Native DBs | `/data/state/OpenBTS/*.db`, `/data/state/asterisk/sqlite3.db` | Back up with SQLite `.backup` + `PRAGMA quick_check` / 在线备份 |
| Dependency inventory | `/data` plus `/usr/local/bin`, container config | Use `docker inspect`/`docker exec` read-only / 只读核查 |

Logs may contain private identifiers and message content. Inspect locally and
redact before sharing; never upload raw logs, captures or databases.
日志可能含敏感身份与正文，分享前脱敏，禁止上传原始日志、抓包或数据库。

## 4. Safe recovery rules / 安全恢复规则

1. Stop the cell before changing configuration, network rules, subscribers,
   SIM/authentication data or deployment files.
   变更配置、网络、签约、鉴权数据或部署前先停止小区。
2. Preserve evidence first: logs, `GET /cell`, `GET /network`, container
   inspect output and timestamps. 先保留证据。
3. Do not delete `/data` or the `docker_gsm-data` volume, do not run
   `docker system prune -a --volumes`, and do not kill native processes owned by
   another container or process. 不得删卷、全局清理或误杀其它进程。
4. Back up native databases with SQLite `.backup` and `PRAGMA quick_check` before
   any repair; restore only after verifying compatibility. 修复前备份并校验。
5. If UHD receive errors persist beyond the bounded recovery, stop the cell and
   check USB/FPGA ownership instead of repeatedly restarting RF.
   UHD 持续丢样时停止小区并检查硬件归属，不反复重启。
6. Escalate with: version/revision, image ID/digest, Compose file and overrides,
   `GET /cell`/`GET /profile`/`GET /network` output, relevant redacted logs,
   timestamps, request IDs and what was already tried.
   上报时附版本、镜像、编排、状态输出、脱敏日志、请求 ID 与已做操作。

## 5. FAQ / 常见问题

**Does starting the container start the cell? / 启动容器会启动小区吗？**
No. Compose uses `restart: "no"`, and no cell starts automatically after boot,
container recreation or deployment. Start explicitly through the API/console.
不会；容器与小区都必须显式启动。

**Does `ready=true` mean the cell is working? / `ready=true` 是否表示小区正常？**
No. It only means five managed processes are alive. Verify RF, attach, SMS
receipt, voice and data separately. 不代表射频或真机业务通过。

**Why does `POST /sms` return `202` yet the phone shows nothing? / 为什么提交成功却没收到？**
`202 submitted` means OpenBTS CLI accepted the request; it is not a delivery
receipt. Check handset, smqueue log and signalling. `202` 仅表示已提交。

**Why is `persisted:false` returned by `/network`? / 为什么网络规则显示 persisted:false？**
The MASQUERADE rule lives in the container network namespace. Every explicit
cell start repairs it; container recreation needs a new start. 规则是运行态。

**Can I bind `101` or `2600` as a subscriber number? / 可以绑定服务短码吗？**
No. Service short codes and reserved emergency codes are rejected with `422`.
The lab has no real emergency calling. 禁止绑定服务短码。

**Why does `/sms` return empty after I restarted the container? / 重建容器后为什么短信为空？**
The SMS view covers the latest known cell start. After management process
recreation before any start it returns `session:null`; raw logs/bindings remain.
启动小区后会建立新的观察窗口，历史日志不删除。

**How do I change the token, timezone or DNS? / 如何修改令牌、时区或 DNS？**
Stop the cell, edit root `.env` on the server, then apply the gated deployment
flow without rebuilding when only configuration changed. DNS affecting existing
volumes must be changed in native configuration deliberately. 停止后改配置再经
部署门禁应用，不支持热更新。

**Can I use the Web port without exposing 8082? / 不开放 8082 还能用 API 吗？**
Yes. The Web listener also serves the same `/api/v1` API with the same token
rules. Port isolation is not an authentication boundary. 可以，同源 API 始终可用。

**Why are connections empty even though phones are near the radio? / 为什么连接列表为空？**
`/connections` is a volatile registration observation, not an online scan.
Confirm SIM provisioning, network selection, RF state and sipauthserve logs.
连接列表是注册观察，不是在线扫描。
