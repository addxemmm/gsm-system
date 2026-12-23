# Operator's guide / 使用说明 — gsm-system 2.1

This guide walks through everyday use of the Web console and the `/api/v1` API:
inspection, starting and stopping a cell, presets, subscribers, SMS, calls,
network NAT and shutdown. Exact field schemas live in [API.md](API.md); safety
boundaries live in [RULES.md](RULES.md) and [SDR.md](SDR.md).
本手册说明 Web 控制台与 `/api/v1` 接口的日常使用：状态检查、小区启停、预设、签约、
短信、通话、网络 NAT 与关机流程。完整字段以 [API.md](API.md) 为准，安全边界见
[RULES.md](RULES.md) 与 [SDR.md](SDR.md)。

> **Before any RF operation / 射频操作前：** confirm local spectrum authorization,
> the correct antenna and band, a physical RF kill path and effective physical
> shielding. Use only dedicated test SIMs and terminals. Never leave a
> transmitting cell unattended. 确认频谱许可、天线与频段、硬件断射频手段及有效屏蔽；
> 仅使用独立测试 SIM 与终端，发射中的小区不得无人值守。

## 1. Before you begin / 开始前

| Item / 项目 | What you need / 需要确认 |
|---|---|
| Server / 服务器 | Ubuntu 22.04 SDR host reachable as `HOST`; Docker and Compose v2 available without interactive sudo / 可访问的 Ubuntu 22.04 SDR 服务器 |
| Hardware / 硬件 | USB3 B210 (genuine or compatible board with matching FPGA), antennas on TX/RX and RX2, dedicated test SIMs already provisioned in native databases / USB3 硬件、天线与已制卡测试 SIM |
| Deployment / 部署 | `gsmsystem-uhd4` container created by [DEPLOY.md](DEPLOY.md); external volume `docker_gsm-data` mounted at `/data` / 已按部署文档创建容器与外部卷 |
| Ports / 端口 | Web + same-origin API `http://HOST:18082`; standalone API `http://HOST:8082` only if `GSM_EXPOSE_API=true` / 默认仅 Web 18082 |
| Language / 语言 | Console supports Chinese/English; API fields and errors are stable English keys / 页面可切换中英文，API 字段与错误键保持稳定 |

### Authentication / 鉴权

- `GSM_API_TOKEN=` empty (default) disables Bearer authentication on both
  entries. Anyone who can reach the Web port can operate the API, so restrict
  access to a trusted LAN.
  `GSM_API_TOKEN=` 留空时免鉴权，能访问 Web 端口的客户端即可操作 API，仅限可信局域网。
- A non-empty value enables `Authorization: Bearer TOKEN` on Web same-origin API
  and standalone API. Tokens are never printed by the server; the console keeps
  a token only in current page memory and asks again after reload.
  非空令牌在两个入口都启用 Bearer 鉴权；控制台只在页面内存保存令牌，刷新后重新输入。
- Change tokens in the root `.env` on the server, then apply the gated deploy
  flow (`./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live --skip-build`)
  with the cell stopped. There is no hot reload.
  修改令牌须停止小区后经部署门禁重建容器，不支持热更新。

```bash
BASE=http://HOST:18082/api/v1
AUTH=()                       # anonymous / 免鉴权
# AUTH=(-H "Authorization: Bearer TOKEN")   # with token / 启用令牌
```

## 2. Web console tour / 控制台导览

Open `http://HOST:18082`. The console is embedded in the Go binary and calls the
same-origin `/api/v1`; it needs no external CDN or Node runtime.
打开 `http://HOST:18082`；控制台内嵌于 Go 二进制并通过同源 `/api/v1` 工作。

| Page / 页面 | What it shows / 用途 |
|---|---|
| Dashboard / 仪表盘 | Control-plane health, cell state, SMS service readiness, voice/Asterisk readiness, five-process topology, version/revision / 健康、小区状态、短信与语音就绪、进程拓扑与版本 |
| Cell control / 小区控制 | Live process/state view; start from preset, start with complete custom parameters, reuse saved profile; stop cell; read/patch allowlisted native config / 按预设/自定义/存档启动、停止小区、查看与修改指定原生配置 |
| Presets / 配置预设 | List, create, edit and delete editable cell profiles (`id`, `name`, optional `description`, complete `params`) / 预设增删改 |
| Connections & subscribers / 连接与签约 | Volatile connection observations plus persistent subscriber registry and number bind/unbind / 易失连接观察、持久签约与号码绑定/解绑 |
| SMS / 短信 | Send safe-ASCII SMS and browse received observations for the current cell-start window / 发送 ASCII 短信与查看本轮接收观察 |
| Calls / 通话 | Active Asterisk channels and real CSV CDR history / 活动通道与真实话单 |
| Network / 网络 | Inspect NAT rule and IPv4 forwarding; apply the managed rule while stopped / 查询 NAT/转发，停止态应用规则 |
| Help / 帮助 | Field guide, APN settings, short codes (`2600`/`2602`), token configuration / 字段说明、APN、测试短码与令牌配置 |

Header controls: language switch (中/EN), theme, refresh, manual token entry
(`配置访问令牌`), and status indicator. Polling refreshes data but never starts
RF or submits mutations. 页头提供语言切换、主题、刷新与令牌配置；轮询只读，不会
启动射频或自动提交写操作。

## 3. Inspect first / 先检查现状

Run these read-only requests (or use the dashboard):

```bash
curl -fsS "${AUTH[@]}" "$BASE/health"; echo
curl -fsS "${AUTH[@]}" "$BASE/cell"; echo
curl -fsS "${AUTH[@]}" "$BASE/profile"; echo
curl -fsS "${AUTH[@]}" "$BASE/presets"; echo
curl -fsS "${AUTH[@]}" "$BASE/network?iface=eth0"; echo
```

Interpretation / 解读：

- `health.data.ok=true` means the management handler responded. Inspect the
  nested `cell` object (`state`, `ready`, `sms_ready`, `voice_ready`).
  健康接口只表示管理面响应；继续查看内嵌小区状态。
- `cell.state` is `stopped`, `transitioning`, `degraded` or `running`.
  `ready=true` means all five managed processes (OpenBTS, transceiver,
  sipauthserve, smqueue, Asterisk) are alive — not RF or handset acceptance.
  `ready` 只表示五个托管进程存活，不代表射频或真机验收。
- `profile.has_profile` tells whether `{}` reuse is available; presets `"0"`–`"4"`
  exist on a fresh volume. 存档决定能否 `{}` 复用；新卷包含 `"0"`–`"4"` 预设。

## 4. Start a cell / 启动小区

Only one start form may be used per request. A cell must be stopped; a running
or transitioning cell returns `409`. A start can take up to about 90 seconds.
每个请求只能使用一种启动形式；运行或切换中返回 `409`，启动最长约 90 秒。

### 4.1 Start from a stored preset / 按预设启动

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' \
  -d '{"preset_id":"0"}'
```

`preset_id` must exist in `/data/presets.json`; a missing ID returns `404`.
Presets are editable, so check the selected band/channel in the Presets page or
`GET /presets/{id}` before transmitting.
预设 ID 必须存在（不存在返回 `404`）；预设可编辑，发射前核对频段/信道。

### 4.2 Start with custom parameters / 自定义启动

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
default Compose bridge), not the host NIC. 九个字段必须完整提交；`network`
指向容器内网卡，默认 Compose bridge 为 `eth0`。

### 4.3 Reuse the saved profile / 复用存档

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

`{}` works only when a complete, valid `/data/last_start.json` exists. It does
not fill missing fields from a preset and does not accept partial overrides.
`{}` 仅在已保存完整有效配置时成功，不补齐缺失字段，也不支持局部覆盖。

### 4.4 After starting / 启动后

Poll `GET /cell` and confirm `state=running`, `ready=true`; check `sms_ready`
(SMS services) and `voice_ready` (voice services) separately. Every explicit
start checks and repairs the managed NAT rule before native services launch; a
rule failure returns `503` before RF is started. 启动后轮询状态；显式启动会先补齐
NAT，规则失败返回 `503` 且不拉起射频。

### 4.5 Postman and Web console / 控制台与 Postman

- In the console, open **小区控制**, review the live state, choose a preset,
  a complete custom profile or the saved profile, confirm in the dialog, and
  watch the operation result.
  控制台进入小区控制，查看实时状态，按需选择预设、自定义或存档，确认后观察结果。
- In Postman, re-import the current collection and example environment, set
  `baseUrl`, choose exactly **one** request under **Cell start / 小区启动（二选一）**
  and press **Send**. Never run the full collection; see
  [postman/README.md](../postman/README.md).
  Postman 需重新导入集合并只发送启动二选一中的一个请求；不要全量运行。

## 5. Presets and configuration / 预设与配置

### 5.1 Manage presets / 管理预设

```bash
# Create / 创建
curl -fsS -X POST "${AUTH[@]}" "$BASE/presets" \
  -H 'Content-Type: application/json' \
  -d '{"id":"lab-900","name":"Lab 900","description":"Indoor fixture",
       "params":{"arfcns":"1","c0":"55","band":"900","mcc":"001","mnc":"01",
                 "lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
# Replace / 替换（路径 ID 不可变，params 仍须完整）
curl -fsS -X PUT "${AUTH[@]}" "$BASE/presets/lab-900" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Lab 900 v2","params":{"arfcns":"1","c0":"55","band":"900",
       "mcc":"001","mnc":"01","lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
# Delete / 删除
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/presets/lab-900"
```

- IDs match `^[a-z0-9][a-z0-9_-]{0,63}$`; `id`, `name` and complete `params` are
  required on create. `description` is optional and defaults to an empty string.
  ID 需匹配规则；创建时必须提供 `id`、`name` 与完整 `params`。
- Preset CRUD only writes `/data/presets.json`. It never starts, stops,
  reconfigures or deletes a running cell's profile. Deleting a preset in use
  leaves the current cell and saved profile untouched.
  预设增删改只修改预设文件，不影响运行中小区与上次存档。
- The five defaults (`"0"`–`"4"`) are editable and are not regenerated after
  deletion once v2 storage exists. Keep or replace them deliberately.
  五套默认预设可编辑且删除后不会重新生成。

### 5.2 Read and patch native configuration / 读取与修改原生配置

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
仅上述八个键可在停止态修改；其余键通过本 API 只读。

## 6. Connections and subscribers / 连接与签约

`GET /connections` is a volatile view derived from native TMSI/SGSN observations
and live CLI queries. `GET /subscribers` is the persistent Asterisk registry
provisioned externally. They are different sources and are not interchangeable.
`/connections` 来自易失原生观察，`/subscribers` 是外部制卡后的持久签约，二者不可互换。

```bash
curl -fsS "${AUTH[@]}" "$BASE/connections"; echo
curl -fsS "${AUTH[@]}" "$BASE/subscribers"; echo
curl -fsS "${AUTH[@]}" "$BASE/subscribers/001010123456789"; echo

# Bind / replace / 绑定或替换号码
curl -fsS -X PUT "${AUTH[@]}" "$BASE/subscribers/001010123456789/number" \
  -H 'Content-Type: application/json' -d '{"number":"10000"}'
# Unbind / 解绑（不删除签约、不写 SIM）
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/subscribers/001010123456789/number"
```

- `connections` may be empty, contain rejected registration attempts, and show
  `ip:null`. It is not an admitted or online list. `auth:0` means authentication
  has not succeeded; `reject_code:4` alone does not diagnose a Ki mismatch.
  `ip:null` does not prove NAT failure: handset packet-data addresses appear
  only after GPRS is enabled and PDP/SGSN setup succeeds, while SMS uses
  signalling and does not need that address.
  连接行仅表示观察或失败尝试；`ip:null` 不证明 NAT 故障。
- `PUT`/`DELETE` are transactional on the persistent registry. The response
  reports `tmsi_projection` (`updated|not_present|unavailable|failed`) separately;
  a projection failure does not roll back the authoritative binding.
  号码绑定以持久库事务为准，TMSI 投影结果单独报告。
- Reserved codes `101`, `411` (SMS services), `111` (local voicemail), `112`,
  `911` (reserved emergency) and `2600`, `2602` (voice diagnostics) cannot be
  bound. The lab has no PSTN and no real emergency-calling guarantee.
  服务短码与保留码不可绑定；实验环境不具备真实紧急呼叫能力。
- Provisioning happens outside the API. SIM identity update requires a stopped
  cell for consistency with native databases; always back up first.
  测试卡在外部写入，修改签约数据前应停止小区并备份。

## 7. SMS / 短信

Two different paths share the SMS resource: API submission (`POST /sms`) and
native receive observations (`GET /sms`). API 提交与原生接收观察是两条不同路径。

### 7.1 Submit an SMS / 提交短信

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/sms" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456789","sender":"10000","text":"hello"}'
# HTTP 202 -> {"status":"submitted","imsi":"..."}
```

- `text` is limited to the safe ASCII intersection of the GSM default basic
  alphabet, at most 159 bytes. UCS-2/Chinese, GSM extension-table characters,
  single/double quotes and backticks are rejected with `422`.
  仅支持 GSM 默认基本表的安全 ASCII 交集，最多 159 字节；中文、扩展表、引号与
  反引号会被拒绝。
- HTTP `202 submitted` means the upstream OpenBTS CLI accepted submission. It is
  not a delivery receipt. Confirm receipt independently on the handset.
  `202` 仅表示上游 CLI 接受提交，不是送达回执。
- A cell whose SMS service is not ready returns `412`; upstream CLI failure
  returns `500`.

### 7.2 View received observations / 查看接收记录

```bash
curl -fsS "${AUTH[@]}" "$BASE/sms?limit=50&offset=0"; echo
```

- Results cover only the current known cell-start window (`scope=current_start`).
  Stopping freezes the window; the next accepted start creates a new one.
  Management-process recreation before a start returns empty `sms:[]` and
  `session:null` without deleting logs or bindings.
  仅覆盖本次已知启动窗口；停止后冻结，下次接受启动新建；管理进程重建后尚未启动时
  返回空观察，不删除日志。
- Patched smqueue can decode BMP UCS-2 (`DCS 0x08`/`0x18..0x1b`) to UTF-8
  Chinese text in observations. Unsupported DCS, malformed payloads and
  surrogate code units leave `text:null`; multipart SMS segments remain separate
  records and are not reassembled.
  补丁后的原生日志可将常见 UCS-2 中文解码为 UTF-8；不支持或异常数据保持 `null`，
  长短信不重组。
- Observed identities are taken from records; missing identities are filled only
  from a unique, consistent current subscriber binding, and
  `identity_resolution` reports provenance (`log_observation`,
  `current_subscriber_binding`, `unknown`). Service short codes such as `101`
  do not invent a subscriber identity.
  身份缺失仅在当前签约库存在唯一一致映射时补全，并标注来源。

## 8. Calls and test numbers / 通话与测试号码

| Step / 步骤 | Action / 操作 | Expected / 说明 |
|---|---|---|
| 1 | Dial `2600` from a handset / 手机拨 `2600` | Echo test, max 60 s, `#` exits / 回声测试 |
| 2 | Dial `2602` / 拨 `2602` | Test tone, max 30 s / 测试音 |
| 3 | Call between two bound test handsets / 两部已绑定测试手机互拨 | Ringing, bound caller number, two-way audio / 振铃、主叫号码与双向语音 |
| 4 | Inspect `GET /calls/history` / 查询话单 | Real Asterisk CDR with disposition and timing / 真实话单 |

```bash
curl -fsS "${AUTH[@]}" "$BASE/calls"; echo
curl -fsS "${AUTH[@]}" "$BASE/calls/history?limit=50&offset=0"; echo
```

- `GET /calls` returns currently active Asterisk channels; its `count` is the
  number of returned channels, not lifetime calls.
  `/calls` 仅返回当前活动通道。
- `GET /calls/history` parses `/data/log/asterisk/cdr-csv/Master.csv`. Native CDR
  timestamps are stored in UTC and converted to the startup `TZ` timezone on
  output; no synthetic calls are generated. Missing CDR returns `404`.
  话单以 UTC 存储、按启动时区展示，不合成记录。
- A SIP/module test or a green API response is not proof of radio audio. If
  `2600`/`2602` fail, check processes, channel allocation and SIP evidence before
  changing peer routing.
  接口或模块测试通过不等于空口音频正常；诊断失败先查进程、信道与 SIP。

## 9. Network and GPRS / 网络与 GPRS

```bash
curl -fsS "${AUTH[@]}" "$BASE/network?iface=eth0"; echo
# Only while the cell is stopped / 仅在小区停止时执行：
curl -fsS -X PUT "${AUTH[@]}" "$BASE/network" \
  -H 'Content-Type: application/json' -d '{"iface":"eth0"}'
```

- `GET` reports `iface`, `rule_present`, read-only `ipv4_forwarding` and
  `persisted`. `PUT` is idempotent (`changed:false` on repeat) and adds the
  managed MASQUERADE rule for `192.168.99.0/24` only if absent. Running or
  transitioning cells return `409`.
  网络应用幂等，仅在停止态允许；运行中返回 `409`。
- `persisted:false` means the rule lives in the container network namespace and
  must be reapplied after a host firewall or network reset. Every explicit cell
  start checks/repairs a missing rule; if a reset happened while running, stop
  the cell before reapplication or restart.
  规则属于运行态；每次显式启动会自动补齐缺失规则。
- `ipv4_forwarding` is read-only: the API never modifies sysctl. Container
  Compose sets `net.ipv4.ip_forward=1`.
  API 不修改转发 sysctl，由 Compose 设置容器命名空间转发。
- `ip:null` on connections may be normal before GPRS/PDP setup. Validate packet
  data in layers: GPRS enabled and handset data settings → SGSN/PDP and observed
  handset IP → TUN traffic, forwarding/NAT → upstream DNS reachability → handset
  HTTP/HTTPS. New volumes seed `GPRS.Enable=1` and `GSM_GPRS_DNS`; existing
  volumes keep their native settings. See [GPRS-RECOVERY.md](GPRS-RECOVERY.md)
  and [SIM.md](SIM.md).
  数据业务须分层验证；新卷默认启用 GPRS，旧卷保留原设置。

## 10. Stop, shutdown and maintenance / 停止、关机与维护

### Stop the cell / 停止小区

```bash
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/cell"; echo
curl -fsS "${AUTH[@]}" "$BASE/cell"; echo
```

`DELETE /cell` is idempotent and returns `stopped:true|false`. It sends TERM
before KILL so Asterisk can flush CDR data. Verify `state=stopped` and all
native process flags false before config, network, subscriber or deployment
changes. `DELETE /cell` 幂等，先 TERM 后 KILL 以便话单落盘；变更前确认停止。

### Shutdown the service / 停止整个服务

- Stopping the cell leaves the Web/API reachable. Stopping the whole system
  means stopping the verified `gsmsystem-uhd4` container manually; it will not
  restart automatically (`restart: "no"`).
  停止小区后管理面仍可访问；停止整个系统需手动停止已核对的容器，容器不会自动重启。
- After a host/Docker reboot, manually `docker start gsmsystem-uhd4`, inspect
  state, then start the cell explicitly. No cell starts automatically.
  重启后需手动启动容器并显式启动小区。

```bash
docker inspect --format '{{.Name}} {{.Config.Image}} {{.State.Status}}' gsmsystem-uhd4
docker stop --time 90 gsmsystem-uhd4
docker start gsmsystem-uhd4
```

- Never use `docker compose down -v`, broad `docker system prune` or volume
  removal; they can delete data. Backup, upgrade and cleanup steps are in
  [DEPLOY.md](DEPLOY.md) and [OPERATIONS.md](OPERATIONS.md).
  禁止使用 `down -v`、全局 prune 或删除卷；备份升级步骤见部署文档。

## 11. Reading results correctly / 正确解读结果

| Observation / 观察 | Means / 表示 | Does not mean / 不代表 |
|---|---|---|
| `health.data.ok=true` | Management handler responded / 管理面响应 | Radio, handset or Internet health / 射频或真机健康 |
| `cell.state=running, ready=true` | Five managed processes alive / 五个进程存活 | RF lock, attach, SMS delivery, voice quality / 射频成功或业务可用 |
| `cell.state=degraded` | Native service set incomplete / 进程组合不完整 | A unique root cause / 唯一原因 |
| Container `healthy` | State-aware probe passed / 状态探针通过 | Sustained RF stability / 长时间无线稳定 |
| `POST /sms` HTTP `202` | OpenBTS CLI accepted submission / CLI 接受提交 | Handset delivery / 送达 |
| `connections` row with `auth:0` | Authentication not successful / 鉴权未成功 | Admitted handset / 已入网 |
| `connections ip:null` | No handset data IP observed / 未见数据 IP | SMS failure or proven NAT fault / 短信故障或 NAT 故障 |
| `network persisted:false` | Runtime rule in namespace / 运行态规则 | Host firewall persistent rule / 宿主持久规则 |
| `GET /sms session:null` | No current-start window after restart / 重建后尚无启动窗口 | Data deleted / 数据被删除 |

## 12. API conventions / 接口通用约定

- Mutations require `Content-Type: application/json`; body must be exactly one
  JSON object. Unknown fields, `null`, arrays and trailing JSON are rejected.
  写接口须为单个 JSON 对象，拒绝未知字段、`null`、数组与尾随内容。
- Every response carries `X-Request-ID` and a `request_id` in the body. Keep
  `request_id` when reporting problems; never publish tokens or real sections of
  logs containing IMSIs/SMS.
  每个响应带请求 ID；问题报告保留 request_id，避免公开令牌与真实身份。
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
  列表接口统一分页，未知或重复查询参数返回 `422`。

## 13. Verification checklist / 验收核对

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
