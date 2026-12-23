# 配置参考 — gsm-system 2.1

[English](CONFIGURATION.md) | [简体中文](CONFIGURATION.zh-CN.md)

本页汇总部署环境变量、运行时变量、YAML 配置、Compose overlay、端口与存储文件；
操作流程仍以 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 与 [WEB-CONSOLE.zh-CN.md](WEB-CONSOLE.zh-CN.md) 为准。

## 1. 配置层次

```text
root .env ──(deploy script / docker compose interpolation)──► container environment
container environment ──(GSM_* / TZ overrides)──► Go YAML config (/app/configs/app.yaml)
Go YAML config ──(defaults for unset values)──► running process
```

- 根 `.env` 由 Compose/部署脚本插值读取，已被 Git 忽略且绝不可提交；`.env.example` 列出支持的公开键。
- 容器通过 `GSM_CONFIG=/app/configs/app.yaml` 指向 YAML；加载器拒绝未知键与多文档 YAML；复制配置时须删除已移除的 2.0 字段（`default_*`、`smqueue_seed_path`、`max_upload_bytes`）。
- 环境变量优先于其覆盖的 YAML 值；非法覆盖（端口、时区、布尔值或 origin）会导致启动失败，不会静默回退。

## 2. 部署变量（根 `.env` / Compose）

| 变量 | 默认 | 使用方 | 含义 |
|---|---|---|---|
| `GSM_API_TOKEN` | 空 | container | 留空关闭 Bearer 鉴权；非空在 Web 同源与独立 API 启用 |
| `TZ` | `Asia/Shanghai` | container | 容器时钟展示、原生/Go 日志与 API 时间戳的 IANA 时区；非法值启动失败 |
| `GSM_GPRS_DNS` | `1.1.1.1` | container / seeds | 仅初始化**新**卷时写入手机 PCO 的上游 IPv4 DNS；已有数据库保留 |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | Compose ports | 发布 Web/API 端口的宿主机地址；建议填 SDR 服务器的 LAN 地址 |
| `GSM_WEB_PORT` | `18082` | Compose ports | 映射到容器 Web `18082` 的宿主机端口 |
| `GSM_EXPOSE_API` | `false` | deploy script | `true` 时部署脚本合并 `docker-compose.api.yml`；不是原生 Compose 语法 |
| `GSM_API_PORT` | `8082` | Compose overlay | 开放时映射到容器 API `8082` 的宿主机端口 |
| `GSM_WEB_PUBLIC_ORIGIN` | 空 | container | 可信 TLS 代理后的精确外部 HTTPS origin（`https://host[:port]`，无路径/凭据）；直接 LAN HTTP 留空 |
| `GSM_BRIDGE_SUBNET` | `172.31.240.0/24` | Compose network | 独立 bridge 网段；不得与宿主、LAN、VPN、LTE bridge 或 GPRS `192.168.99.0/24` 重叠 |
| `GSM_DATA_VOLUME` | `docker_gsm-data` | Compose volume | 外部业务数据卷名；必须已存在 |
| `GSM_IMAGE` | `gsm-system:2.1` | deployment | 记录到部署的镜像引用；已核验 Hub 引用需配合 `--skip-build --skip-cleanup` 与匹配的 `GSM_VERSION`/`GSM_REVISION` |
| `GSM_VERSION` | `2.1.0`（构建参数 / 记录的应用版本） | build / deploy | OCI/二进制应用版本；部署会校验 |
| `GSM_REVISION` | Compose 中为 `unknown`；部署脚本填入当前 revision | build / deploy | 12 字符源码 revision，与 OCI/二进制元数据校验 |

`GSM_IMAGE`、`GSM_VERSION` 与 `GSM_REVISION` 通常由发布脚本设置，无需写入 `.env`。`GSM_EXPOSE_API` 由 `scripts/deploy_to_ubuntu.sh` 读取；直接运行 `docker compose` 时必须显式合并 `deploy/docker/docker-compose.api.yml`。

## 3. 容器运行时变量

由 `deploy/docker/docker-compose.yml` 中的 Compose 默认注入；仅在理解影响时使用私有 override 覆盖。

| 变量 | Compose 默认 | 含义 |
|---|---|---|
| `GSM_CONFIG` | `/app/configs/app.yaml` | YAML 配置文件路径 |
| `GSM_LISTEN` | `127.0.0.1:8082`（API overlay 设为 `:8082`） | 容器内独立 API 监听地址；回环意味着合并 API overlay 前无法经发布端口访问 |
| `GSM_WEB_LISTEN` | `:18082` | 容器内 Web 控制台监听 |
| `GSM_WEB_ENABLED` | `true` | 设为 `false` 运行仅 API 的 Go 进程（无静态控制台或同源网关） |
| `GSM_WEB_PUBLIC_ORIGIN` | 空 | 与部署变量含义相同 |
| `GSM_API_TOKEN` | 空 | 与部署变量含义相同 |
| `GSM_GPRS_DNS` | `1.1.1.1` | 传给首次卷初始化 |
| `TZ` | `Asia/Shanghai` | 与部署变量含义相同 |
| `GSM_DATA_DIR` | YAML `data_dir`（`/data`） | 设置后覆盖数据目录 |
| `GSM_SYSLOG_SOCKET` | YAML `syslog_socket`（`/dev/log`） | 覆盖原生 syslog 套接字路径 |
| `UHD_IMAGES_DIR` | `/usr/share/uhd/images` | 镜像内 UHD FPGA/固件镜像目录 |

## 4. YAML 配置（`/app/configs/app.yaml`）

默认值来自 `configs/app.yaml.example` 与 Go 默认值；带文件/命令路径的键均为容器内原生工具位置，仅在有意调整镜像时才修改。

| 键 | 默认 | 用途 |
|---|---|---|
| `listen_addr` | `:8082` | 独立 API 绑定地址（`GSM_LISTEN` 覆盖） |
| `web_enabled` | `true` | 提供内嵌控制台与同源 API（`GSM_WEB_ENABLED` 覆盖） |
| `web_listen` | `:18082` | Web 绑定地址（`GSM_WEB_LISTEN` 覆盖） |
| `web_public_origin` | `""` | 浏览器 origin 校验的精确外部 HTTPS origin（`GSM_WEB_PUBLIC_ORIGIN` 覆盖） |
| `timezone` | `Asia/Shanghai` | IANA 时区（`TZ` 覆盖） |
| `data_dir` | `/data` | 状态、日志与归档的持久根目录（`GSM_DATA_DIR` 覆盖） |
| `conf_dir` | 空 → `<data_dir>/conf` | 设置时的配置目录 |
| `log_dir` | 空 → `<data_dir>/log` | 设置时的日志/话单目录 |
| `openbts_bin` | `/OpenBTS/OpenBTS` | OpenBTS 程序 |
| `transceiver_bin` | `transceiver` | UHD 收发器 |
| `sipauthserve_bin` | `sipauthserve` | SIP 鉴权服务 |
| `smqueue_bin` | `smqueue` | smqueue |
| `asterisk_bin` | `asterisk` | Asterisk |
| `openbts_cli_bin` | `/OpenBTS/OpenBTSCLI` | OpenBTS 原生 CLI |
| `sqlite3_bin` | `sqlite3` | SQLite 工具 |
| `uhd_find_bin` | `uhd_find_devices` | 只读 UHD 设备探测 |
| `iptables_bin` | `iptables` | 托管 NAT 的 iptables 工具 |
| `openbts_db_path` | `/etc/OpenBTS/OpenBTS.db` | 原生 OpenBTS SQLite 数据库 |
| `tmsi_table_path` | `/var/run/TMSITable.db` | 易失 TMSI 表 |
| `asterisk_db_path` | `/var/lib/asterisk/sqlite3dir/sqlite3.db` | 原生 Asterisk 签约库 |
| `smqueue_log_name` | `smqueue.log` | smqueue 观察日志名 |
| `openbts_log_name` | `openbts.log` | OpenBTS stdout/就绪日志名 |
| `syslog_socket` | `/dev/log` | Go 采集的原生日志套接字（`GSM_SYSLOG_SOCKET` 覆盖） |
| `asterisk_cdr_path` | `/var/log/asterisk/cdr-csv/Master.csv` | 映射到 `<data_dir>/log` 下的 Asterisk CDR CSV 路径 |
| `max_history_bytes` | `8388608`（8 MiB） | 短信/话单读取上限，`65536..67108864`（64 KiB..64 MiB） |

原生数据库路径通过 `/data/state/` 下的持久副本暴露给 OpenBTS/Asterisk；`tmsi_table_path` 刻意保持易失。

## 5. 端口与 Compose overlay

| 模式 | 命令 | 宿主发布端口 |
|---|---|---|
| 默认仅 Web | `docker compose -f deploy/docker/docker-compose.yml up -d` | `${GSM_BIND_ADDRESS}:${GSM_WEB_PORT:-18082}` → `18082/tcp` |
| Web + 独立 API | 追加 `-f deploy/docker/docker-compose.api.yml`（或用部署脚本设置 `GSM_EXPOSE_API=true`） | 上述端口 + `${GSM_BIND_ADDRESS}:${GSM_API_PORT:-8082}` → `8082/tcp` |
| 仅容器内部 | 原生服务 | OpenBTS/UHD 接口与原生 SIP/RTP/CLI/TRX 均不发布 |

禁止发布原生 SIP（`5060`、`5062`、`5063`、`5064`）、CLI（`49300`）、TRX（`5700`）及 RTP 范围（`16484–16581`、`20000–22000`）。

相关文件：

- `deploy/docker/docker-compose.yml` — 基础服务、容器 `gsmsystem-uhd4`、`restart: "no"`、`/dev/bus/usb`、外部卷、健康检查与 `gsm-bridge` bridge。
- `deploy/docker/docker-compose.api.yml` — 可选 API 端口发布与 `GSM_LISTEN: ":8082"`。
- `configs/app.yaml.example` — YAML 模板，不含真实密钥。
- `compat/`、`third_party/`、`firmware/uhd/` — 镜像构建使用的原生补丁、固定源码与固件；见 [../firmware/uhd/README.zh-CN.md](../firmware/uhd/README.zh-CN.md)。

## 6. 存储与权限

| 路径 | 权限 | 内容 |
|---|---|---|
| `/data/last_start.json` | app，`0600` | 上次成功启动配置，原子写入 |
| `/data/presets.json` | app，`0600` | 持久 v2 预设（首次初始化含五套默认） |
| `/data/state/OpenBTS/*.db` | app，受限 | 原生 OpenBTS 数据库 |
| `/data/state/asterisk/sqlite3.db` | app，受限 | 原生签约库 |
| `/data/log/smqueue.log`、`openbts-syslog.log`、`system.log` | app，`0600` | Go 采集的原生/系统日志；16 MiB + 一个 `.1` |
| `/data/log/openbts.log` | app，`0600` | OpenBTS stdout；16 MiB + 一个 `.1` |
| `/data/log/asterisk/cdr-csv/Master.csv` | app，受限 | 以 UTC 存储的真实话单行 |
| `/data/backups/` | 运维人员 | 可选的升级前数据库备份 |
| `/var/run/TMSITable.db` | 运行时 | 易失 TMSI 缓存 |

`/data` 下全部文件位于外部 `docker_gsm-data` 卷，删除或重建该卷会丢失业务状态。

## 7. 时区、DNS 与 Origin 行为

- `TZ` 控制容器展示、Go/原生日志与 API 时间戳，从不修改宿主时钟；话单以 UTC 存储并在输出时转换。修改 `TZ` 需重建容器；短信窗口不会追溯重标时区。
- `GSM_GPRS_DNS` 仅用于新卷初始化，必须是手机路径可达的上游 IPv4 解析器，绝不能是 Docker 回环存根（`127.0.0.11`）。已有卷保留原生数据库（包括显式禁用 GPRS 或自定义 DNS）；该 DNS 与容器 DNS 相互独立。
- `GSM_WEB_PUBLIC_ORIGIN` 仅用于可信 TLS 终止代理：填写无路径、无凭据的精确 HTTPS origin；直接 LAN HTTP 留空。Host/Origin 校验不能替代令牌或网络控制。

## 8. 相关参考

- 变更流程与门禁：[DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)
- 控制台与 API 暴露规则：[WEB-CONSOLE.zh-CN.md](WEB-CONSOLE.zh-CN.md)
- API 字段与校验：[API.zh-CN.md](API.zh-CN.md)
- 日常运维与证据：[OPERATIONS.zh-CN.md](OPERATIONS.zh-CN.md)
- 故障排查：[TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md)
