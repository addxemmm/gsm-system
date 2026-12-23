# 使用说明 — gsm-system 2.1

[English](USAGE.md) | [简体中文](USAGE.zh-CN.md)

本手册说明 Web 控制台与 `/api/v1` 接口的日常使用：状态检查、小区启停、预设、签约、
短信、通话、网络 NAT 与关机流程。完整字段以 [API.zh-CN.md](API.zh-CN.md) 为准，安全边界见
[RULES.zh-CN.md](RULES.zh-CN.md) 与 [SDR.zh-CN.md](SDR.zh-CN.md)。

> **射频操作前：** 确认频谱许可、天线与频段、硬件断射频手段及有效屏蔽；仅使用独立
> 测试 SIM 与终端，发射中的小区不得无人值守。

## 1. 开始前

| 项目 | 需要确认 |
|---|---|
| 服务器 | 可访问的 Ubuntu 22.04 SDR 主机 `HOST`；Docker 与 Compose v2 可免交互 sudo 运行 |
| 硬件 | USB3 B210（正版或匹配 FPGA 的兼容板）、接 TX/RX 与 RX2 的天线、已在原生数据库中制卡的独立测试 SIM |
| 部署 | 已按 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 创建 `gsmsystem-uhd4` 容器，外部卷 `docker_gsm-data` 挂载到 `/data` |
| 端口 | Web 与同源 API `http://HOST:18082`；仅当 `GSM_EXPOSE_API=true` 时开放独立 API `http://HOST:8082` |
| 语言 | 控制台支持中英文切换；API 字段与错误键保持稳定英文 |

### 鉴权

- `GSM_API_TOKEN=` 留空（默认）时两个入口均免 Bearer 鉴权，能访问 Web 端口的客户端即可操作 API，因此仅限可信局域网。
- 非空值在 Web 同源 API 与独立 API 上启用 `Authorization: Bearer TOKEN`。服务端从不打印令牌；控制台只在当前页面内存保存令牌，刷新后需重新输入。
- 修改令牌时在服务器的根 `.env` 中修改，停止小区后经部署门禁重建容器
  （`./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live --skip-build`）；不支持热更新。

```bash
BASE=http://HOST:18082/api/v1
AUTH=()                       # 免鉴权
# AUTH=(-H "Authorization: Bearer TOKEN")   # 启用令牌
```

## 2. 控制台导览

打开 `http://HOST:18082`；控制台内嵌于 Go 二进制并通过同源 `/api/v1` 工作，无需外部 CDN 或 Node 运行时。

| 页面 | 用途 |
|---|---|
| 仪表盘 | 管理面健康、小区状态、短信服务就绪、语音/Asterisk 就绪、五进程拓扑与版本/revision |
| 小区控制 | 实时进程/状态；按预设、完整自定义参数或复用存档启动小区；停止小区；读取/修改指定原生配置 |
| 配置预设 | 列出、创建、编辑与删除可编辑小区配置（`id`、`name`、可选 `description`、完整 `params`） |
| 连接与签约 | 易失连接观察、持久签约库与号码绑定/解绑 |
| 短信 | 发送安全 ASCII 短信并浏览本轮启动窗口的接收观察 |
| 通话 | 活动 Asterisk 通道与真实 CSV 话单历史 |
| 网络 | 查询 NAT 规则与 IPv4 转发；停止态应用托管规则 |
| 帮助 | 字段说明、APN 设置、测试短码（`2600`/`2602`）与令牌配置 |

页头提供语言切换（中/EN）、主题、刷新、手动令牌输入（`配置访问令牌`）与状态指示；轮询只刷新数据，不会启动射频或自动提交写操作。

## 3. 先检查现状

执行以下只读请求（或使用仪表盘）：

```bash
curl -fsS "${AUTH[@]}" "$BASE/health"; echo
curl -fsS "${AUTH[@]}" "$BASE/cell"; echo
curl -fsS "${AUTH[@]}" "$BASE/profile"; echo
curl -fsS "${AUTH[@]}" "$BASE/presets"; echo
curl -fsS "${AUTH[@]}" "$BASE/network?iface=eth0"; echo
```

解读：

- `health.data.ok=true` 表示管理面响应；继续查看内嵌 `cell` 对象（`state`、`ready`、`sms_ready`、`voice_ready`）。
- `cell.state` 为 `stopped`、`transitioning`、`degraded` 或 `running`。`ready=true` 仅表示五个托管进程（OpenBTS、transceiver、sipauthserve、smqueue、Asterisk）存活，不代表射频或真机验收。
- `profile.has_profile` 决定是否可 `{}` 复用；新卷包含 `"0"`–`"4"` 预设。

## 4. 启动小区

每个请求只能使用一种启动形式；小区必须处于停止态，运行或切换中返回 `409`；启动最长约 90 秒。

### 4.1 按预设启动

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' \
  -d '{"preset_id":"0"}'
```

`preset_id` 必须存在于 `/data/presets.json`，不存在返回 `404`。预设可编辑，发射前请在配置预设页或 `GET /presets/{id}` 核对频段/信道。

### 4.2 自定义启动

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' \
  -d '{
    "arfcns":"1","c0":"540","band":"1800",
    "mcc":"001","mnc":"01","lac":"1","ci":"1",
    "short_name":"LAB","network":"eth0"
  }'
```

九个字段必须完整提交并构成一个完整配置；`arfcns` 固定为 `"1"`；`network` 指向**容器内**网卡（默认 Compose bridge 为 `eth0`），不是宿主机网卡。

### 4.3 复用存档

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/cell" \
  -H 'Content-Type: application/json' -d '{}'
```

`{}` 仅在存在完整有效 `/data/last_start.json` 时成功；不会从预设补齐缺失字段，也不支持局部覆盖。

### 4.4 启动后

轮询 `GET /cell` 确认 `state=running`、`ready=true`；分别检查 `sms_ready`（短信服务）与 `voice_ready`（语音服务）。每次显式启动都会在拉起原生服务前检查并补齐托管 NAT 规则，规则失败会在启动射频前返回 `503`。

### 4.5 控制台与 Postman

- 控制台进入**小区控制**，查看实时状态，按需选择预设、完整自定义参数或存档，在对话框中确认并观察操作结果。
- Postman 需重新导入当前集合与环境示例，设置 `baseUrl`，在 **Cell start / 小区启动（二选一）** 下只选择**一个**请求并发送；不要全量运行集合，详见 [postman/README.zh-CN.md](../postman/README.zh-CN.md)。

## 5. 预设与配置

### 5.1 管理预设

```bash
# 创建
curl -fsS -X POST "${AUTH[@]}" "$BASE/presets" \
  -H 'Content-Type: application/json' \
  -d '{"id":"lab-900","name":"Lab 900","description":"Indoor fixture",
       "params":{"arfcns":"1","c0":"55","band":"900","mcc":"001","mnc":"01",
                 "lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
# 替换（路径 ID 不可变，params 仍须完整）
curl -fsS -X PUT "${AUTH[@]}" "$BASE/presets/lab-900" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Lab 900 v2","params":{"arfcns":"1","c0":"55","band":"900",
       "mcc":"001","mnc":"01","lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
# 删除
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/presets/lab-900"
```

- ID 需匹配 `^[a-z0-9][a-z0-9_-]{0,63}$`；创建时必须提供 `id`、`name` 与完整 `params`；`description` 可选，默认为空字符串。
- 预设增删改只写入 `/data/presets.json`，从不启动、停止、重配或删除运行中小区配置；删除正在使用的预设不影响当前小区与上次存档。
- 五套默认预设（`"0"`–`"4"`）可编辑；存在 v2 存储后删除不会重新生成，请按需保留或替换。

### 5.2 读取与修改原生配置

```bash
curl -fsS "${AUTH[@]}" "$BASE/config"; echo
curl -fsS -X PATCH "${AUTH[@]}" "$BASE/config" \
  -H 'Content-Type: application/json' \
  -d '{"values":{"GSM.Radio.Band":"900","GSM.Radio.C0":"55"}}'
```

仅以下八个键可在小区停止态修改：`GSM.Radio.ARFCNs`、`GSM.Radio.C0`、`GSM.Radio.Band`、`GSM.Identity.MCC`、`GSM.Identity.MNC`、`GSM.Identity.LAC`、`GSM.Identity.CI`、`GSM.Identity.ShortName`。空的原生数据库返回 `404`。`GET /config` 读到的其他键（包括 `Control.LUR.*`）通过本 API 只读；必须修改时请审慎使用原生配置工具。

## 6. 连接与签约

`GET /connections` 来自原生 TMSI/SGSN 观察与实时 CLI 查询，是易失视图；`GET /subscribers` 是外部制卡后的持久 Asterisk 签约库。二者来源不同，不可互换。

```bash
curl -fsS "${AUTH[@]}" "$BASE/connections"; echo
curl -fsS "${AUTH[@]}" "$BASE/subscribers"; echo
curl -fsS "${AUTH[@]}" "$BASE/subscribers/001010123456789"; echo

# 绑定或替换号码
curl -fsS -X PUT "${AUTH[@]}" "$BASE/subscribers/001010123456789/number" \
  -H 'Content-Type: application/json' -d '{"number":"10000"}'
# 解绑（不删除签约、不写 SIM）
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/subscribers/001010123456789/number"
```

- `connections` 可能为空、包含被拒绝的注册尝试并显示 `ip:null`，不是在网或已入网列表。`auth:0` 表示鉴权未成功；仅凭 `reject_code:4` 无法判断 Ki 不匹配。`ip:null` 不证明 NAT 故障：手机数据 IP 仅在启用 GPRS 且 PDP/SGSN 建立后出现，短信走信令不需要该地址。
- `PUT`/`DELETE` 以持久库事务为准；响应中的 `tmsi_projection`（`updated|not_present|unavailable|failed`）单独报告，投影失败不会回滚权威绑定。
- 保留码 `101`、`411`（短信服务）、`111`（本地语音信箱）、`112`、`911`（保留紧急）以及 `2600`、`2602`（语音诊断）不可绑定；实验环境无 PSTN，也不提供真实紧急呼叫保证。
- 制卡在 API 之外完成；修改 SIM 身份时需停止小区以与原生数据库保持一致，操作前务必先备份。

## 7. 短信

短信资源包含两条不同路径：API 提交（`POST /sms`）与原生接收观察（`GET /sms`）。

### 7.1 提交短信

```bash
curl -fsS -X POST "${AUTH[@]}" "$BASE/sms" \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"001010123456789","sender":"10000","text":"hello"}'
# HTTP 202 -> {"status":"submitted","imsi":"..."}
```

- `text` 仅限 GSM 默认基本表的安全 ASCII 交集，最多 159 字节；UCS-2/中文、GSM 扩展表字符、单/双引号与反引号均以 `422` 拒绝。
- HTTP `202 submitted` 仅表示上游 OpenBTS CLI 接受提交，不是送达回执；请在手机上独立确认接收。
- 短信服务未就绪的小区返回 `412`；上游 CLI 失败返回 `500`。

### 7.2 查看接收记录

```bash
curl -fsS "${AUTH[@]}" "$BASE/sms?limit=50&offset=0"; echo
```

- 结果仅覆盖当前已知的小区启动窗口（`scope=current_start`）。停止后窗口冻结，下一次接受的启动创建新窗口；启动前管理进程重建会返回空的 `sms:[]` 与 `session:null`，但不删除日志与绑定。
- 补丁后的 smqueue 可在观察中把 BMP UCS-2（`DCS 0x08`/`0x18..0x1b`）解码为 UTF-8 中文文本；不支持的 DCS、异常载荷与代理码元保持 `text:null`；分段短信保留为独立记录，不重组。
- 观察中的身份取自记录；缺失身份仅在当前签约库存在唯一一致映射时补全，`identity_resolution` 报告来源（`log_observation`、`current_subscriber_binding`、`unknown`）；`101` 等服务短码不会臆造签约身份。

## 8. 通话与测试号码

| 步骤 | 操作 | 说明 |
|---|---|---|
| 1 | 手机拨 `2600` | 回声测试，最长 60 秒，`#` 退出 |
| 2 | 拨 `2602` | 测试音，最长 30 秒 |
| 3 | 两部已绑定测试手机互拨 | 振铃、绑定主叫号码与双向语音 |
| 4 | 查询 `GET /calls/history` | 真实 Asterisk 话单，含 disposition 与时序 |

```bash
curl -fsS "${AUTH[@]}" "$BASE/calls"; echo
curl -fsS "${AUTH[@]}" "$BASE/calls/history?limit=50&offset=0"; echo
```

- `GET /calls` 返回当前活动 Asterisk 通道；其 `count` 为返回的通道数，不是累计通话数。
- `GET /calls/history` 解析 `/data/log/asterisk/cdr-csv/Master.csv`；原生话单时间戳以 UTC 存储，输出时转换为启动时区 `TZ`；不合成记录。缺少话单返回 `404`。
- SIP/模块测试通过或 API 响应正常不等于空口音频正常；若 `2600`/`2602` 失败，应先检查进程、信道分配与 SIP 证据，再调整对端路由。

## 9. 网络与 GPRS

```bash
curl -fsS "${AUTH[@]}" "$BASE/network?iface=eth0"; echo
# 仅在小区停止时执行：
curl -fsS -X PUT "${AUTH[@]}" "$BASE/network" \
  -H 'Content-Type: application/json' -d '{"iface":"eth0"}'
```

- `GET` 报告 `iface`、`rule_present`、只读 `ipv4_forwarding` 与 `persisted`。`PUT` 幂等（重复时 `changed:false`），仅在缺失时为 `192.168.99.0/24` 添加托管 MASQUERADE 规则；运行或切换中的小区返回 `409`。
- `persisted:false` 表示规则存在于容器网络命名空间，宿主防火墙或网络重置后需重新应用。每次显式启动小区都会检查/补齐缺失规则；若运行期间发生重置，应先停止小区再重新应用或重启。
- `ipv4_forwarding` 只读：API 从不修改 sysctl；容器 Compose 设置 `net.ipv4.ip_forward=1`。
- 连接中的 `ip:null` 在 GPRS/PDP 建立前可能正常。数据业务需分层验证：GPRS 已启用且手机数据设置正确 → SGSN/PDP 与观察到的手机 IP → TUN 流量、转发/NAT → 上游 DNS 可达 → 手机 HTTP/HTTPS。新卷初始化 `GPRS.Enable=1` 与 `GSM_GPRS_DNS`，旧卷保留原生设置。见 [GPRS-RECOVERY.zh-CN.md](GPRS-RECOVERY.zh-CN.md) 与 [SIM.zh-CN.md](SIM.zh-CN.md)。

## 10. 停止、关机与维护

### 停止小区

```bash
curl -fsS -X DELETE "${AUTH[@]}" "$BASE/cell"; echo
curl -fsS "${AUTH[@]}" "$BASE/cell"; echo
```

`DELETE /cell` 幂等并返回 `stopped:true|false`；先 TERM 后 KILL 以便 Asterisk 落盘话单。变更配置、网络、签约或部署前请确认 `state=stopped` 且所有原生进程标志为 false。

### 停止整个服务

- 停止小区后 Web/API 仍可访问；停止整个系统需手动停止已核对的 `gsmsystem-uhd4` 容器，它不会自动重启（`restart: "no"`）。
- 主机或 Docker 重启后需手动 `docker start gsmsystem-uhd4`，检查状态后再显式启动小区；不会自动启动小区。

```bash
docker inspect --format '{{.Name}} {{.Config.Image}} {{.State.Status}}' gsmsystem-uhd4
docker stop --time 90 gsmsystem-uhd4
docker start gsmsystem-uhd4
```

- 禁止使用 `docker compose down -v`、全局 `docker system prune` 或删除卷，否则可能丢失数据；备份、升级与清理步骤见 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 与 [OPERATIONS.zh-CN.md](OPERATIONS.zh-CN.md)。

## 11. 正确解读结果

| 观察 | 表示 | 不代表 |
|---|---|---|
| `health.data.ok=true` | 管理面响应 | 射频、手机或上网健康 |
| `cell.state=running, ready=true` | 五个托管进程存活 | 射频锁定、入网、短信送达或语音质量 |
| `cell.state=degraded` | 原生服务集合不完整 | 唯一根因 |
| 容器 `healthy` | 状态感知探针通过 | 持续射频稳定 |
| `POST /sms` HTTP `202` | OpenBTS CLI 接受提交 | 手机送达 |
| `connections` 行 `auth:0` | 鉴权未成功 | 已入网手机 |
| `connections ip:null` | 未见手机数据 IP | 短信故障或已证实的 NAT 故障 |
| `network persisted:false` | 命名空间内的运行态规则 | 宿主防火墙持久规则 |
| `GET /sms session:null` | 重启后尚无当前启动窗口 | 数据被删除 |

## 12. 接口通用约定

- 写操作要求 `Content-Type: application/json`，请求体必须为单个 JSON 对象；未知字段、`null`、数组与尾随 JSON 均被拒绝。
- 每个响应携带 `X-Request-ID` 与响应体中的 `request_id`；报告问题时保留 `request_id`，切勿公开令牌或含 IMSI/短信的真实日志片段。
- 常见错误码：`40001` JSON 格式错误、`40101` 缺失/错误 Bearer 令牌、`40401` 未找到、`40501` 方法不允许、`40901` 状态冲突、`41201` 前置条件未满足、`41301` 请求体过大、`41501` 媒体类型错误、`42201` 校验失败（`data.errors`）、`50001` 内部/原生错误、`50301` 硬件/原生服务不可用。完整契约见 [API.zh-CN.md](API.zh-CN.md)。
- 列表接口（`/connections`、`/subscribers`、`/sms`、`/calls`、`/calls/history`）支持 `limit`（`1..500`，默认 `100`）与 `offset`（`0..1000000`）；未知或重复查询参数返回 `422`。每个响应包含 `items`/`count`/`total`/`limit`/`offset` 以及各接口的数组、`source`、`window` 与 `truncated`。

## 13. 验收核对

1. 只读检查：采集 `health`、`cell`、`profile`、`presets`、`network` 与日志。
2. 显式启动一个测试小区，确认状态与进程就绪。
3. 检查 `/connections` 与 `/subscribers`，确认测试 SIM 已制卡。
4. 绑定一个唯一测试号码，检查持久结果与 `tmsi_projection`。
5. 测试 `2600` 与 `2602`，再进行双向互拨并核对真实话单行。
6. 双向测试短中文短信；测试一次 ASCII API 提交，并单独记录手机独立接收结果。
7. 分层测试分组数据与 DNS 可达性；不要把 IP 或 NAT 规则当作上网成功。
8. 停止小区并确认 `stopped`；确认容器重建后不发射射频且数据持久化。
9. 私下记录日期、镜像摘要/revision、请求 ID 与日志；仅分享脱敏摘要。

另见 [OPERATIONS.zh-CN.md](OPERATIONS.zh-CN.md)、[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 与
[TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md)。
