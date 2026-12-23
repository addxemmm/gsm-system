[English](MIGRATION.md) | [简体中文](MIGRATION.zh-CN.md)

# 迁移到 2.1

## 1. 变更内容

| 之前 | 2.1 | 需要执行的操作 |
|---|---|---|
| 项目自有的 Flask/Python 管理面 | 单一 Go 二进制 | 移除旧运行时与包装 |
| 根路径 `/start`、`/stop`、`/ueinfo` 等 | `/api/v1` 资源 | 更新所有客户端 |
| 混杂的“UE/签约用户”语义 | `/connections` + `/subscribers` | 区分易失资源与持久资源 |
| 设置号码的动作端点 | `PUT/DELETE .../{imsi}/number` | 将号码建模为资源 |
| 短信成功看起来像最终结果 | HTTP `202`、`sms submitted` | 在该确认之外跟踪送达 |
| 追加式 iptables 规则 | `GET/PUT /network`，幂等 | 改用 PUT，宿主重置后重新应用 |
| 多份 Docker 定义/标签 | 一份 Dockerfile/Compose；版本化标签 | 使用发布脚本 |
| 数字运营商预设/默认字段 | 持久化 `/api/v1/presets`，默认项 `"0"`..`"4"` | 删除弃用 YAML 键；核验/编辑 v2 预设 |

UHD 仍将 Python/Mako 作为上游的**构建期**依赖。OpenBTS、Asterisk 与 UHD 并未用 Go 重写。
只有项目自有的管理面是纯 Go。

## 2. API 客户端迁移

| 已移除 | 替代 |
|---|---|
| `POST /start` | `POST /api/v1/cell` |
| `POST /stop` | `DELETE /api/v1/cell` |
| `POST /ueinfo` | `GET /api/v1/connections` |
| `POST /smsinfo` | `GET /api/v1/sms` |
| `POST /sendsms` | `POST /api/v1/sms` |
| `POST /setphonenumber` | `PUT /api/v1/subscribers/{imsi}/number` |
| `POST /getconfig` | `GET /api/v1/config` |
| `POST /allconfig` | `PATCH /api/v1/config` |
| `POST /iptables` | `PUT /api/v1/network` |
| `GET /healthz`、`/status`、`/profile` | 版本化的 `/api/v1/health`、`/cell`、`/profile` |
| 旧预设 ID/根预设路由 | `GET/POST /api/v1/presets`、`GET/PUT/DELETE /api/v1/presets/{id}` |

收到 `405` 时不要重试旧方法；请更新客户端。根路径有意返回 `404`。

`PATCH /api/v1/config` 现在在 API 边界原子更新一个映射：

```json
{"values":{"GSM.Identity.ShortName":"LAB","GSM.Radio.Band":"900"}}
```

仅 `API.md` 中列出的八个无线/标识键可写；`Control.LUR.*` 等任意原生键返回 `422`。
旧的 `{name,value}` 请求体会被拒绝。

## 3. 配置迁移

2.1 的 YAML 加载器拒绝未知键和多个 YAML 文档。部署前，请从复制/自定义配置中移除以下已退役
字段：

- `default_arfcns`、`default_c0`、`default_band`、`default_mcc`、`default_mnc`、
  `default_lac`、`default_ci`、`default_short_name`、`default_network`；
- `smqueue_seed_path`；
- `max_upload_bytes`。

使用 `max_history_bytes` 限制短信/CDR 日志读取。其默认为 `8388608`（8 MiB），接受范围为
`65536..67108864`。已移除的 `default_*` 字段与 2.1 之前 YAML 回退行为绑定，仍然无效。独立的
v2 预设库初始化 ID `"0"`..`"4"`；首次启动可以引用其中之一、其他用户预设，或提交完整有效的
配置。

用户预设存放在 `/data/presets.json`；独立的上次启动存档仍为 `/data/last_start.json`。现有
已保存存档或手动迁移的预设必须将必需的 `network` 设为**容器**接口 `eth0`，而不是 `ens33`
之类的宿主机网卡。请先停止射频，再原子更新持久化 JSON。

### 预设库 v1→v2

首次读取有效的版本 1 `/data/presets.json` 时，服务仅添加缺失的默认 ID 并原子写入版本 2。
`"0"`..`"4"` 下已有的用户项优先，绝不会被覆盖。版本 2 具有权威性：之后的用户编辑或删除
（包括删除默认项）在重启后保留，不会重新播种。无效/损坏版本、I/O 失败，或会导致条目超过
256 条的迁移都会封闭失败，且不覆盖源文件。

## 4. 备份原生状态

在重建旧容器之前，停止小区并暂停管理写入。对 OpenBTS、sipauthserve、smqueue 和 Asterisk 使用
SQLite `.backup`；如果存在 `Master.csv` 也一并复制。对每个数据库执行 `PRAGMA quick_check`。
完整命令步骤参见 [`DEPLOY.zh-CN.md`](DEPLOY.zh-CN.md)。

迁移期间绝不要删除 `docker_gsm-data`。

## 5. 部署固定运行镜像

```bash
cd ~/gsm-system
docker volume inspect docker_gsm-data >/dev/null
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live
```

脚本仅构建 `gsm-system:2.1`，并将 12 位源码修订记录在 OCI/二进制元数据中。只有在容器、HTTP
和二进制健康校验全部通过后，才会移除被取代的 GSM 运行对象和未使用的构建缓存。验收后，仅
保留活动的 `gsm-system:2.1` 镜像；停止的 GSM 回滚容器会被移除，而外部业务数据卷继续保留。

## 6. 按顺序验收

1. 在开发检出上运行 `go test ./...` 与 `go vet ./...`。
2. 在服务器端运行无射频的隔离镜像冒烟测试。
3. 检查 `GET /api/v1/health`、`/cell`、`/profile`、`/network`。
4. 启动一个合法测试小区并检查 `state`、`ready`、`sms_ready`、`voice_ready`。
5. 接入专用测试 SIM；对比 `/connections` 与 `/subscribers`。
6. 绑定测试号码；提交安全 ASCII 短信；另行核实接收。
7. 进行双向通话；对比活动通道与 `/calls/history` CDR。
8. 停止小区，并在重建后验证日志/CDR/数据库持久化。

步骤 1–2 以及步骤 3、8 中适用的非射频部分已于 2026-09-08 通过。本地 Asterisk bridge 测试
夹具也在没有 SIP、手机或射频的情况下验证了通话 API 和真实的 18 列 `ANSWERED` CDR。步骤 4–7
以及步骤 8 中的手机/射频部分仍待完成。

## 7. 当前保留策略

不再保留旧镜像或停止的回滚容器。未来恢复时应有意选择源码修订，并重新部署当前版本。外部
`docker_gsm-data` 卷仍归运维持有，不得删除。

原审计记录仅作为历史上下文保留：[`AUDIT-2026-09.md`](AUDIT-2026-09.md)。
