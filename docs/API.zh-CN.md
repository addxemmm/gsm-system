[English](API.md) | [简体中文](API.zh-CN.md)

# gsm-system API 2.1 规范

机器可读契约：[`api/openapi.yaml`](api/openapi.yaml)
Postman：[`../postman/gsm-system.postman_collection.json`](../postman/gsm-system.postman_collection.json)
使用与结果解读：
[`../postman/README.zh-CN.md`](../postman/README.zh-CN.md) ·
[操作与排障](OPERATIONS.zh-CN.md)

## 1. 通用约定

- 基地址：`http://HOST:18082/api/v1`（Web 默认入口）；
  可选独立 API：`http://HOST:8082/api/v1`。
- JSON 媒体类型：写操作要求 `Content-Type: application/json`。
- 可选鉴权：配置 `GSM_API_TOKEN` 时发送 `Authorization: Bearer TOKEN`；否则省略。
- 每个响应都是 JSON，并包含 `X-Request-ID` 以及：

```json
{
  "code": 0,
  "message": "ok",
  "data": {},
  "request_id": "REQUEST_ID"
}
```

`code=0` 表示 HTTP 操作成功，包括 HTTP `202`。错误码采用 `HTTP*100+1`（例如 `42201`）。
适用时，错误详情位于 `data.errors:[{"field":"FIELD","reason":"REASON"}]`。当错误没有结构化
详情时，可以省略 `data`。

JSON 请求体必须且只能包含一个对象。未知字段、`null`、数组与尾随 JSON 都会被拒绝。小区启动
上限 1 MiB，预设创建/更新上限 16 KiB，其余所有 JSON 写操作上限 64 KiB。

列表接口（`/connections`、`/subscribers`、`/sms`、`/calls` 与 `/calls/history`）接受 `limit`
（默认 `100`，范围 `1..500`）与 `offset`（默认 `0`，范围 `0..1000000`）。未知或重复的查询
参数返回 `422`。每个负载包含其命名的数组，以及 `count`（本页数量）、`total`（可观察/有界
来源内总数）、`limit`、`offset`、`source`、`window` 和 `truncated`。

通用错误：

| HTTP | code | 含义 |
|---:|---:|---|
| 400 | 40001 | JSON 格式或形状错误 |
| 401 | 40101 | 令牌缺失或错误 |
| 404 | 40401 | 路径或资源不存在 |
| 405 | 40501 | 方法不允许；查看 `Allow` |
| 409 | 40901 | 状态或资源冲突 |
| 412 | 41201 | 前置条件不满足 |
| 413 | 41301 | 请求体过大 |
| 415 | 41501 | 媒体类型错误 |
| 422 | 42201 | 字段校验失败 |
| 500 | 50001 | 内部/原生命令或数据错误 |
| 503 | 50301 | 硬件或原生服务不可用 |

已退役的根路径（`/start`、`/stop`、`/ueinfo`、`/smsinfo`、`/sendsms`、`/setphonenumber`、
`/config`、`/getconfig`、`/allconfig`、`/iptables`、`/healthz`、`/status`、`/profile`、
`/preset`、`/presets`）不再注册，并返回标准 `404` 包络。

## 2. 小区

### `GET /cell`

不独占探测 SDR，返回进程生命周期状态。

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "state": "running",
    "ready": true,
    "sms_ready": true,
    "voice_ready": true,
    "transitioning": false,
    "running": true,
    "openbts": true,
    "transceiver": true,
    "sipauthserve": true,
    "smqueue": true,
    "asterisk": true,
    "started_at": "2026-09-08T00:00:00Z"
  },
  "request_id": "REQUEST_ID"
}
```

`state` 为 `stopped|transitioning|degraded|running`。`ready` 只代表五个托管进程存活，不代表射频
或真机验收。`started_at` 可选。`ready` 仅表示五个托管进程存活，不代表射频或真机验收。

### `POST /cell`

所有显式启动形式共用同一网络前置检查：在参数与硬件检查之后，管理器会在所选容器网卡上幂等地
确保 GSM `192.168.99.0/24` MASQUERADE 规则存在。缺失的规则会被添加，已有规则不会重复追加。
失败会在启动原生服务前返回 `503`。这不会启用 sysctl、证明互联网可达，也不会创建容器/射频
自动启动。停止态显式 `PUT /network` 仍然保留。

```json
{
  "arfcns": "1",
  "c0": "C0",
  "band": "1800",
  "mcc": "MCC",
  "mnc": "MNC",
  "lac": "LAC",
  "ci": "CI",
  "short_name": "LAB",
  "network": "eth0"
}
```

仅接受以下三种形式之一：

1. 上述完整显式参数对象；
2. `{"preset_id":"0"}`，按 ID 解析已存储预设；
3. `{}`，复用现有的有效上次存档。

`preset_id` 与所有显式小区字段互斥。预设不存在返回 `404`；混合或无效输入返回 `422`。通过预设
启动会将其 `params` 复制到正常启动路径及上次存档存储中，但不会修改该预设。

九个显式字段组成一个完整的自定义配置：部分对象不是补丁，也不存在“预设 + 字段覆盖”模式。`{}`
是第三种独立模式，仅在已保存完整有效的上次存档时才能成功。

校验：

- `arfcns` 必须等于 `"1"`；
- 频段 `"900"`：`c0=0..124` 或 `975..1023`；
- 频段 `"1800"`：`c0=512..885`；
- `mcc`：恰好 3 位数字；`mnc`：2 或 3 位数字；
- `lac=1..65279`；`ci=0..65535`；
- `network` 必填，它指定**容器内**网卡，而非宿主机网卡。默认 Compose bridge 接口为 `eth0`；
  接口是否存在不是 schema 层检查。

成功：HTTP `200`，消息 `cell started`，
`data:{"band":"...","mcc":"...","mnc":"...","short_name":"..."}`。
重要失败：`409` 运行中/切换中，`422` 无效配置，`404` 预设不存在，`503` SDR 不可用，`500`
进程启动失败。

#### Postman 手动启动

1. 必须重新导入当前集合，然后使用你配置的环境或 **gsm-system 2.1 example** 模板，使
   `baseUrl` 指向所选主机。仅当启用 Bearer 鉴权时配置 `token`。现有的 `enable_mutations` 与
   `enable_rf_start` 环境值可以删除或保留在原处；它们已不再有任何效果。
2. 分组为 **Read-only**、**Cell start（二选一）** 和 **Mutations**。仅运行 GET 分组可做只读
   检查；写请求在点击 **Send** 后直接发送。
3. 打开 **Cell start（二选一）**，并且只对一个命名清晰的请求点击 **Send**：
   **POST /cell — Preset** 使用 `start_preset_id`（默认 `0`，可使用任何已存储 ID）；
   **POST /cell — Custom** 使用全部 `arfcns`、`band`、`c0`、`mcc`、`mnc`、`lac`、`ci`、
   `short_name` 和 `iface`。`default_preset_id` 仍是只读默认查询变量，`preset_id` 仍是预设
   CRUD 使用的样本。三个 preset 相关变量用途不同，不要混用。
4. 启动前置检查保持生效：未解析变量、空或混合 JSON 正文，以及不完整的自定义正文都会在
   Postman Console 中说明，并在发送任何射频请求前被跳过。这使用 Postman 文档化的
   [`pm.execution.skipRequest()` 行为](https://learning.postman.com/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm-execution/)。
5. 绝不要运行整个集合：小区启动、删除和短信提交都有真实效果，且没有额外启用开关。
   `verify_factory_defaults` 是独立的响应断言选项，不控制是否发送请求。
6. 已发送的启动最长可能需要 90 秒。返回后发送 `GET /cell` 并检查 `state`、`ready`、
   `sms_ready` 和 `voice_ready`；HTTP 成功本身不等于射频或真机验收。

### `DELETE /cell`

幂等：当运行中的服务栈被停止时返回 HTTP `200` 与 `data:{"stopped":true}`，若此前已经停止则
返回 `false`。TERM 先于 KILL，以便刷新 CDR。对已停止小区再次停止仍返回成功。

## 3. 预设

预设是不含密钥的命名小区配置。新的数据卷初始化以下五套可编辑默认预设。它们以与上次存档相同
的私有、原子文件纪律持久化于 `/data/presets.json`。

| ID | `name` / `short_name` | `band` | `c0` | `mcc` | `mnc` |
|---|---|---:|---:|---:|---:|
| `"0"` | `addx` | `1800` | `540` | `001` | `01` |
| `"1"` | `ChinaMobile` | `900` | `55` | `460` | `00` |
| `"2"` | `ChinaMobile` | `1800` | `540` | `460` | `00` |
| `"3"` | `ChinaUnicom` | `900` | `70` | `460` | `01` |
| `"4"` | `ChinaUnicom` | `1800` | `668` | `460` | `01` |

每套默认配置还包含 `arfcns="1"`、`lac="1"`、`ci="1"` 与 `network="eth0"`。操作者在显式启动
射频前仍须核对所选频段/信道是否合法适用。每套默认配置均使用单 ARFCN、`lac/ci="1"` 及容器
网卡 `eth0`；显式启动射频前仍须确认合法频段和信道。

预设 ID 是稳定 slug，匹配 `^[a-z0-9][a-z0-9_-]{0,63}$`。预设 ID 是稳定 slug，仅允许小写字母、
数字、下划线和连字符，最长 64 字符。

### `GET /presets`

HTTP `200`；不分页，也不接受查询参数：

```json
{"items":[{"id":"0","name":"addx","description":"","params":{"arfcns":"1","c0":"540","band":"1800","mcc":"001","mnc":"01","lac":"1","ci":"1","short_name":"addx","network":"eth0"}}]}
```

示例仅将数组缩写为一项；全新的预设库实际上返回全部五套默认配置。示例只展示一项的结构，全新
预设库实际返回五项。

每项都是完整预设对象。全新安装按 ID 排序返回上述五套默认配置。

### `POST /presets`

```json
{
  "id": "lab-900",
  "name": "Lab 900",
  "description": "Indoor fixture",
  "params": {
    "arfcns": "1", "c0": "55", "band": "900",
    "mcc": "001", "mnc": "01", "lac": "1", "ci": "1",
    "short_name": "LAB", "network": "eth0"
  }
}
```

`id`、`name` 与 `params` 必填；省略的 `description` 存为空字符串。`name` 为 1..128 UTF-8
字节，`description` 最多 2048 UTF-8 字节，`params` 必须包含每个有效的显式 `CellStart` 字段。
成功为 HTTP `201`，在 `data` 中返回创建的预设对象，并设置
`Location: /api/v1/presets/lab-900`。ID 重复：`409`；ID、元数据或参数无效：`422`。

### `GET /presets/{id}`

HTTP `200` 的 `data` 直接是预设对象本身（不是嵌套的 `preset` 属性）。ID 不存在：`404`；
slug 无效：`422`。

### `PUT /presets/{id}`

```json
{
  "name": "Lab 900 updated",
  "description": "Updated fixture",
  "params": {
    "arfcns": "1", "c0": "60", "band": "900",
    "mcc": "001", "mnc": "01", "lac": "1", "ci": "1",
    "short_name": "LAB", "network": "eth0"
  }
}
```

路径 ID 不可变：请求体只接受 `name`、可选的 `description` 以及完整的 `params` 对象；请求体中的
`id` 会被拒绝。省略的 `description` 会变为空，因为 PUT 替换整个资源。HTTP `200` 返回更新后的
预设对象。ID 不存在：`404`；输入无效：`422`。

### `DELETE /presets/{id}`

HTTP `200`，`data:{"deleted":true}`。预设不存在返回 `404`。

创建、编辑或删除预设绝不会启动、停止或重配正在运行的小区。删除先前启动所用预设不会改变运行中
的小区或 `/data/last_start.json`。不存在自动启动。

预设库最多接受 256 条预设。其版本化磁盘文档上限为 1 MiB 并保持排序。一次性 v1→v2 升级仅补齐
缺失的默认 ID，绝不覆盖已存储在 `"0"`..`"4"` 下的用户值。文件成为 v2 后，用户的编辑与删除具有
权威性，默认项不会重新生成。损坏、不支持的版本或 I/O 失败会返回 `50001`，而不是静默重置数据。

管理面冒烟测试（CRUD 加重复/不存在/无效用例，不发送有效小区启动，也不发射射频）：

```powershell
$env:GSM_API_TOKEN = "TOKEN" # 未开鉴权时省略
.\scripts\tests\presets_smoke.ps1 -BaseUrl http://HOST:18082/api/v1
```

脚本始终会在 `finally` 中移除其唯一测试样本。

隔离镜像级默认项/持久化/启动路由检查仅在 Ubuntu SDR 服务器上可用：
`./scripts/tests/test_presets_image.sh IMAGE`。它使用临时卷，不发布端口/USB，也不需要特权，并用
失败的 UHD 模拟探针，因此两种启动模式都会在射频前停在 `503`。此镜像级测试仅在 Ubuntu SDR
服务器运行，不发射射频。

## 4. 配置与存档

### `GET /config`

HTTP `200`：`data.config` 是 `{"key":"KEY","value":"VALUE"}` 数组。数据库缺失：`404`；
查询失败：`500`。

### `PATCH /config`

在小区停止时更新一个或多个白名单内的无线/标识值。精确的可写键为 `GSM.Radio.ARFCNs`、
`GSM.Radio.C0`、`GSM.Radio.Band`、`GSM.Identity.MCC`、`GSM.Identity.MNC`、
`GSM.Identity.LAC`、`GSM.Identity.CI` 和 `GSM.Identity.ShortName`：

```json
{"values":{"GSM.Radio.Band":"900","GSM.Radio.C0":"55"}}
```

HTTP `200`：`data.updated` 是已更新键名的数组。空/无效值返回 `422`；运行或切换中的小区返回
`409`；数据库缺失返回 `404`。`GET /config` 会暴露原生数据库，但其他键（包括 `Control.LUR.*`
欢迎/接入设置）通过此 API 均为只读。仅允许原子更新上述八个无线与标识键；小区运行或切换中返回
`409`。`GET /config` 虽可读取原生数据库，但 `Control.LUR.*` 欢迎/接入配置等其他键不能通过本
API 修改。

### `GET /profile`

HTTP `200`：`data:{"has_profile":false}` 或
`data:{"has_profile":true,"profile":{...CellStart fields...}}`。不内嵌签约或连接数据。

## 5. 连接与签约

### `GET /connections`

即使为空也返回 HTTP `200`：

```json
{
  "connections": [
    {
      "imsi":"IMSI",
      "imei":null,
      "number":null,
      "number_source":"subscriber_registry",
      "ip":null,
      "auth":0,
      "reject_code":4
    }
  ],
  "count": 1,
  "total": 1,
  "limit": 100,
  "offset": 0,
  "source": "openbts_tmsi_sgsn",
  "window": "current_snapshot",
  "truncated": false
}
```

`imei`、`number` 与 `ip` 可为 `null`，并且使用 JSON `null` 而非空字符串。`number_source` 是
可选的可空字段，取值为 `subscriber_registry`、`openbts_tmsi` 或 `inconsistent_registry`。
匹配到签约库行时以签约库为准：当前绑定会覆盖过期或为空的 TMSI 号码；权威解绑会保持
`number:null`，即使 TMSI 缓存仍包含旧号码。签约库不一致的行同样返回 `number:null` 与
`number_source:"inconsistent_registry"`，而不是在冲突值中任选其一。若签约库不可用或没有匹配
IMSI，则使用观察到的 TMSI 值并标识为 `openbts_tmsi`；没有任何有证据的值时来源为 null。顶层
`source` 仍为 `openbts_tmsi_sgsn`，因为连接行及附着诊断仍来源于实时观察快照。

`auth` 与 `reject_code` 是 2.1 滚动升级期间新增的可选响应字段；存在时为可空整数，并保留原生
值。AUTH 映射为 `0=未授权`、`1=Registrar 授权`、`2=开放注册`、`3=失败时开放`；这些记录值
都不是实时在线指标。特别是 `auth:0` 表示未授权。`reject_code:4` 是原生注册拒绝结果，可能有
多种原因，因此不能单凭它诊断 Ki 不匹配。解析器从固定的原生列读取 `number`，从 `SGSN.IPs=`
读取分组数据地址；`WELCOME_SENT` 等无关标记不会被当作电话号码。

连接行来源于易失的 TMSI/SGSN 观察，可能代表尚未分配 TMSI 的注册尝试。它们不是已准入或在线
设备列表。`ip:null` 仅表示未观察到手机分组数据地址：不能证明 NAT 失败。手机数据 IP 预期仅在
GPRS 启用且 PDP/SGSN 建立成功后出现；短信使用信令，不依赖该手机 IP。原生 CLI/读取失败返回
`500`；OpenBTS 进程停止返回 `412`；空结果是正常的 `200`。

`imei`、`number`、`ip` 均可为 `null`。可选可空的 `number_source` 取值为
`subscriber_registry`、`openbts_tmsi` 或 `inconsistent_registry`。匹配到签约库行时以签约库
为准：新绑定覆盖未刷新或为空的 TMSI 号码，权威解绑也会覆盖 TMSI 遗留号码而保持 `number:null`；
签约库不一致时不猜测冲突值，返回 `number:null` 和 `inconsistent_registry`。签约库不可用或无
匹配 IMSI 时才使用 TMSI 观察值；无证据时来源为 `null`。顶层 `source` 仍为
`openbts_tmsi_sgsn`，表示连接行及附着诊断的观察来源。AUTH 原生值为 `0=未授权`、
`1=Registrar 授权`、`2=开放注册`、`3=失败时开放`，均不证明实时在线；`reject_code:4` 可能对应
多种注册失败原因，不能单凭该值断定 Ki 错误。号码按原生固定列解析，`WELCOME_SENT` 等状态字段
不会被当作号码。TMSI/SGSN 行也可能只是未分配 TMSI 的注册尝试，不是已入网或在线名单。
`ip:null` 仅表示未观察到手机分组数据地址，不证明 NAT 失败；手机数据 IP 需在 GPRS 开启且
PDP/SGSN 就绪后才会出现，而短信走信令，不依赖手机数据 IP。滚动升级期间新增的 `auth`、
`reject_code` 字段为可选可空字段，存在时按原生值透传。

### `GET /subscribers`

```json
{
  "subscribers": [
    {"imsi":"IMSI","number":null,"binding_consistent":true}
  ],
  "count": 1,
  "total": 1,
  "limit": 100,
  "offset": 0,
  "source": "asterisk_registry",
  "window": "full",
  "truncated": false
}
```

签约库数据库缺失：`404`；原生行重复/不一致：`409`；其他查询失败：`500`。

### `GET /subscribers/{imsi}`

HTTP `200`：`data.subscriber` 包含 `imsi`、可空的 `number` 和 `binding_consistent`。IMSI
无效：`422`；签约用户不存在：`404`。

### `PUT /subscribers/{imsi}/number`

```json
{"number":"NUMBER"}
```

在持久原生签约库中以事务方式绑定/替换一个号码。`101`/`411`（短信服务）、`111`（本机语音
信箱）、`112`/`911`（保留紧急码）以及 `2600`/`2602`（本机语音诊断）为保留号码，返回 HTTP 422。
这些服务号码不可绑定到手机。实验环境没有 PSTN 互联或真实紧急呼叫保证。
HTTP `200`：

```json
{
  "subscriber":{"imsi":"IMSI","number":"NUMBER","binding_consistent":true},
  "tmsi_projection":"updated"
}
```

`tmsi_projection` 为 `updated|not_present|unavailable|failed`；它将尽力而为的易失 TMSI 投影
与持久提交分开报告。重要失败：IMSI/号码无效 `422`，签约用户不存在 `404`，号码已被占用/冲突
`409`，事务失败 `500`。
持久库事务提交与易失 TMSI 投影分开报告；号码冲突返回 `409`。

### `DELETE /subscribers/{imsi}/number`

幂等地移除号码路由，不删除签约用户，也不写 SIM。HTTP `200` 返回相同结构，其中
`subscriber.number:null`。IMSI 无效 `422`；签约用户不存在 `404`；原生事务失败 `500`。
解绑不删除签约、不写 SIM；已无号码时也成功。

`POST /subscribers` 已移除，返回 `405` 且 `Allow: GET`。

## 6. 短信

### `GET /sms`

HTTP `200`，包括空的 current_start 观察窗口：

```json
{
  "sms": [{
    "time":null,
    "text":null,
    "sender_number":null,
    "sender_imsi":null,
    "receiver_number":null,
    "receiver_imsi":null,
    "identity_resolution":{
      "sender_number":"unknown",
      "sender_imsi":"unknown",
      "receiver_number":"unknown",
      "receiver_imsi":"unknown"
    }
  }],
  "count":1,
  "total":1,
  "limit":100,
  "offset":0,
  "source":"smqueue.log",
  "scope":"current_start",
  "timezone":"Asia/Shanghai",
  "session":{
    "id":"SESSION_ID",
    "started_at":"2026-09-08T16:00:00+08:00",
    "ended_at":null,
    "state":"running"
  },
  "window":{"bytes":1024,"max_bytes":8388608,"truncated":false},
  "truncated":false
}
```

范围固定为 `current_start`，没有全历史查询开关。只返回最近一次已知小区启动边界内的观察。停止
或降级小区会保留该轮，直到下一次已接受的启动；已接受的启动尝试失败会清空观察会话。参数校验
拒绝和重复启动 `409` 会保留现有边界。
管理进程重建后不会接管旧日志历史：没有已知启动时，即使存在旧日志，也返回 `200`、`sms: []`、
`count: 0`、`total: 0` 和 `session: null`，不是 `404`。原始日志不会被删除。支持一次 rename 轮转
至 `.1`。如果边界丢失或无法验证（例如多次轮转之后），返回 `200`、空观察和
`session.state: boundary_lost`，绝不返回其他日志的历史；真实的 I/O 失败（例如权限错误）返回
`500`。会话状态为 `starting`、`running`、`stopped` 或 `boundary_lost`。
`running` 仅表示观察窗口尚未冻结，不保证小区就绪（请查询 `GET /api/v1/cell`）。该范围选择的是
当前日志观察窗口，而不是短信最初的创建时刻：持久队列中的消息在本轮重新处理或重放时仍可能出现。
分页与有界尾部窗口在会话范围划定之后生效，而不是针对全部历史消息。`window` 仅保留 `bytes`、
`max_bytes` 和 `truncated`；上一轮被排除的字节本身不代表截断。

`timezone` 是项目启动时配置的 IANA 时区，默认 `Asia/Shanghai`（UTC+08:00），可在启动项目前通过
`TZ` 覆盖。不带偏移的原生短信时间按该时区解释。非空消息 `time` 为带时区偏移的 RFC3339Nano
（UTC 可使用 `Z`）；会话 `started_at` 与可空的 `ended_at` 为带时区偏移的 RFC3339 时间戳。
这些设置控制时区解释/展示，而不是宿主机时钟。

新镜像优先发出并解析带键的结构化 NOTICE 观察 `GSM_SMS_V1`，包含
`qtag_hex`/`from_hex`/`to_hex`/`text_hex`。hex 编码既能保留精确的收发方和正文，也避免消息
内容注入伪日志行；同一 smqueue 进程代际内按 qtag 与匹配的旧 NOTICE 合并。旧
`Got SMS rqst qtag ...` 事件保守地支持其时间戳和有证据的收发方，但不带消息身份的
`Decoded text:` 行绝不会与它们关联：缺少消息身份时，`text` 保持 null，以免伪造跨消息正文。
显式携带 key 的解码行仍可按 qtag 合并。旧版完整的局部 `Request Message Delivery` /
`Decoded text` / `Deliver message` 块也继续支持。记录按消息身份去重（qtag 限定在一个 smqueue
进程代际内），绝不按正文或收发方内容去重；正文相同但不同的两条消息仍保留为两条记录。六个观察
字段保持原有的可空形状。只有当另一身份标识在当前签约库中恰好具有一个全局唯一且内部一致的映射
时，才补全缺失的号码或 IMSI。重复 IMSI/号码、不一致/未绑定条目，以及 `101`、`411` 等服务短码
均保持未知。日志观察值绝不会被覆盖。固定的四个 `identity_resolution` 键为每个身份字段报告
`log_observation`、`current_subscriber_binding` 或 `unknown`。`current_subscriber_binding` 是
查询时上下文，不得当作记录日志时已存在的绑定。这些是观察，不是送达回执。若签约库不可用，本轮
current_start 观察仍可用，缺失身份字段保持 `null` 且来源为 `unknown`。

只暴露有界尾部窗口内的完整条目；`window.truncated` 与顶层 `truncated` 报告被排除的更旧字节。

来自打补丁的原生 smqueue 的 `GET /sms` 观察可包含由未压缩 UCS-2 `DCS 0x08` / `0x18..0x1b`
解码得到的 UTF-8 中文。解码器检查八位组长度并跳过有界 UDH 字节；长短信仍作为独立片段观察，
不做重组。畸形载荷、不支持的 DCS 及代理码元（包括 UTF-16 emoji 对）保持文本未知（`null`），
绝不从原始 hex 猜测。原生 TPDU 转发保留原始 DCS/UDHI/用户数据字节。该接收端支持不会扩大
`POST /sms` 的字符集。

### `POST /sms`

```json
{"imsi":"IMSI","sender":"SENDER","text":"hello"}
```

HTTP **`202`**，消息 `sms submitted`：

```json
{"status":"submitted","imsi":"IMSI"}
```

该确认表示上游 OpenBTS CLI 已接受提交；它不证明送达。支持的文本为 GSM 默认基本字母表的安全
ASCII 交集，最大 159 字节。UCS-2/中文、GSM 扩展表字符、单双引号和反引号会被拒绝并返回 `422`。
小区/短信服务未就绪：`412`；上游拒绝/CLI 失败：`500`。
`202` 仅表示上游接受提交，不代表送达。仅允许安全 ASCII 与 GSM 默认基本表的交集，最长 159
字节；拒绝中文/UCS-2、扩展表、单双引号与反引号。

正常欢迎路径在配置的消息为空时不会提交短信。原生 `WELCOME_SENT` 调度标记既不表示 API 提交，
也不表示手机送达；同样，HTTP `202` 也不是送达证据。

## 7. 通话

### `GET /calls`

返回 Asterisk 的活动通道：

```json
{
  "calls":[{
    "channel":"CHANNEL",
    "context":"CONTEXT",
    "extension":"EXTENSION",
    "state":"STATE",
    "application":"APPLICATION",
    "caller_id":"CALLER_ID",
    "duration_seconds":12,
    "bridge_id":null,
    "unique_id":null
  }],
  "count":1,
  "total":1,
  "limit":100,
  "offset":0,
  "source":"asterisk_active_channels",
  "window":"current_snapshot",
  "truncated":false
}
```

`count` 是当前返回的活动**通道**数，不是生命周期通话数，也不一定是已桥接的呼叫对。Asterisk
CLI 不可用/失败：`503`。`count` 是活动通道条目数。`bridge_id` 是 Asterisk 的桥接 UUID（若
存在），不是已桥接通道名。

### `GET /calls/history`

读取真实的 Asterisk CSV CDR（`Master.csv`）：

```json
{
  "calls":[{
    "account_code":"ACCOUNT_CODE",
    "source":"SOURCE",
    "destination":"DESTINATION",
    "destination_context":"CONTEXT",
    "caller_id":"CALLER_ID",
    "channel":"CHANNEL",
    "destination_channel":"DESTINATION_CHANNEL",
    "last_application":"APPLICATION",
    "last_data":"DATA",
    "started_at":"RFC3339_TIME",
    "answered_at":null,
    "ended_at":"RFC3339_TIME",
    "duration_seconds":20,
    "billed_seconds":0,
    "disposition":"NO ANSWER",
    "ama_flags":"DOCUMENTATION",
    "unique_id":null,
    "user_field":null
  }],
  "count":1,
  "total":1,
  "limit":100,
  "offset":0,
  "source":"Master.csv",
  "window":{"bytes":2048,"max_bytes":8388608,"truncated":false},
  "truncated":false
}
```

每项映射全部 18 个已配置的 `cdr_csv` 列。三个原生 GMT 值按 UTC 解释，并以启动时配置的项目
时区（`TZ`，默认 `Asia/Shanghai`）返回 RFC3339；原生 CDR 存储仍为 UTC。`answered_at`、
`unique_id` 与 `user_field` 可空。CDR 缺失：`404`；列数不是 18/畸形/时间解析/读取失败：`500`。
不会合成任何记录。每项映射真实 CDR 的 18 列，原生时间按 UTC 解析，输出转换为项目启动时区的
RFC3339；原始 CDR 仍按 UTC 存储，不生成虚假记录。

## 8. 网络

### `GET /network[?iface=eth0]`

不带查询参数时使用已保存存档中的接口；两者都没有时返回前置条件/校验错误。HTTP `200`：

```json
{"iface":"eth0","rule_present":true,"ipv4_forwarding":true,"persisted":false}
```

接口无效：`422`；iptables 检查不可用：`503`。当只读的 `/proc/sys/net/ipv4/ip_forward` 值不可用
时，`ipv4_forwarding` 为 `true`、`false` 或 `null`。API 从不修改该 sysctl。`rule_present` 只
描述托管的 MASQUERADE 规则，本身不能证明转发可用。接口只读转发开关，不修改 sysctl；规则存在
不等于转发可用。

### `PUT /network`

```json
{"iface":"eth0"}
```

`PUT` 上 `iface` 必填；只有 `GET` 可以回退到已保存的存档。

在添加托管的 `192.168.99.0/24` MASQUERADE 规则之前先检查，因此重复请求不会追加重复规则。小区
必须处于停止态。HTTP `200`：

```json
{"iface":"eth0","rule_present":true,"changed":false,"ipv4_forwarding":true,"persisted":false}
```

`persisted:false` 表示规则仍仅为运行态。之后每次显式小区启动都会自动检查/修复它；如果小区
运行期间防火墙被重置，请先停止小区，再显式重新应用或重新启动。`persisted:false` 仍表示运行态
规则；下一次显式小区启动自动检查并恢复。运行中防火墙被重置时，先停止再显式补规则或重新启动。
小区运行/切换中：`409`；接口无效：`422`；iptables 不可用或命令失败：`503`。`POST /network`
已移除，返回 `405` 且 `Allow: GET, PUT`。

## 9. 健康

### `GET /health`

```json
{
  "ok":true,
  "version":"2.1.0",
  "revision":"REVISION",
  "cell":{"state":"stopped","ready":false,"sms_ready":false,"voice_ready":false},
  "time":"2026-09-08T08:00:00+08:00"
}
```

处理程序不获取启动/停止切换锁，也不运行独占的 SDR 扫描。长时间切换期间健康检查仍可响应是设计
使然。健康检查不获取启停锁、不独占探测 SDR，因此切换期间仍可响应。
`time` 使用项目启动时区（`TZ`，默认 `Asia/Shanghai`）的 RFC3339 时间。`time` 为项目启动时区
的带偏移 RFC3339 时间，默认东八区。

HTTP `200` 与 `ok:true` 只描述管理处理器可响应，即使 `cell.state=degraded`。请单独检查嵌套的
小区状态。容器内的只读 `gsm-system --healthcheck` 接受有意停止或完全就绪的运行中小区；它拒绝
transitioning/degraded 状态。两项检查都不能证明手机送达、音频质量或互联网连通性。`/health`
使用与其他端点相同的可选 Bearer 鉴权。
HTTP 200 与 ok:true 仅说明管理面可响应，即使内部小区 degraded 也可能返回成功；须另外检查
cell 状态。容器探针仅接受停止态或完全就绪的运行态，拒绝切换/降级状态。两者均不证明真机短信
送达、音质或上网；健康接口同样受可选 Bearer 鉴权保护。

## Web 同源入口

同一 `/api/v1` API 也可通过 Web 监听器（默认 `18082`）访问，Bearer 令牌规则完全相同。独立
`8082` 端口仅在部署时显式选择才发布。隐藏该端口不会移除 Web API。
同一 API 默认也通过 Web 18082 同源提供，Bearer 规则相同；独立 8082 仅在部署时显式发布。隐藏
独立端口不等于禁用 Web API。详见 [Web 指南](WEB-CONSOLE.zh-CN.md)。
