[English](QUICKSTART.md) | [简体中文](QUICKSTART.zh-CN.md)

# 2.1 快速开始

> Docker、SDR 与射频命令仅在 SDR 服务器执行。2.1 管理面已部署并通过非射频验收；射频与
> 真机验收仍待完成。

前置条件：Ubuntu 22.04、Docker Compose、USB3 连接的 B210、Web 端口 `18082`（可选独立 API
`8082`）、外部 `docker_gsm-data` 卷，以及已在外部制卡的测试 SIM。替换所有占位符；绝不提交真实
IMSI、号码、令牌或主机地址。

## 1. 部署但不发射

按 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 设置仓库根 `.env`：`GSM_API_TOKEN` 留空关闭鉴权；
非空则启用。
先按 DEPLOY.md 所述同步已提交源码。全新服务器还需要固定版本的上游依赖；未提交的工作区改动
不会被部署。

```bash
cd ~/gsm-system
docker volume inspect docker_gsm-data >/dev/null || docker volume create docker_gsm-data
./scripts/prefetch_vendor.sh
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live
```

容器创建不会启动小区。先检查非射频状态：

```bash
BASE=http://HOST:18082/api/v1 # Web 同源 API
AUTH="" # 或：AUTH="Authorization: Bearer TOKEN"
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/health"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/cell"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/profile"; echo
```

`health.data.ok=true` 表示 HTTP 进程健康。`cell.data.ready=true` 表示五个托管进程全部存活；
两者都不能证明射频、附着、短信送达或语音质量。

现在每次显式小区启动都会在射频拉起前检查/修复运行时 NAT 规则。也可在停止态提前检查并应用，
用于诊断：

```bash
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/network?iface=eth0"; echo
curl -fsS -X PUT "$BASE/network" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"iface":"eth0"}'
```

预期 `persisted:false`：规则本身仅为运行态，但预设、自定义与上次存档启动都会在缺失时自动恢复。
规则设置失败会在射频拉起前返回 503。

## 2. 启动一个合法测试小区

确认天线、允许的频段/信道、射频切断路径以及容器接口。默认 Compose bridge 下，必需的
`network` 是 `eth0`（不是 `ens33` 之类的宿主机网卡）。首次启动可使用完整配置：

```bash
curl -fsS -X POST "$BASE/cell" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' \
  -d '{"arfcns":"1","c0":"C0","band":"1800","mcc":"MCC","mnc":"MNC","lac":"LAC","ci":"CI","short_name":"LAB","network":"eth0"}'
```

- `arfcns` 必须恰为 `"1"`。
- GSM 900 `c0`：`0..124` 或 `975..1023`；DCS 1800：`512..885`。
- `lac`：`1..65279`；`ci`：`0..65535`。
- 也可以检查五套默认项，并在确认其频段/信道适用于实验室后显式启动默认项 `"0"`（`addx`）：

```bash
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/presets"; echo
curl -fsS -X POST "$BASE/cell" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"preset_id":"0"}'
```

  ID `"0"`..`"4"` 依次为 `addx`、两套 `ChinaMobile` 和两套 `ChinaUnicom` 预设（以 ID/频段区分）；
  全部使用 `arfcns/lac/ci="1"` 及容器 `network="eth0"`。精确的 band/C0/MCC/MNC 矩阵见
  [API.zh-CN.md](API.zh-CN.md)。
- 如需在不修改或删除默认项的情况下添加独立的用户测试样本：

```bash
curl -fsS -X POST "$BASE/presets" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' \
  -d '{"id":"lab-900","name":"Lab 900","description":"Indoor fixture","params":{"arfcns":"1","c0":"55","band":"900","mcc":"001","mnc":"01","lac":"1","ci":"1","short_name":"LAB","network":"eth0"}}'
```

  仅预设 CRUD 本身绝不会启动或重配小区。
- 之后的 `POST /cell` 使用 `{}` 会复用已保存的上次存档。它既不会补齐部分请求体，也不会回退到
  默认预设。

```bash
curl -fsS -X POST "$BASE/cell" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{}'
```

轮询 `GET /cell`；预期 `state=running`、`ready=true`，并分别检查 `sms_ready`/`voice_ready`。

### Postman：二选一启动

重新导入当前集合，然后使用你配置的环境或 **gsm-system 2.1 example** 模板，确认 `baseUrl` 指向
该主机，并仅在启用鉴权时设置可选的 `token`。打开 **Cell start** 分组，只对其中一个请求点击
**Send**。

- **POST /cell — Preset**：默认 `start_preset_id=0`；可替换为任何已存储的预设 ID。
  `default_preset_id` 仅用于只读默认查询，`preset_id` 仍是预设 CRUD 使用的样本。
- **POST /cell — Custom**：必须提供全部变量：
  `arfcns=1`、`band=1800`、`c0=540`、`mcc=001`、`mnc=01`、`lac=1`、`ci=1`、
  `short_name=addx`、`iface=eth0`。

启动前置检查仍会在 Console 中说明未解析变量、空或混合 JSON 正文，以及不完整的自定义正文，并在
发起任何射频请求之前跳过无效启动。没有启用开关：**Send** 会直接发送有效请求。旧的
`enable_mutations` 与 `enable_rf_start` 环境值可以删除或保留，因为它们已被忽略。

不要运行整个集合：启动、删除和短信请求都有真实效果。`verify_factory_defaults` 是独立的响应
断言选项，不影响发送。

已发送的启动最长可能需要 90 秒。之后发送 `GET /cell` 并检查 `state`、`ready`、`sms_ready` 和
`voice_ready`。API 也支持用 `{}` 复用有效的已保存配置，但那与预设/自定义不同，也不是预设覆盖。

## 3. 连接与签约

手动选网并附着后：

```bash
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/connections"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/subscribers"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/subscribers/IMSI"; echo
```

`connections` 是易失的注册/TMSI 观察，可能为空或包含被拒绝的尝试；它不是已准入或在线设备列表。
`subscribers` 是持久的 Asterisk 签约库。在 2.1 滚动升级期间，连接行可能额外包含可空整数 `auth`
与 `reject_code` 字段。这些值直接来自原生记录：AUTH 为 `0=未授权`、`1=Registrar 授权`、
`2=开放注册` 或 `3=失败时开放`，任何记录值都不是实时在线指示。`reject_code:4` 单独不能确定
唯一原因，也不能证明 Ki 不匹配。`auth:0` 表示鉴权尚未成功，仅凭拒绝码 4 也不能断定 Ki 错误。

`ip:null` 表示未观察到手机分组数据地址；它不能证明 NAT 失败。该地址仅在 GPRS 与 PDP/SGSN 建立
就绪后才会出现，而短信使用信令，不依赖它。广播 PLMN `001/01` 不是 IMSI 前缀白名单：`001/11`
测试 SIM 可以尝试手动选网，但仍须满足当前准入策略。严格 Registrar 模式要求匹配签约与鉴权；
开放注册则需要显式匹配规则，空规则不会启用它。
自动选网也可能选择允许的漫游网络，而不仅仅匹配 IMSI 前缀；参见 TS 23.122
[4.4.3.1.1/4.4.3.1.2](https://www.etsi.org/deliver/etsi_ts/123100_123199/123122/18.11.00_60/ts_123122v181100p.pdf)。

仅在受控写操作窗口内绑定唯一的测试号码：

```bash
curl -fsS -X PUT "$BASE/subscribers/IMSI/number" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"number":"NUMBER"}'
```

Asterisk 更新是事务性的。`tmsi_projection` 为尽力而为，可能为 `updated`、`not_present`、
`unavailable` 或 `failed`；它不会回滚权威绑定。

## 4. 短信与语音

```bash
curl -fsS -X POST "$BASE/sms" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' \
  -d '{"imsi":"IMSI","sender":"NUMBER","text":"hello"}'
# HTTP 202, data.status == "submitted"

curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/sms"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/calls"; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/calls/history"; echo
```

`POST /sms` 最多接受 159 字节，取自文档化的安全 ASCII 与 GSM 默认基本表交集。它会拒绝 UCS-2/
中文、扩展表字符、引号和反引号。HTTP `202` 表示已通过 OpenBTS CLI 直接提交，不代表已送达，
也不是通过 API 自有的 `smqueue` 任务排队。

`GET /sms` 是另一条路径：打补丁后的 smqueue 观察支持 BMP UCS-2 中文。不支持的编码、畸形数据
以及缺失的历史文本可能保持 `null`；长短信按片段观察，不做重组。结果使用
`scope=current_start`：停止会冻结窗口，下一次已接受的启动会创建新窗口，管理进程重建后在启动前
保持 `session:null`。日志与号码绑定不会被删除。默认时区为 `Asia/Shanghai`，可在重建前通过
根 `.env` 的 `TZ` 自定义。

互拨前，拨打 **2600** 测试回声（最长 60 秒，按 `#` 退出），拨打 **2602** 测试测试音（最长
30 秒）。这些内置服务号码无需签约绑定。路由/模块测试通过不能证明射频音频正常；如果它们失败，
请在修改对端路由前检查射频/信道/SIP 证据。
参见[操作手册](OPERATIONS.zh-CN.md)和 [Postman 说明](../postman/README.zh-CN.md)。

正常欢迎消息设置为空时不会提交任何短信。`WELCOME_SENT` 是原生调度标记，不是电话号码，也不是
送达证明。

`GET /calls` 列出当前 Asterisk 通道。`/calls/history` 读取以 UTC 存储的真实 Asterisk CSV CDR
行，并按配置的项目时区展示；两个端点都不会创建合成通话。

## 5. 网络与停止

```bash
curl -fsS -X DELETE "$BASE/cell" ${AUTH:+-H "$AUTH"}; echo
curl -fsS ${AUTH:+-H "$AUTH"} "$BASE/network?iface=eth0"; echo
curl -fsS -X PUT "$BASE/network" ${AUTH:+-H "$AUTH"} \
  -H 'Content-Type: application/json' -d '{"iface":"eth0"}'
```

停止是幂等的，并先发送 TERM 再发送 KILL，以便 Asterisk 有时间刷新 CDR 数据。只有停止后，网络
`PUT` 才是幂等且有效的；`persisted:false` 表示宿主机/防火墙重置后必须重新应用托管的 iptables
规则。`ipv4_forwarding` 是只读的（`true|false|null`）；API 不修改 sysctl，仅有 `rule_present`
不能证明转发可用。运行中的小区必须先通过 DELETE 停止，再执行网络 GET/PUT；否则 PUT 返回
`409`。

## 故障排查

| 现象 | 检查 |
|---|---|
| `40101` | 配置匹配的 Bearer `TOKEN`，或在服务器令牌为空时省略鉴权 |
| `40901` | 配置/网络写操作前先停止小区；不要重复启动 |
| `41201` | 检查 `sms_ready`、`voice_ready` 或所需的原生进程状态 |
| `42201` | 检查 `data.errors`；核对射频范围、IMSI、号码、短信字符集和接口 |
| `50301` | 在 SDR 主机上检查所指原生依赖；不要从健康状态推断射频成功 |
| 连接行 `auth:0` | 鉴权尚未成功；对比持久 `SIP_BUDDIES`/`DIALDATA` 行与 `sipauthserve` 日志；不要把这些行当作已准入手机 |
| `reject_code:4` | 关联原生日志与签约配置；该码单独不能证明 Ki 不匹配 |
| `ip:null` | 在检查健康 NAT 规则之外，另行检查 `GPRS.Enable` 与 `SGSN.IPs=`/PDP 就绪状态；短信不依赖该 IP |
| 连接为空 | 等待/手动选择测试网络；对比持久签约记录 |
| 短信未收到 | `202` 与 `WELCOME_SENT` 不是送达证据；检查 `/data/log/smqueue.log` 和手机状态 |
| 无 CDR | 核验 `/data/log/asterisk/cdr-csv/Master.csv`、CDR 模块以及已完成的通话 |

只读检查仅运行 **Read-only** 分组。**Mutations** 下的每个请求请单独发送；小区启动仍不包含
自动射频验收。

仅管理面的预设 CRUD/错误冒烟测试（不发送有效小区启动，也不发射射频）请在开发检出上运行。脚本
从 `GSM_API_TOKEN` 读取可选令牌，并在 `finally` 中清理其唯一测试样本：

```powershell
.\scripts\tests\presets_smoke.ps1 -BaseUrl http://HOST:18082/api/v1
```

该脚本仅验证预设 CRUD 以及 `409/404/422`；它不会发送有效小区启动。

仅在 Ubuntu SDR 服务器上，可在无射频硬件且不暴露宿主机端口的情况下检查已构建镜像：

```bash
./scripts/tests/test_presets_image.sh IMAGE
```

该脚本使用隔离的临时卷，不发布端口，不授予 USB 或特权访问，并用 `/bin/false` 模拟 UHD 检测器。
它覆盖五套精确默认项、可选说明的 CRUD、重启持久化、v2 中删除后不重生，以及两条预设/显式启动
路径在预期 `503 no hardware` 处停止，随后清理。该 Docker 脚本仅在 Ubuntu SDR 服务器执行；
使用隔离临时卷、不发布端口、不授予 USB/特权访问，两条启动路径都在无硬件阶段停止，不发射。
