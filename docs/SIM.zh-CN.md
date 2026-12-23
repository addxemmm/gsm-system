[English](SIM.md) | [简体中文](SIM.zh-CN.md)

# SIM 与签约

2.1 发布没有写 SIM 的接口。SIM 在外部制卡；API 只暴露不涉及密钥的身份/号码状态。Ki 及其他
鉴权材料绝不返回。

## 状态模型

| 资源 | 来源 | 含义 |
|---|---|---|
| `GET /api/v1/connections` | 易失的 `/var/run/TMSITable.db` 加实时 CLI 观察 | 当前观察到的附着数据；不是持久的在线/离线判定 |
| `GET /api/v1/subscribers` | 持久的 Asterisk `sqlite3.db` | 已制卡身份与权威号码绑定 |
| `GET /api/v1/subscribers/{imsi}` | 持久的 Asterisk `sqlite3.db` | 单条签约；`number` 可能为 `null` |

持久数据库位于 `/data/state/asterisk/sqlite3.db`，并以原生路径暴露给 Asterisk。TMSI 数据库是
易失的，可能不包含已断开的签约用户。

### 解读注册证据

TMSI/SGSN 行是原生注册活动的观察值，不是已准入或在线的设备列表。在 2.1 滚动升级期间，新增的
`auth` 与 `reject_code` 连接字段是可选的，存在时为可空整数。它们保留原生记录值，而不是计算
新状态：`0=未授权`、`1=Registrar 授权`、`2=开放注册`、`3=失败时开放`。它们都不是实时在线的
保证。`reject_code:4` 有多种可能的注册失败原因，不能单独证明 Ki 不匹配。

一个合成的脱敏诊断模式可能类似：

```text
GPRS.Enable=0
SGSN.IPs=
connections: 3 synthetic source rows; each has native TMSI absent, number=null, ip=null, auth=0, reject_code=4
SIP_BUDDIES rows=0; DIALDATA rows=0
sipauthserve: repeated IMSI unknown
network: rule_present=true; ipv4_forwarding=true
```

此模式表示观察到被拒绝的注册尝试，且持久签约表为空；它并不表示三台手机已准入。`ip:null`
同样与健康的 NAT 兼容：手机分组数据地址仅在 GPRS 启用且 PDP/SGSN 建立成功后才出现。短信使用
GSM 信令，不依赖该手机数据 IP。解析器从固定的原生号码列读取 `number`，从 `SGSN.IPs=` 读取
分组数据 IP；`WELCOME_SENT 1` 之类的调度标记绝不能被当成电话号码 `1`。

小区 PLMN（例如 `001/01`）是广播的 MCC/MNC，不是 IMSI 前缀白名单。归属 PLMN 占位为
`001/11` 等不同值的 SIM 可以尝试手动选网，但仍须满足当前准入策略。在严格 Registrar 模式下，
这意味着匹配签约与鉴权；显式开放注册规则是另一种策略，空匹配规则不会启用它。自动选网并不
限于精确的 IMSI 前缀匹配，也可能选择允许的漫游网络。参见 3GPP/ETSI TS 23.122 自动与手动选网
条款 [4.4.3.1.1 和 4.4.3.1.2](https://www.etsi.org/deliver/etsi_ts/123100_123199/123122/18.11.00_60/ts_123122v181100p.pdf)。

配置的欢迎消息为空时不会触发正常欢迎短信提交。`WELCOME_SENT` 只是原生调度标记，不是送达
证据。API HTTP `202` 同样表示已提交而非已送达；请另行核实手机收件。

容器启动时，镜像仅将两种已知的旧正常/开放注册欢迎默认文案（旧 addx IMSI 前缀与上游测试网络
IMSI 前缀）迁移为简短的 `101`/`411` 操作提示。运营者编写的文本以及有意留空的值保持不变。这
不会清除已有的 `WELCOME_SENT` 标记，也不证明手机已收到。

此 LUR 欢迎短信与成功完成 `101` 号码注册后发送的 `SC.Register.Msg.WelcomeA/B` 回复相互独立；
后者存放在 smqueue 数据库中，不受 `GET/PATCH /api/v1/config` 管理。

## 开放注册部署后重新接入

临时身份附着死锁以及显式启动时自动修复 NAT 的说明见
[GPRS-RECOVERY.zh-CN.md](GPRS-RECOVERY.zh-CN.md)。

在此固定版本的 OpenBTS 构建中，内置 SGSN/GGSN 会解析 APN，但不按 APN 选择或拒绝路由，并分配
IPv4 地址。请按如下配置手机：

| 设置 | 值 |
|---|---|
| APN | `internet`（常用标签，不是准入白名单） |
| APN 类型 | `default` |
| APN 协议及漫游协议 | IPv4 |
| 用户名/密码 | 留空 |
| 认证 | 无 |
| 手机 APN 中的 MCC/MNC | 保持由 SIM 得出的值 |
| 移动数据、数据漫游 | 为该测试 SIM 开启 |

本实现处理 IPCP DNS 选项，不处理 PAP/CHAP 凭据。请确认 `GGSN.DNS` 指向手机可达的上游 DNS
服务器，而不是 Docker 解析器 `127.0.0.11` 或宿主机回环桩。该地址还必须通过原生 GGSN 防火墙
策略。
实现依据：固定版本 `SGSNGGSN/GPRSL3Messages.cpp`、`SGSNGGSN/Ggsn.cpp`、
`SGSNGGSN/miniggsn.cpp`。

### 新卷分组数据默认值

仅在创建新的 OpenBTS 数据库时，启动会设置 `GPRS.Enable=1`、`GPRS.Channels.Min.C0=2`、
`GPRS.Channels.Min.CN=0`，并从 `GSM_GPRS_DNS`（默认 `1.1.1.1`）初始化 `GGSN.DNS`。请在首次
初始化前将该环境值设为可达的上游 IPv4 DNS 服务器。回环与非单播值会被拒绝。现有卷保留其全部
GPRS/DNS 配置，包括主动设置的 `GPRS.Enable=0`；之后更改环境变量不会覆盖该数据库。启用这些
默认值并不证明 PDP、DNS 或互联网流量成功；容器转发/NAT 与真机验收是独立的检查。

### 现代手机 GMM 附着兼容

镜像对固定版本的 `SGSNGGSN/GPRSL3Messages.cpp` 应用 `0004-gmm-optional-tv-ies.patch`。
可选 IE 解析器现在会消费单八位组的 `C-`、`D-`、`E-` 和 `F-` TV 字段，而不会读取不存在的
TLV 长度；它还会阻止 MBMS 上下文状态落入 classmark 解析。截断的 TLV 仍视为错误，只提供诊断
元数据，而不是包含身份的完整帧。这些字段格式定义于
[TS 24.008, 表 9.4.1](https://www.etsi.org/deliver/etsi_ts/124000_124099/124008/19.05.00_60/ts_124008v190500p.pdf)，
兼容性问题报告于[上游 PR 9](https://github.com/RangeNetworks/openbts/pull/9)。

2026-09-08 的只读检查发现反复出现 `Premature end of GPRS GMM message type 1 AttachRequest`
错误，而当时 GPRS、TUN 路由、转发和 NAT 已经启用。该源码缺陷符合这一故障模式，但未能捕获
具体手机 IE；它并不是对所有已观察失败的确认解释。构建器使用带检查的帧适配器隔离编译并运行
实际的可选 IE 方法。该回归不是完整的 GMM 附着或手机上网测试。部署后请验证新的分组附着、
PDP 分配的 IP、双向 TUN/NAT 计数、DNS 和手机 HTTP。

1. 在小区停止时，核对持久化的注册/GPRS 设置，并在容器重建后应用
   `PUT /api/v1/network` 与 `{"iface":"eth0"}`。
2. 使用预设请求或完整自定义参数启动，然后在测试手机上启用 2G，必要时手动选择测试 PLMN。
3. 通过切换飞行模式重新附着。新接受的开放注册观察通常具有 `auth:2`；这不是持续在线的保证。
   在分组附着与 PDP 激活成功前，`ip` 保持 null。
4. 在手机上验证欢迎短信，然后发送一条手动测试：

   ```http
   POST /api/v1/sms
   Content-Type: application/json

   {"imsi":"IMSI","sender":"101","text":"hello"}
   ```

   将 `IMSI` 替换为自有测试 SIM 的 15 位身份。验收证据是手机收到，而不是 `202`。直接按 IMSI
   寻址的 MT 短信不要求先绑定接收号码或数据 IP。
5. 容器重建后的空 TMSI 种子允许一次新的欢迎尝试；仅更改欢迎正文不会清除 `WELCOME_SENT`。
   开放注册准入不会创建持久签约或号码路由。

如果 OpenBTS/transceiver 以 `UHD: Receive timed out` 退出，请停止小区并检查 USB 直通/UHD
日志。管理容器健康并不能解决该射频故障。

2026-09-08 操作者已确认手机注册及短信收发正常。来电号码显示与分组数据/DNS/互联网流量仍是
独立的真机验收项。仅管理面、数据库、解析器和容器健康检查不能关闭它们。

## 绑定号码

### 通过手机短信绑定

向短码 **101** 回复一个 **7–10 位**号码，例如 `10000001`。原生 smqueue 的该入门流程会创建
持久签约/路由行。重复发送同一号码可再次请求确认；已绑定 SIM 发送不同号码不会静默替换绑定。
向 **411** 发送诸如 `info` 的短 ASCII 消息可查询系统/号码信息。改号请使用下方 API。

原生短码的长度策略与 API 的 2–15 位更新策略不同。号码被占用和无效输入的响应是原生短信回复，
而不是 HTTP 响应。请等待手机收件，并检查 `/api/v1/subscribers` 以核实权威绑定。
`connections.number_source` 标识显示的号码来自签约库还是易失 TMSI 回退。

对于单容器部署，Asterisk 必须接受来自 `127.0.0.1` 的 OpenBTS 联系人。镜像附带默认拒绝的
联系人 ACL，仅允许这个 IPv4 回环地址；外部联系人和访客呼叫仍受限制。`101` 之后的 Asterisk
`603`/联系人 ACL 失败可能发生在号码行插入**之后**；不要仅因未收到确认就删除或重建这些记录。

本原生构建中欢迎短信内容限于简短的 ASCII 指令。配置的消息后面会追加原生 IMSI 标记；避免重复
“Your IMSI is IMSI”。更改配置不会改变历史欢迎消息，`WELCOME_SENT` 也不是送达回执。

```http
PUT /api/v1/subscribers/IMSI/number
Content-Type: application/json

{"number":"NUMBER"}
```

- `IMSI` 必须恰为 15 位十进制数字；该签约用户必须已存在于所需的两个 Asterisk 签约表行中。
- `NUMBER` 为 2–15 位十进制数字，且在两个原生表中必须唯一。
- `111` 保留给本机语音信箱应用；`112` 与 `911` 为保留紧急号码，不能绑定为签约号码。
- 两条 Asterisk 记录在一个 SQLite 事务中更新。号码冲突返回 HTTP `409`；注册不存在返回 `404`。
- 响应包含 `binding_consistent` 与 `tmsi_projection`。TMSI 更新是尽力而为的投影：
  `updated|not_present|unavailable|failed`。

本实验拨号计划不提供 PSTN 互联，也不保证真实紧急呼叫。保留码处理仅用于防止误分配签约号码。

## 来电号码显示

实时的 `phones` 条目和 `from-openBTS` 都会先根据 `chan_sip` 解析出的配置 peer 初始化主叫身份，
再通过 ODBC 查询其绑定号码。主叫控制的 `P-IMSI`/显示名头不是签约查询键。只有有效的 2–15 位
数字映射才会替换主叫 ID 和 CDR 身份；未知 peer 或无效/空映射保留原值。出局手机路径不再用空的
CDR 字段覆盖主叫 ID。

`scripts/tests/test_callerid_image.sh` 使用隔离的 Asterisk Local 通道与合成签约数据测试该
解析器，不使用射频或现网数据库。这不能替代手机到手机的来电号码验收。

## 解绑号码

```http
DELETE /api/v1/subscribers/IMSI/number
```

解绑会在事务中清除号码/路由字段。它不会删除签约用户、重写 SIM，也不意味着当前附着的设备已经
离网。

## 安全流程

1. 使用 SQLite `.backup` 备份 `/data/state/asterisk/sqlite3.db`。
2. 使用专用的占位/测试 IMSI，以及签约库中不存在的号码。
3. 在 `PUT` 前后对比 `GET /subscribers/{imsi}`。
4. 仅将 `GET /connections` 视为观察值。
5. 测试语音/短信，并另行核实送达。
6. 完成后使用 `DELETE .../number` 移除测试绑定。

Postman 绑定/解绑请求点击 Send 即直接执行；无需额外的客户端启用开关。只读检查请使用 GET 请求，
并逐条发送每个写请求，而不是运行整个集合。
