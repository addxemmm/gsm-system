# 故障排查与常见问题 — gsm-system 2.1

[English](TROUBLESHOOTING.md) | [简体中文](TROUBLESHOOTING.zh-CN.md)

先做只读取证；不要用重建容器或删除卷来“重置”故障。涉及宿主机/Docker 的命令仅
在 SDR 服务器执行。

## 1. 第一步检查

```bash
# 宿主机
date -Is
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker inspect --format '{{.Config.Image}} {{.Image}} {{.State.Status}} {{.State.Health.Status}}' gsmsystem-uhd4
docker logs --tail 150 gsmsystem-uhd4

# 容器内只读检查
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --version
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --healthcheck
docker exec gsmsystem-uhd4 date -Is
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts-syslog.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/smqueue.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/system.log
```

`--healthcheck` 对 `transitioning`/`degraded` 状态刻意返回非零属预期；继续采集其余
证据，不要自动反复重启。

API 侧检查（配置令牌时附加令牌头）：

```bash
BASE=http://127.0.0.1:18082/api/v1
curl -i -sS "$BASE/health"
curl -i -sS "$BASE/cell"
curl -i -sS "$BASE/profile"
curl -i -sS "$BASE/network?iface=eth0"
```

## 2. 现象、检查与处理

### 访问与鉴权

| 现象 | 可能原因 | 检查与处理 |
|---|---|---|
| Web `18082` 无法访问 | 容器停止、端口未发布或宿主地址错误 | `docker ps -a`；检查 `.env` 中 `GSM_BIND_ADDRESS`、`GSM_WEB_PORT`；确认宿主防火墙；重启后 `docker start gsmsystem-uhd4` |
| API `8082` 连接被拒绝 | 独立 API 未开放 | 在根 `.env` 设置 `GSM_EXPOSE_API=true` 并以 `--skip-build` 运行部署脚本，或直接合并 `docker-compose.api.yml`；Web 同源 `/api/v1` 始终在 18082 可用 |
| `401` / `40101` | 需要令牌但缺失或错误 | 发送与 `GSM_API_TOKEN` 匹配的 `Authorization: Bearer TOKEN`；控制台使用 `配置访问令牌`；服务端令牌留空即关闭鉴权 |
| 鉴权行为意外变化 | 修改 `.env` 后容器未重建 | 停止小区后经部署门禁重建，并保持对应的 `.release-revision`；不支持热更新 |
| 浏览器请求被 origin 阻止 | TLS 代理或访问 origin 与配置不一致 | 使用同源局域网访问或设置精确 `GSM_WEB_PUBLIC_ORIGIN`；不要使用任意转发头 |
| 旧 URL 返回 `404` | 2.1 移除了 `/start`、`/stop`、`/ueinfo`、`/sendsms`、`/iptables` 等根路由 | 使用 [API.zh-CN.md](API.zh-CN.md) 中的 `/api/v1/*`；已移除方法返回 `405` |
| 返回 `405` 且带 `Allow` 头 | 该资源不支持此方法 | 查看 `Allow`；例如 `POST /subscribers` 已退役，应使用现有签约/号码接口 |

### 小区启停

| 现象 | 可能原因 | 检查与处理 |
|---|---|---|
| `POST /cell` 返回 `409` | 小区运行/切换中，或另有启动进行 | `GET /cell`；等待切换完成，或先 `DELETE /cell` 再显式重试 |
| `POST /cell` 返回 `422` | 字段缺失/混用或越界 | 查看 `data.errors`；自定义启动需全部九个字段；`arfcns="1"`；频段/c0/lac/ci/mcc/mnc 规则见 [RULES.zh-CN.md](RULES.zh-CN.md) |
| `POST /cell` 返回 `404` | 预设 ID 不存在 | `GET /presets` 或控制台配置预设页；使用前预设必须存在 |
| `POST /cell` 返回 `503` | SDR 不可用、原生依赖缺失或 NAT 设置失败 | 检查 `lsusb`、UHD 设备占用、停止态 NAT 与容器日志；transceiver 占用时不要探测 SDR |
| `POST /cell` 使用 `{}` 返回 `422` | 没有完整有效的存档 | 先用完整参数或预设启动一次，之后 `{}` 复用才可用 |
| 启动卡住后失败 | UHD 接收超时或原生启动失败 | 查看 `openbts.log` 中的 `Receive timeout`、恢复消息或进程错误；见 [UHD-RX-RECOVERY.zh-CN.md](UHD-RX-RECOVERY.zh-CN.md) |
| `cell.state=degraded` | 五个托管进程中仅部分存活 | 对比 `/cell` 中各进程标志并查看对应原生日志；任何恢复前先显式停止小区 |
| 容器重启后小区未启动 | 刻意设置 `restart: "no"` 与显式启动策略 | 先启动容器，再经 API/控制台启动小区 |

### 签约、短信与通话

| 现象 | 可能原因 | 检查与处理 |
|---|---|---|
| `GET /subscribers` 返回 `404` | Asterisk 签约库缺失或不可读 | 检查 `/data/state/asterisk/sqlite3.db` 与 Asterisk 日志；确认卷已挂载 |
| `GET /subscribers` 返回 `409` | 原生行重复或不一致 | 私下检查签约库，修复前先从备份恢复；小区运行时绝不手改 |
| `PUT .../number` 返回 `409` | 号码已绑定到别处或冲突 | 选择唯一测试号码并检查 `/subscribers` |
| `PUT .../number` 返回 `422` | IMSI/号码非法或使用保留码 | 15 位 IMSI；拒绝 `101`、`411`、`111`、`112`、`911`、`2600`、`2602` |
| `connections` 为空 | 尚未观察到注册、SIM/PLMN 错误或注册被拒 | 确认测试 SIM 已制卡、手动选网，并与 `subscribers` 对比；空列表不代表软件崩溃 |
| `connections` 显示 `auth:0` 或 `reject_code:4` | 鉴权/注册未成功 | 对比原生 `SIP_BUDDIES`/`DIALDATA` 与 sipauthserve 日志；仅凭 `reject_code:4` 无法证明 Ki 不匹配 |
| `connections` 显示 `ip:null` | 未观察到手机数据 IP | 单独检查 GPRS/PDP 状态；短信不需要该 IP，不要当作短信或 NAT 故障 |
| `POST /sms` 返回 `422` | 文本不支持或字段错误 | 仅 GSM 默认基本表的安全 ASCII，≤159 字节；禁止中文/UCS-2/引号/反引号 |
| 短信已提交（`202`）但未收到 | 上游接受提交，不存在送达回执 | 检查 `/data/log/smqueue.log`、手机状态与信号/寻呼；使用测试号码并独立确认接收 |
| `GET /sms` 为空 / `session:null` | 容器重建后尚无被识别的小区启动，或尚无消息 | 启动小区（创建新窗口）或检查当前会话；日志与绑定不会删除 |
| 中文短信正文为 `null` | 不支持的 DCS、异常载荷、代理码元/emoji 或身份缺失 | 对照 [SMS-UNICODE.zh-CN.md](SMS-UNICODE.zh-CN.md)；不要从原始字节猜测文本 |
| 短信/长短信显示为多条记录 | 段刻意不重组 | 查看段元数据；这是观察行为，不是送达确认 |
| `GET /calls` 为空 | 无活动通道（空闲时正常） | 发起测试呼叫或使用 `2600`/`2602`；`/calls` 仅当前通道 |
| `GET /calls/history` 返回 `404` 或 `500` | CDR 文件缺失或格式错误/列数不符 | 检查 `/data/log/asterisk/cdr-csv/Master.csv`、Asterisk CDR 模块与磁盘；从备份恢复 |
| 无语音/音频异常 | 射频、信道分配或 SIP 路径问题；API 无法证明 | 运行 `2600` 回声与 `2602` 测试音，检查进程、TCH/SIP 日志；无证据不要盲目调参 |

### 网络与数据业务

| 现象 | 可能原因 | 检查与处理 |
|---|---|---|
| `PUT /network` 返回 `409` | 小区运行/切换中 | 先停止小区；每次显式启动也会补齐规则 |
| `PUT /network` 返回 `503` | iptables 不可用或规则命令失败 | 检查容器权限/网络工具与日志；不要削弱宿主防火墙 |
| `rule_present:true` 但无法上网 | 规则存在不等于转发或 DNS 可达 | 分别检查 `ipv4_forwarding`、GPRS/PDP IP、TUN/DNS 可达与手机 HTTP |
| `PUT` 后 `persisted:false` | 规则位于容器命名空间，属运行态 | 预期行为；下次显式启动会恢复。宿主防火墙重置后在小区停止态重新应用 |
| 升级后 GPRS 被禁用 | 已有原生库保留旧设置 | 新卷默认启用 GPRS，旧卷刻意保留；检查原生 GPRS 配置后显式重启 |
| 数据慢/抖动或通话失败 | 射频/USB 不稳定、信道分配或定时器 | 收集 `journalctl -k`、UHD 日志并先用单台手机测试；见 [OPERATIONS.zh-CN.md](OPERATIONS.zh-CN.md)、[GPRS-RECOVERY.zh-CN.md](GPRS-RECOVERY.zh-CN.md) |

### 时区、卷与数据

| 现象 | 可能原因 | 检查与处理 |
|---|---|---|
| 时间戳相差数小时 | `TZ` 未设置或容器未重建 | 在 `.env` 设置 IANA `TZ` 并重建；话单以 UTC 存储、按项目时区展示；绝不调整宿主时钟 |
| 时区非法/启动失败 | `TZ` 或 YAML 中的 IANA 名称非法 | 改为已安装的 IANA 名称，如 `Asia/Shanghai` 或 `UTC` |
| 预设回退/缺失 | 数据卷不是预期的卷，或 JSON v2 损坏 | 检查 `docker inspect` 挂载与 `/data/presets.json`；恢复备份；删除预设是持久操作 |
| Compose `down -v` 后数据丢失 | 卷已被删除 | 外部 `docker_gsm-data` 归运维所有，绝不使用 `down -v`；仅在验证后恢复 SQLite/CDR 备份 |
| 重建容器后小区自动启动 | 意外的自定义 Compose 覆盖 | 检查 Compose 文件与 `restart`；默认策略为 `"no"`；停止小区并复查覆盖配置 |

## 3. 日志、状态与证据

| 证据 | 位置 | 说明 |
|---|---|---|
| 管理/系统日志 | `/data/log/system.log` | Go 日志；用 `request_id` 关联 |
| 采集的原生 syslog | `/data/log/openbts-syslog.log` | 来自 Go `/dev/log` 采集器 |
| OpenBTS stdout/就绪 | `/data/log/openbts.log` | 追加与轮转；就绪状态取自当前输出 |
| 短信队列观察 | `/data/log/smqueue.log` | 含原生短信观察；私下处理 |
| Asterisk 话单 | `/data/log/asterisk/cdr-csv/Master.csv` | 原生 18 列 CSV，UTC 时间 |
| 内核消息 | `journalctl -k --since '-15 min'` | USB/FPGA/超时线索；可能需要提升读取权限 |
| 配置/预设 | `/data/last_start.json`、`/data/presets.json` | `0600`，私有配置 |
| 原生数据库 | `/data/state/OpenBTS/*.db`、`/data/state/asterisk/sqlite3.db` | 使用 SQLite `.backup` + `PRAGMA quick_check` 备份 |
| 依赖清单 | `/data`、`/usr/local/bin` 与容器配置 | 使用 `docker inspect`/`docker exec` 只读核查 |

日志可能含私有身份与正文；本地查看并在分享前脱敏；禁止上传原始日志、抓包或数据库。

## 4. 安全恢复规则

1. 变更配置、网络规则、签约、SIM/鉴权数据或部署文件前先停止小区。
2. 先保留证据：日志、`GET /cell`、`GET /network`、容器 inspect 输出与时间戳。
3. 不得删除 `/data` 或 `docker_gsm-data` 卷，不得执行
   `docker system prune -a --volumes`，也不得误杀属于其它容器或进程的原生进程。
4. 任何修复前用 SQLite `.backup` 与 `PRAGMA quick_check` 备份原生数据库；验证
   兼容性后再恢复。
5. 若 UHD 接收错误超出有界恢复仍持续，停止小区并检查 USB/FPGA 归属，不要反复
   重启射频。
6. 上报时附：版本/revision、镜像 ID/摘要、Compose 文件与覆盖、`GET /cell`/
   `GET /profile`/`GET /network` 输出、相关脱敏日志、时间戳、请求 ID 与已尝试操作。

## 5. 常见问题

**启动容器会启动小区吗？**
不会；Compose 使用 `restart: "no"`，开机、容器重建或部署都不会自动启动小区，必须
通过 API/控制台显式启动。

**`ready=true` 是否表示小区正常？**
不代表；它只表示五个托管进程存活，射频、入网、短信接收、语音与数据需分别验证。

**为什么 `POST /sms` 返回 `202` 却没收到？**
`202 submitted` 仅表示 OpenBTS CLI 接受请求，不是送达回执；请检查手机、smqueue
日志与信令。

**为什么 `/network` 返回 `persisted:false`？**
MASQUERADE 规则位于容器网络命名空间；每次显式启动小区都会补齐，容器重建后需要新的
启动。

**可以绑定 `101` 或 `2600` 作为签约号码吗？**
不可以；服务短码与保留紧急码会以 `422` 拒绝；实验环境没有真实紧急呼叫。

**重启容器后为什么 `/sms` 为空？**
短信视图只覆盖最近已知的小区启动；管理进程重建后尚未启动时返回 `session:null`，
原始日志与绑定仍在。

**如何修改令牌、时区或 DNS？**
停止小区，在服务器根 `.env` 中修改，仅配置变化时可不重建地应用部署门禁流程；影响
已有卷的 DNS 必须在原生配置中刻意修改。

**不开放 8082 也能使用 Web 端口的 API 吗？**
可以；Web 监听同样提供 `/api/v1` 并使用相同令牌规则；端口隔离不是鉴权边界。

**手机就在电台附近，为什么连接列表为空？**
`/connections` 是易失注册观察，不是在线扫描；请确认 SIM 制卡、选网、射频状态与
sipauthserve 日志。
