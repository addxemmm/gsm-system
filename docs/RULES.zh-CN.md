[English](RULES.md) | [简体中文](RULES.zh-CN.md)

# 使用规则

本文定义 2.1 发布的运行边界。

逐步检查与故障证据请参见 [OPERATIONS.zh-CN.md](OPERATIONS.zh-CN.md)。
导入集合的设置与断言请参见 [Postman 说明](../postman/README.zh-CN.md)。

## 1. 管理面与原生状态

项目自有的管理面完全使用 Go，不包含账号数据库或任务队列。OpenBTS 与 Asterisk 继续使用其
各自的原生 SQLite 状态。

| 状态 | 位置 | 持久性 |
|---|---|---|
| 上次小区参数 | `/data/last_start.json` | 持久，权限 `0600` |
| 用户/默认预设 | `/data/presets.json` | 持久 v2，首次初始化五套默认项，权限 `0600` |
| OpenBTS 数据库 | `/data/state/OpenBTS/` | 持久外部卷 |
| Asterisk 签约库 | `/data/state/asterisk/sqlite3.db` | 持久外部卷 |
| 当前 TMSI 表 | `/var/run/TMSITable.db` | 易失 |
| API/原生日志 | `/data/log/` | 持久并轮转 |
| Asterisk CDR | `/data/log/asterisk/cdr-csv/Master.csv` | 持久 |

配置存档写入使用同目录临时文件、`fsync`、原子重命名与 `0600` 权限。

## 2. 仅使用版本化 API

所有公开路由均位于 `/api/v1` 之下。已退役的根路由有意不再注册；不要为 `/start`、`/stop`、
`/sendsms`、`/setphonenumber` 或 `/iptables` 重新创建包装。

每个响应都使用：

```json
{"code":0,"message":"ok","data":{},"request_id":"REQUEST_ID"}
```

- `code=0` 表示 HTTP 操作成功；请始终检查 HTTP 状态码。
- 仅当配置了 `GSM_API_TOKEN` 时才发送 `Authorization: Bearer TOKEN`。
- JSON 写请求体是一个对象。未知字段以及畸形/尾随 JSON 会被拒绝。
- 关联 `/data/log/system.log` 时使用 `X-Request-ID`/`request_id`。

YAML 加载器同样拒绝未知键和多文档。2.1 发布移除了 `default_*`、`smqueue_seed_path` 和
`max_upload_bytes`；复制的配置必须删除它们。`max_history_bytes` 限制短信/CDR 读取
（默认 8 MiB，允许范围 64 KiB..64 MiB）。

## 3. 小区生命周期

- 2.1 发布仅支持一个 ARFCN：`arfcns="1"`。
- GSM 900：`c0=0..124` 或 `975..1023`；DCS 1800：`512..885`。
- `lac=1..65279` 是软件兼容范围；`ci=0..65535`。
- 首次启动可提交全部必需参数，或使用 `{"preset_id":"0"}` 引用用户创建或默认预设。空的 `{}`
  可复用有效的已保存存档。新卷初始化 ID `"0"`..`"4"`。`preset_id` 与显式字段互斥。
- `DELETE /api/v1/cell` 幂等。停止流程先发 TERM 再发 KILL，以便 Asterisk 刷新 CDR 数据。
- `ready` 表示五个托管服务存活；它**不能**证明射频、手机附着、短信送达或语音质量。
- `state` 为 `stopped`、`transitioning`、`degraded` 或 `running`。

预设 ID 匹配 `^[a-z0-9][a-z0-9_-]{0,63}$`。创建需要 `id`、`name` 和完整有效的 `params`；
`description` 可选，省略时存为空字符串。更新会替换 `name`、可选 `description` 和完整
`params`，而路径 ID 保持不可变。
预设 CRUD 只修改 `/data/presets.json`：它绝不会更改、启动、停止或重启当前小区；删除已使用的
预设也不会影响运行中的小区和上次存档。

默认预设矩阵（全部还包含 `arfcns/lac/ci="1"`、`network="eth0"`）：

| ID | name / short_name | band | c0 | mcc | mnc |
|---|---|---:|---:|---:|---:|
| `"0"` | `addx` | `1800` | `540` | `001` | `01` |
| `"1"` | `ChinaMobile` | `900` | `55` | `460` | `00` |
| `"2"` | `ChinaMobile` | `1800` | `540` | `460` | `00` |
| `"3"` | `ChinaUnicom` | `900` | `70` | `460` | `01` |
| `"4"` | `ChinaUnicom` | `1800` | `668` | `460` | `01` |

一次性 v1→v2 迁移仅补齐缺失的默认 ID；它绝不会覆盖这些 ID 下已有的用户记录。v2 写入后，
对任何默认项的编辑或删除都具有权威性，不会重新生成。损坏或不支持存储会封闭失败。

## 4. 连接、签约与号码

`GET /connections` 是当前/易失附着状态的视图。
`GET /subscribers` 是持久签约库。两者不可互换。
号码更新限定于单个签约用户：

```text
GET    /api/v1/subscribers/{imsi}
PUT    /api/v1/subscribers/{imsi}/number
DELETE /api/v1/subscribers/{imsi}/number
```

SIM 必须在外部制卡，并且必须存在于原生签约库中。绑定会在事务中更新相关原生记录；解绑会移除
号码路由，但不会擦除或重写 SIM。绝不要把生产 IMSI 用于破坏性测试。请使用专用的测试 SIM/IMSI，
并保留数据库备份。

不要绑定 `111`、`112` 或 `911`。该隔离拨号计划没有 PSTN 连接，也不保证真实紧急呼叫。

## 5. 短信与通话

短信提交有意比“支持 GSM-7”更窄：

- 仅安全 ASCII 与 GSM 默认基本表的交集；
- 最多 159 字节（上游 CLI 会追加一个空格）；
- 不支持 UCS-2/中文、扩展表字符、单引号/双引号或反引号；
- `202 sms submitted` 仅确认上游队列提交，绝不表示手机送达。

`GET /calls` 报告 Asterisk 活动通道。其计数是当前返回的通道数，不是生命周期通话计数。
`GET /calls/history` 解析真实的 Asterisk CSV CDR；它不会合成通话。

## 6. 网络配置

- `GET /api/v1/network?iface=eth0` 检查托管的 MASQUERADE 规则。
- `PUT /api/v1/network {"iface":"eth0"}` 幂等地应用该规则。
- `network`/`iface` 指定容器内接口。在默认 Compose bridge 下是 `eth0`，而不是 `ens33` 之类
  的宿主机网卡。
- 成功响应报告 `persisted:false`：该规则属于运行态，宿主机防火墙/网络重置后必须重新应用。
- `ipv4_forwarding` 是只读的 `true|false|null` 观察值。API 不修改 sysctl，仅有 `rule_present`
  也不能证明转发可用。
- 接口名作为 argv 传入并经过校验，绝不插值到 shell 中。

## 7. 日志

Go 仅在其能安全拥有的 socket 路径上绑定 `/dev/log`；它不会覆盖活动 socket 或普通文件。它将
消息路由到 `smqueue.log`、`openbts-syslog.log` 和 `system.log`，权限均为 `0600`，达到 16 MiB
时轮转并保留一份 `.1` 备份。OpenBTS 启动标准输出/就绪信息仍保留在 `openbts.log`。

## 8. 变更纪律

- API 变更必须同步更新 `docs/API.md`、`docs/api/openapi.yaml`、Postman 以及
  `internal/contract` 测试。
- `go test ./...` 与 `go vet ./...` 是开发机检查。
- Docker 镜像构建、镜像冒烟测试、小区启动和射频验收仅在 SDR 主机执行。
- 请重新导入当前 Postman 集合，并使用已配置环境或示例模板。旧的 `enable_mutations` 与
  `enable_rf_start` 值会被忽略，可以删除。`token` 仍为可选。
- 只读检查仅运行只读分组。在小区启动分组中只启动一个预设/自定义请求，并逐个发送写操作。
  绝不运行整个集合：启动、删除和短信在没有额外开关时就会真实执行。
- 小区启动 JSON 校验与 Console 原因说明仍然保留。`verify_factory_defaults` 是独立的响应断言，
  绝不控制是否发送请求。
- 绝不提交真实 IMSI、号码、令牌、IP、PCAP、日志或数据库。
