# 架构 — gsm-system 2.1

[English](ARCHITECTURE.md) | [简体中文](ARCHITECTURE.zh-CN.md)

本页说明运行时组件、请求流、小区生命周期、数据布局与信任边界；接口字段见
[API.zh-CN.md](API.zh-CN.md)，运行规则见 [RULES.zh-CN.md](RULES.zh-CN.md)。

## 1. 系统上下文

```text
Browser (embedded console)      Postman / API client
        │ Web :18082                    │ standalone :8082 (optional)
        └──────────────┬────────────────┘
                       ▼
            ┌──────────────────────────────────────────┐
            │ Go binary: gsm-system                    │
            │  embedded static UI (go:embed)          │
            │  /api/v1 handlers + middleware           │
            │  cell manager / presets / subscribers    │
            │  native syslog collector (/dev/log)      │
            └───────────────┬──────────────────────────┘
                            │ starts, checks, stops native processes
                            ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │ OpenBTS 5.0 · transceiver · sipauthserve · smqueue · Asterisk      │
   │ SQLite native databases · CDR CSV · logs                           │
   │ container network namespace: eth0 uplink + managed MASQUERADE      │
   └───────────────┬────────────────────────────────────────────────────┘
                   ▼
        USB3 USRP B210 (genuine or BlackSDR-compatible FPGA)
                   │
        external volume docker_gsm-data → /data
```

Go 进程负责管理面与原生进程生命周期，不重写 GSM、SIP 或 RTP；OpenBTS、
sipauthserve、smqueue、Asterisk 与 UHD 保持原生 C/C++ 实现。

## 2. 进程与启动顺序

`CellProcs` 跟踪五个托管进程名：`OpenBTS`、`sipauthserve`、`smqueue`、
`asterisk`、`transceiver`（`transceiver` 由 OpenBTS 以 `/OpenBTS` 相对路径拉起）。

| 启动顺序 | 组件 | 职责 |
|---|---|---|
| 前置 | 管理校验、硬件检查与 NAT 辅助 | 校验参数、确认 SDR 存在，并在所选容器网卡上幂等确保 `192.168.99.0/24` 的 GSM MASQUERADE；失败在拉起前返回 `503` |
| 1 | `sipauthserve` | SIP 鉴权与签约查询 |
| 2 | `smqueue` | 带本地补丁集的短信队列 |
| 3 | `asterisk`（`-f -g`） | 语音路由、签约库与话单生成 |
| 4 | `OpenBTS` + `transceiver` | GSM 无线协议栈；启动就绪仅从当前进程输出检测 |

停止顺序相反：`smqueue → asterisk → sipauthserve → OpenBTS → transceiver`。
每次停止先 TERM 后 KILL，给 Asterisk 留出落盘话单的时间；停止幂等，运行或切换中
启动返回 `409`。

## 3. 仅进程状态

`GET /api/v1/cell` 从不占用独占式 SDR 探测，仅报告：

- `state`：`stopped`、`transitioning`、`degraded`、`running`；
- `ready`：五个托管进程全部存活；
- `sms_ready`：所需的 OpenBTS/smqueue 状态；
- `voice_ready`：所需的 OpenBTS/Asterisk 状态；
- 各进程标志（`openbts`、`transceiver`、`sipauthserve`、`smqueue`、`asterisk`）
  与可选 `started_at`。

这些值仅描述进程健康，不证明射频锁定、发射功率、手机入网、短信送达、语音质量或
上网可用。

## 4. HTTP 入口与中间件

- **Web 监听（`:18082`）** 提供内嵌静态资源与同源 `/api/v1`，`GET /web-meta.json`
  为无密钥 UI 元数据；未知路径返回真实 `404` 包络，不做 SPA 回退。
- **独立 API（`:8082`）** 默认绑定容器回环，只有合并 `docker-compose.api.yml` 后
  才对外发布，且只暴露 API。
- 中间件链：可选 Bearer 鉴权（`GSM_API_TOKEN`）、请求 ID 生成与传播
  （`X-Request-ID`）、Content-Type 与 JSON 形状校验、审计日志与统一包络
  `{"code","message","data","request_id"}`。
- 处理器位于 `internal/api`（路由、处理器、预设与辅助）；`internal/webui` 提供
  内嵌资源、origin/Host 校验与 API 保护；`internal/contract` 含防漂移测试，绑定
  代码与 `docs/API.md`、`docs/api/openapi.yaml` 及 Postman。

浏览器侧保护：

- 可信 TLS 代理终止连接时由 `GSM_WEB_PUBLIC_ORIGIN` 选择精确 HTTPS origin，否则
  强制同源请求。
- 浏览器令牌仅保存在页面内存；静态资源与 `/web-meta.json` 永不含令牌或原生配置。

## 5. 小区生命周期与配置

- 每次启动仅接受一种形式：完整显式配置（无 `preset_id`）、解析已存预设的
  `{"preset_id":"<id>"}`，或复用完整有效 `/data/last_start.json` 的 `{}`。
- 成功启动将结果配置原子写入 `/data/last_start.json`（`0600`、同目录临时文件、
  `fsync`、rename）。
- 预设是保存在 `/data/presets.json`（v2）的用户可编辑命名配置；新卷初始化五套默认
  预设（`"0"`–`"4"`）；v1 迁移仅补齐缺失的默认 ID；损坏或不支持的存储一律失败
  关闭。预设增删改不影响小区。
- `PATCH /config` 在停止态仅修改八个白名单原生射频/身份键；`GET /config` 读到的
  其他原生键通过 API 只读。
- 原生数据库路径（`/etc/OpenBTS/*.db`、Asterisk 签约库）链接到 `/data/state/`
  下的持久副本；`TMSITable.db` 保持易失。

## 6. 网络与 NAT

- Compose 创建独立 bridge（`GSM_BRIDGE_SUBNET`，默认 `172.31.240.0/24`），使容器
  拥有唯一稳定出口网卡名 `eth0`；配置中的 `network` 指向该容器网卡，不是宿主机网卡。
- `internal/networkrule` 在该网卡上管理源 `192.168.99.0/24` 的唯一 MASQUERADE
  规则；每次显式启动都会在拉起原生服务前检查并补齐规则；停止态 `PUT /network`
  复用同一辅助并保持幂等；命令失败返回 `503`。
- `ipv4_forwarding` 只读；Compose 在容器命名空间设置 `net.ipv4.ip_forward=1`；
  API 不修改 sysctl 或宿主防火墙。
- `persisted:false` 表示规则属于运行态命名空间，容器重建后需重新应用（下次显式
  启动自动补齐）。

## 7. 日志与持久化

- `internal/logsink` 仅在能安全接管套接字时绑定 `/dev/log`（绝不覆盖活动套接字或
  普通文件），并按来源拆分到 `smqueue.log`、`openbts-syslog.log` 与 `system.log`，
  16 MiB 轮转并保留一个 `.1`，权限 `0600`。
- OpenBTS stdout 与就绪检测写入 `openbts.log`，采用相同轮转策略。
- `internal/parser` 将原生文本解析为连接、短信与通话的结构化观察；签约与话单仍以
  原生数据库为准。
- `max_history_bytes` 限制短信/话单读取；`GET /sms` 范围限定为当前已知小区启动
  窗口；轮转超过一个 `.1` 时返回 `boundary_lost`，而不读取无关历史。
- 管理面状态不新建 SQLite 文件；项目不增加账号库或任务队列。

## 8. 部署与信任边界

| 边界 | 说明 |
|---|---|
| 宿主机网络 | 仅发布 Web `18082`（或显式 API `8082`）；原生 SIP/RTP/CLI/TRX 全部保留在容器内部 |
| 鉴权 | 可选共享 Bearer 令牌；**令牌为空即匿名管理访问** |
| 传输 | 应用本身提供 HTTP；远程访问使用可信局域网或 SSH 隧道/TLS 代理 |
| 浏览器 origin | 同源检查与精确令牌处理不能替代网络控制 |
| 容器权限 | 现有 USB/UHD/NAT 路径需要 `privileged: true`、`/dev/bus/usb` 与 `/data` 卷；不要与不可信负载同置 |
| 射频执行 | SDR 命令仅在获授权的 SDR 服务器运行；开发机永不发射射频 |

禁止把容器暴露到公网；完整安全指引见 [../SECURITY.zh-CN.md](../SECURITY.zh-CN.md)。

## 9. 构建、发布与验收

- 开发机负责编辑、运行 Go 测试/vet 与交叉编译；Docker 构建、隔离镜像测试与射频
  验收在 SDR 服务器执行。
- 镜像由 `deploy/docker/Dockerfile` 构建，使用 `third_party/` 下固定版本源码（由
  `scripts/prefetch_vendor.sh` 预取）、`compat/patches/` 本地补丁与 `firmware/uhd/`
  固件；`compat/tests/` 针对生产方法验证原生补丁（GMM 解析、GPRS 预 IMSI 分配、
  UCS-2 短信解码与 UHD 接收超时）。
- `internal/contract` 在 `go test ./...` 期间强制 API 文档、OpenAPI 与 Postman
  一致；发布流程见 [RELEASING.zh-CN.md](RELEASING.zh-CN.md)，带日期的验收证据见
  [RELEASE-2.1.md](RELEASE-2.1.md)。

发布与验收分层：Go/契约/镜像测试通过不能建立射频、手机短信、语音或上网验收，后者
需要来自 SDR 服务器的带日期记录。
