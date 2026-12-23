# gsm-system 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

![CI](https://github.com/addxemmm/gsm-system/actions/workflows/ci.yml/badge.svg)
[![Release](https://github.com/addxemmm/gsm-system/actions/workflows/release.yml/badge.svg)](https://github.com/addxemmm/gsm-system/actions/workflows/release.yml)
![License](https://img.shields.io/badge/license-MIT-green)
![Go](https://img.shields.io/badge/go-1.22%2B-blue)
![OpenBTS](https://img.shields.io/badge/OpenBTS-5.0-orange)

`gsm-system` 是 USRP B210 GSM 实验系统的 Go 管理面，通过单一版本化
`/api/v1` REST API 编排 OpenBTS 5.0、transceiver、sipauthserve、smqueue 与
Asterisk，并与内嵌中英双语 Web 控制台运行在同一容器。2.1 只保留规范化 API，
移除了旧根路径手工接口与自研 Python 管理代码。

> **安全与使用范围：** 仅限自有测试 SIM、自有终端，在屏蔽室或屏蔽箱内并使用获授权
> 频点；保留硬件断射频手段，修改射频相关配置前先停止小区；禁止把具有射频管理权限的
> 容器直接暴露公网。

**中文导航：** 完整文档入口见 [docs/README.zh-CN.md](docs/README.zh-CN.md)；快速
开始见 [docs/QUICKSTART.zh-CN.md](docs/QUICKSTART.zh-CN.md)，详细使用说明见
[docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)，排障见
[docs/TROUBLESHOOTING.zh-CN.md](docs/TROUBLESHOOTING.zh-CN.md)。

## 目录

- [版本状态](#版本状态)
- [主要特性](#主要特性)
- [架构](#架构)
- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [配置](#配置)
- [Web 控制台](#web-控制台)
- [API 概览](#api-概览)
- [常用操作](#常用操作)
- [数据与持久化](#数据与持久化)
- [射频参数约束](#射频参数约束)
- [运维与验收](#运维与验收)
- [故障排查](#故障排查)
- [文档索引](#文档索引)
- [参与、安全与许可](#参与安全与许可)

## 版本状态

2.1 保留 `/api/v1` 契约与唯一镜像 `gsm-system:2.1`，源码版本记录在 OCI 标签与二进制
revision 中，不额外维护提交标签；版本标签触发测试、镜像发布与双语 Release。

- 默认仅发布 Web `18082`（同源 API）；独立 API `8082` 需显式开启
  （`GSM_EXPOSE_API=true`）。
- 容器不开机自启（`restart: "no"`），部署不发射射频，小区必须通过 API 或控制台
  显式启动。
- 管理面验收与真机/射频验收分别记录在 [docs/RELEASE-2.1.md](docs/RELEASE-2.1.md)；
  进程存活与 HTTP 健康不等于射频、入网、短信送达、语音质量或上网成功。

## 主要特性

- **单一版本化 API：** Go 标准库实现，统一 `{"code","message","data","request_id"}`
  响应包络、`X-Request-ID`、明确 HTTP 状态码并支持 OpenAPI 3.0。
- **内嵌中英双语控制台：** 响应式中文/英文 Web 界面随 Go 二进制发布，无 CDN、Node
  运行时或额外代理服务。
- **显式资源模型：** 小区生命周期、可编辑用户预设、配置、存档、易失连接观察、持久
  签约与号码绑定、短信、通话/话单历史、网络 NAT 与健康。
- **保留原生状态：** OpenBTS/Asterisk SQLite 数据库、CDR CSV 与日志持久化在外部
  `docker_gsm-data` 卷；Go 通过 `/dev/log` 采集原生 syslog。
- **运维保护：** 可选 Bearer 令牌、写操作需停止小区、启停与网络操作幂等、每次显式
  启动前自动补齐 NAT、受限日志轮转与严格参数校验。
- **Postman 与契约测试：** 提供 OpenAPI、按只读/启动/写操作分组的 Postman 集合，
  以及保持代码、文档、OpenAPI 与集合一致的防漂移测试。

## 架构

```text
Browser / Postman / API client
        │  Web 18082 (console + same-origin /api/v1)
        │  optional standalone API 8082 (GSM_EXPOSE_API=true)
        ▼
┌──────────────────────────── container gsmsystem-uhd4 ────────────────────────────┐
│ Go management binary (/usr/local/bin/gsm-system)                                │
│  embedded console → auth / request-id → /api/v1 handlers → cell manager         │
│                                             │                                   │
│        ┌────────────────────────────────────┴───────────────────────────────┐   │
│        ▼                                                                    ▼   │
│  OpenBTS 5.0 · transceiver · sipauthserve · smqueue · Asterisk     iptables NAT │
│        │ native SQLite databases / Master.csv / /data/log                       │
│        ▼                                                                        │
│  USB B210 (and BlackSDR-compatible FPGA)                                        │
└─────────────────────────────────────────────────────────────────────────────────┘
external volume: docker_gsm-data → /data
```

原生 SIP/RTP/CLI/TRX 端口（Asterisk SIP 5060、OpenBTS SIP 5062、RTP
16484–16581、smqueue 5063、sipauthserve 5064、OpenBTS CLI 49300、TRX 5700、
Asterisk RTP 20000–22000）全部保留在容器内部，不向宿主机发布；管理面只发布 Web
18082，或显式开放独立 API 8082。详见
[docs/ARCHITECTURE.zh-CN.md](docs/ARCHITECTURE.zh-CN.md)。

## 环境要求

| 组件 | 要求 |
|---|---|
| SDR 服务器 | Ubuntu 22.04 x86_64；开发机只编辑、测试与推送 |
| Docker | Docker Engine + Compose v2；操作者可免交互执行 Docker |
| 射频硬件 | USB3 连接的 USRP B210（正版或匹配 FPGA 的兼容板）与稳定供电 |
| 天线 | 接 TX/RX 与 RX2 的合适双频天线 |
| 测试卡 | 独立测试 SIM，在外部制卡（2.1 不提供写卡接口） |
| 数据卷 | 部署前创建外部卷 `docker_gsm-data` |
| 宿主端口 | `18082` 空闲；启用独立 API 时 `8082` 空闲 |
| 上游源码 | 首次在服务器执行 `scripts/prefetch_vendor.sh` 预取固定版本 `third_party/` |
| 开发 | Go 1.22+（匹配 `go.mod`），Node 仅用于可选 JS 测试，PowerShell 可选 |

## 快速开始

Docker、SDR 与射频命令**仅在 SDR 服务器执行**；替换 `HOST` 为服务器地址，不提交
真实令牌、IMSI、密钥或现网数据。

### 1. 配置环境变量

```bash
cd ~/gsm-system
cp .env.example .env
# 按需私有编辑 .env：GSM_API_TOKEN= 留空关闭鉴权，或设置随机令牌，
# 使两个入口都要求 Authorization: Bearer TOKEN。
```

全部变量与文件见 [docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md)。

### 2. 部署但不发射

```bash
docker volume inspect docker_gsm-data >/dev/null || docker volume create docker_gsm-data
./scripts/prefetch_vendor.sh                 # 首次构建执行
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --healthcheck
```

部署脚本执行版本、HTTP 与状态探针门禁后才做限定清理（旧 GSM 对象与未用构建缓存），
不影响数据卷与 LTE 对象。

使用 Hub 预构建镜像时设置 `GSM_IMAGE=addxemmm/gsm-system:2.1`、固定
`GSM_VERSION`/`GSM_REVISION` 并使用 `--skip-build --skip-cleanup`；请先阅读
[docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)。

### 3. 检查后显式启动

```bash
BASE=http://127.0.0.1:18082/api/v1
curl -fsS "$BASE/health"; echo
curl -fsS "$BASE/cell"; echo
curl -fsS "$BASE/presets"; echo

# 确认频段/信道合法后按默认预设 "0" 启动：
curl -fsS -X POST "$BASE/cell" -H 'Content-Type: application/json' \
  -d '{"preset_id":"0"}'
```

打开 `http://HOST:18082` 使用 Web 控制台。配置了 `GSM_API_TOKEN` 时，在页面输入
令牌（`配置访问令牌`）或为 API 请求添加 `Authorization: Bearer TOKEN`；令牌只保存
在当前页面内存。

### 4. 停止与重启后

```bash
curl -fsS -X DELETE "$BASE/cell"; echo    # 幂等
```

主机或 Docker 重启后需手动 `docker start gsmsystem-uhd4`，检查状态后再显式启动小区。

## 配置

常见根 `.env` 变量（完整说明见 [docs/CONFIGURATION.zh-CN.md](docs/CONFIGURATION.zh-CN.md)）：

| 变量 | 默认 | 用途 |
|---|---|---|
| `GSM_API_TOKEN` | 空 | 留空关闭 Bearer 鉴权；非空在 Web 与 API 启用 |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | 发布端口绑定地址，建议填 LAN 地址 |
| `GSM_WEB_PORT` | `18082` | Web 控制台宿主端口 |
| `GSM_EXPOSE_API` | `false` | 部署脚本同时开放独立 API 的开关 |
| `GSM_API_PORT` | `8082` | 开放后的独立 API 宿主端口 |
| `GSM_WEB_PUBLIC_ORIGIN` | 空 | 可信 TLS 代理后的精确外部 HTTPS origin |
| `TZ` | `Asia/Shanghai` | 容器、原生日志与 API 展示时区；话单仍存 UTC |
| `GSM_GPRS_DNS` | `1.1.1.1` | 仅新卷初始化用于手机 PCO 的上游 DNS |
| `GSM_BRIDGE_SUBNET` | `172.31.240.0/24` | 独立 bridge 网段，不得与宿主/LAN/LTE/GPRS 路由重叠 |

`GSM_EXPOSE_API` 由部署脚本解释，不是原生 Compose 语法；直接调用 `docker compose`
时必须自行合并 `deploy/docker/docker-compose.api.yml`。

## Web 控制台

控制台位于 `http://HOST:18082`，支持中英文切换，包含：仪表盘与进程拓扑；按预设、
完整自定义参数或存档控制小区；预设增删改；连接观察与持久签约及号码绑定；短信提交与
本轮启动观察；活动通话与话单历史；网络 NAT 查询/应用；字段帮助。打开页面或轮询不会
启动射频。完整操作步骤见 [docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)，部署/控制台
契约见 [docs/WEB-CONSOLE.zh-CN.md](docs/WEB-CONSOLE.zh-CN.md)。

## API 概览

基地址：`http://HOST:18082/api/v1`（经 Web 同源）或独立 API 开放时的
`http://HOST:8082/api/v1`。所有响应使用
`{"code":0,"message":"ok","data":{},"request_id":"..."}` 与 `X-Request-ID`；
`code=0` 包含 HTTP `202`。

| 资源 | 方法 | 用途 |
|---|---|---|
| `/health` | `GET` | 管理面健康与进程状态 |
| `/cell` | `GET POST DELETE` | 状态、显式启动（预设/自定义/存档）与幂等停止 |
| `/presets`, `/presets/{id}` | `GET POST PUT DELETE` | 可编辑小区预设 |
| `/config` | `GET PATCH` | 读取原生配置；停止态修改指定射频/身份键 |
| `/profile` | `GET` | 上次启动存档 |
| `/connections` | `GET` | 易失注册/TMSI 观察，非在线状态 |
| `/subscribers`, `/subscribers/{imsi}` | `GET` | 持久签约用户 |
| `/subscribers/{imsi}/number` | `PUT DELETE` | 事务式绑定/解绑号码 |
| `/sms` | `GET POST` | 本轮启动接收观察；ASCII 提交（HTTP 202） |
| `/calls`, `/calls/history` | `GET` | 活动 Asterisk 通道与真实 CSV 话单 |
| `/network` | `GET PUT` | 查询/应用托管 MASQUERADE 规则（PUT 仅停止态） |

完整契约见 [docs/API.zh-CN.md](docs/API.zh-CN.md)、[OpenAPI](docs/api/openapi.yaml)、
[Postman 集合](postman/gsm-system.postman_collection.json) 与
[环境示例](postman/gsm-system.postman_environment.example.json)（用法见
[postman/README.zh-CN.md](postman/README.zh-CN.md)）。

## 常用操作

- **按预设启动：** 确认预设频段/信道合法合适后提交
  `POST /cell {"preset_id":"0"}`；启动最长等待约 90 秒。
- **自定义启动：** 必须一次提交全部九个字段
  （`arfcns`、`c0`、`band`、`mcc`、`mnc`、`lac`、`ci`、`short_name`、`network`）；
  部分参数会被拒绝（`422`）。
- **复用存档：** `POST /cell {}` 仅在已保存完整有效 `/data/last_start.json` 时成功。
- **绑定测试号码：**
  `PUT /subscribers/IMSI/number {"number":"NUMBER"}`；服务短码（`101`、`411`、
  `111`、`112`、`911`、`2600`、`2602`）不可绑定；`tmsi_projection` 与持久提交分开
  判断。
- **发送短信：** `POST /sms {"imsi":"IMSI","sender":"NUMBER","text":"hello"}`
  返回 `202 submitted`；仅接受 GSM 默认基本表的安全 ASCII，最多 159 字节；`202`
  仅表示提交，绝非送达。
- **读取接收短信：** `GET /sms` 返回本轮小区启动的补丁后 smqueue 观察
  （`scope=current_start`）；可解码 BMP UCS-2 中文，不支持或异常正文保持 `null`，
  不重组长短信。
- **测试语音：** 互拨前先拨 `2600`（回声，60 秒上限，`#` 退出）与 `2602`（测试音，
  30 秒上限）；历史话单来自 `/data/log/asterisk/cdr-csv/Master.csv`。
- **网络：** `GET /network?iface=eth0` 查询托管规则；停止态
  `PUT /network {"iface":"eth0"}` 幂等应用；每次显式启动前自动补齐缺失规则。

详细操作步骤与结果解读见 [docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)、
[docs/OPERATIONS.zh-CN.md](docs/OPERATIONS.zh-CN.md)、[docs/SIM.zh-CN.md](docs/SIM.zh-CN.md)、
[docs/SMS-UNICODE.zh-CN.md](docs/SMS-UNICODE.zh-CN.md)、[docs/VOICE-DIAGNOSTICS.zh-CN.md](docs/VOICE-DIAGNOSTICS.zh-CN.md)
与 [docs/GPRS-RECOVERY.zh-CN.md](docs/GPRS-RECOVERY.zh-CN.md)。

## 数据与持久化

| 数据 | 位置 | 持久性 |
|---|---|---|
| 上次小区参数 | `/data/last_start.json` | 原子写入，`0600` |
| 用户与默认预设 | `/data/presets.json` | 持久 v2，首次初始化五套默认预设 |
| OpenBTS 数据库 | `/data/state/OpenBTS/` | 外部卷 `docker_gsm-data` |
| Asterisk 签约库 | `/data/state/asterisk/sqlite3.db` | 持久 |
| 当前 TMSI 表 | `/var/run/TMSITable.db` | 易失 |
| 日志 | `/data/log/` | 持久，16 MiB 轮转并保留一个 `.1` |
| Asterisk 话单 | `/data/log/asterisk/cdr-csv/Master.csv` | 以 UTC 存储，按 `TZ` 展示 |

禁止对 GSM 项目执行 `docker compose down -v` 或删除外部业务卷；备份恢复使用 SQLite
`.backup` 与 `PRAGMA quick_check`；见 [docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)。

## 射频参数约束

- `arfcns` 固定为 `"1"`。
- GSM 900：`c0` 为 `0..124` 或 `975..1023`；DCS 1800：`c0` 为 `512..885`。
- `lac` 为 `1..65279`；`ci` 为 `0..65535`。
- `mcc` 为 3 位数字；`mnc` 为 2 或 3 位数字；字段均为字符串。
- `network` 指向容器内网卡；默认 Compose bridge 下为 `eth0`，不是宿主机网卡。
- 新卷包含五套可编辑默认预设（`"0"`–`"4"`）：`addx`（`1800/540/001/01`）、两套
  `ChinaMobile`（`900/55` 与 `1800/540`，均为 `460/00`）与两套 `ChinaUnicom`
  （`900/70` 与 `1800/668`，均为 `460/01`）；启动前仍须确认频段/信道合法。

## 运维与验收

开发机检查：

```bash
go test ./...
go vet ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/gsm-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

服务器镜像与契约检查：

```bash
sh scripts/tests/test_build_contract.sh
for suite in test_image test_callerid_image test_sms_image test_presets_image; do
  sh "scripts/tests/${suite}.sh" gsm-system:2.1 || exit 1
done
```

`ready=true` 与 HTTP 健康不证明射频或真机；按管理面健康 → 托管进程 → 易失观察与
持久签约 → 测试短码回声/测试音 → 双向短信并独立确认手机接收 → 通话/CDR → 分组
数据/DNS/上网分层验证。详见 [docs/OPERATIONS.zh-CN.md](docs/OPERATIONS.zh-CN.md) 与
[docs/DEPLOY.zh-CN.md](docs/DEPLOY.zh-CN.md)。

## 故障排查

| 现象 | 先检查 |
|---|---|
| 无法访问控制台或 API | `docker ps -a`、`docker logs --tail 150 gsmsystem-uhd4`、宿主端口 `18082` 与 `GSM_BIND_ADDRESS` |
| `40101` | 携带配置的 `token`/Bearer 头，或服务端令牌留空 |
| `40901` | 变更配置/网络/签约或重复启动前先停止小区 |
| `41201` | 检查 `sms_ready` / `voice_ready` / 原生进程就绪 |
| `42201` | 查看 `data.errors`；核对范围、IMSI、号码、短信字符集与网卡名 |
| `50301` | 检查原生依赖、SDR 占用与停止态 NAT |
| `--healthcheck` 非零 | 收集日志；`transitioning`/`degraded` 非零属预期 |
| 连接中 `ip:null` | 不代表 NAT 故障，单独检查 GPRS/PDP |
| 短信已接受但未收到 | `202` 不代表送达，查 smqueue 日志与手机 |
| 无话单历史 | 核对 CDR 模块、`Master.csv` 路径与已结束通话 |

完整现象矩阵、日志位置与安全恢复见
[docs/TROUBLESHOOTING.zh-CN.md](docs/TROUBLESHOOTING.zh-CN.md) 与
[docs/OPERATIONS.zh-CN.md](docs/OPERATIONS.zh-CN.md)。

## 文档索引

完整索引见 [docs/README.zh-CN.md](docs/README.zh-CN.md)。

| 入口 | 内容 |
|---|---|
| [QUICKSTART](docs/QUICKSTART.zh-CN.md) | 从部署到测试小区全流程（短信/语音/网络/停止） |
| [USAGE](docs/USAGE.zh-CN.md) | 控制台与 API 逐步使用说明、工作流与结果解读 |
| [OPERATIONS](docs/OPERATIONS.zh-CN.md) | 日常顺序、状态语义、证据采集与发布检查 |
| [CONFIGURATION](docs/CONFIGURATION.zh-CN.md) | 全部环境变量、YAML 键、Compose overlay 与存储路径 |
| [ARCHITECTURE](docs/ARCHITECTURE.zh-CN.md) | 组件、进程生命周期、端口、数据流与安全边界 |
| [TROUBLESHOOTING](docs/TROUBLESHOOTING.zh-CN.md) | 现象 → 检查 → 安全处理；常见问题 |
| [DEPLOY](docs/DEPLOY.zh-CN.md) | 部署门禁、升级、备份、清理与恢复 |
| [WEB-CONSOLE](docs/WEB-CONSOLE.zh-CN.md) | 控制台监听、端口、origin/TLS 与令牌处理 |
| [API](docs/API.zh-CN.md) · [OpenAPI](docs/api/openapi.yaml) · [Postman](postman/README.zh-CN.md) | 精确 API 契约与客户端用法 |
| [RULES](docs/RULES.zh-CN.md) | 状态位置、幂等性、限制与变更纪律 |
| [SIM](docs/SIM.zh-CN.md) | 签约/号码状态模型与注册证据 |
| [SMS-UNICODE](docs/SMS-UNICODE.zh-CN.md) · [VOICE-DIAGNOSTICS](docs/VOICE-DIAGNOSTICS.zh-CN.md) | 中文短信解码；2600/2602 语音诊断 |
| [GPRS-RECOVERY](docs/GPRS-RECOVERY.zh-CN.md) · [UHD-RX-RECOVERY](docs/UHD-RX-RECOVERY.zh-CN.md) | GPRS 身份/NAT 说明；有界 UHD 接收恢复 |
| [SDR](docs/SDR.zh-CN.md) · [firmware/uhd](firmware/uhd/README.zh-CN.md) | 支持的射频硬件、约束与固件 |
| [MIGRATION](docs/MIGRATION.zh-CN.md) · [RELEASING](docs/RELEASING.zh-CN.md) | 旧到新映射与发布自动化 |
| [RELEASE-2.1](docs/RELEASE-2.1.md) · [releases/2.1.0](docs/releases/2.1.0.md) | 带日期的验收记录与边界 |
| [THIRD-PARTY](docs/THIRD-PARTY.zh-CN.md) · [LICENSE](LICENSE) | 第三方条款与项目许可 |

## 参与、安全与许可

- 贡献流程、检查与文档同步规则见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)；
  本地开发细节见 [AGENTS.md](AGENTS.md)。
- 漏洞报告、威胁模型与密钥处理见 [SECURITY.zh-CN.md](SECURITY.zh-CN.md)。
- 项目自有代码为 MIT（[LICENSE](LICENSE)）；随附原生组件与固件保留各自条款——见
  [docs/THIRD-PARTY.zh-CN.md](docs/THIRD-PARTY.zh-CN.md)。

仅在本地频谱法规与实验授权允许的环境使用；作者不对未授权发射或数据损失负责。
