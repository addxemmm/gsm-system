[English](README.md) | [简体中文](README.zh-CN.md)

# Postman 2.1 使用说明

## 1. 导入与配置

从同一仓库版本导入以下两个文件：

- [集合](gsm-system.postman_collection.json)
- [示例环境](gsm-system.postman_environment.example.json)

发送前先选中环境。实际值请保持私有且不要纳入 Git；重新导入 JSON 不会更新服务器或其运行时配置。

| 变量 | 用途 |
|---|---|
| `baseUrl` | 默认 `http://HOST:18082`，显式开放独立 API 时为 `http://HOST:8082`；**不要**包含 `/api/v1` 或尾斜杠 |
| `token` | 服务器关闭鉴权时留空；否则填写配置的 Bearer 令牌 |
| `start_preset_id` | 按预设启动所用 ID，初始为 `0` |
| `default_preset_id` | 只读查询内置预设，初始为 `0` |
| `preset_id` | 独立增删改样本，初始为 `lab-900`；不是启动所选 ID |
| `preset_name`, `preset_description` | 增删改样本的显示文本 |
| `arfcns`, `band`, `c0`, `mcc`, `mnc`, `lac`, `ci`, `short_name`, `iface` | 完整自定义启动参数；iface 为容器 `eth0` |
| `imsi`, `number` | 测试签约/目标 IMSI；视请求而定为绑定号码或短信发件人 |
| `verify_factory_defaults` | 可选的精确工厂值断言，不是发送开关 |

自定义启动共九个字段：`arfcns`、`c0`、`band`、`mcc`、`mnc`、`lac`、`ci`、`short_name`
以及 `network`（由 `iface` 渲染）。MCC/MNC 及其他 API 字段保持字符串，以免丢失前导零。
发送前请检查每个实际渲染的请求正文：并非所有示例字段都是环境变量。短信示例将 `imsi`
作为目标、`number` 作为发件人，正文为字面量 `hello`。

## 2. 按操作选请求，不要全量运行集合

| 分组 | 用法 |
|---|---|
| 查询接口 | 仅 GET 查询；不启动射频 |
| 小区启动（二选一） | 只发送**一个**预设或自定义启动请求 |
| 写操作（手动发送） | 每次只发送一个已审阅的写请求 |
| 负例 | 校验测试样本；确认所列前置条件 |

不要运行整个集合：其中包含真实的启动、停止、绑定更改、短信提交和删除所选 CRUD 样本。
旧的 `enable_mutations` 与 `enable_rf_start` 值会被忽略，无需新的启用开关。

预设启动只发送 `{"preset_id":"{{start_preset_id}}"}`。自定义启动必须包含其导出正文中的每个字段，
且不要混入 `preset_id`。API 也接受 `{}` 以复用现有的有效上次存档，但那是独立的复用形式，
不是对预设的覆盖，也不是部分自定义正文。

## 3. 未收到响应与断言失败的区别

- **无响应：** 打开 Postman Console。无效/未解析/混合的启动输入会记录
  `[GSM NOT SENT / 未发送]` 并在发送前跳过。请修正 `baseUrl`、所选环境和正文变量。
  有效输入会记录 `[GSM SENDING`。
- **有 HTTP 响应但 Test Results 显示红色：** 请求已发送。请查看失败的断言及其样本前置条件，
  不要只看 `1/3` 或 `2/3`。
- **401：** 使用匹配的服务器令牌，或在服务器关闭鉴权时清空实际生效的 `token`。
  环境中为空的令牌会覆盖集合中的值。不要把密钥粘贴到诊断截图中。
- **预设样本返回 404：** 在创建 `lab-900` 之前这是预期结果。专用的只读样本请求期望这一初始
  404；创建后请检查 JSON 并使用 CRUD 流程，不要假设每个样本断言都适用于每个生命周期阶段。
- **负例中的 422：** 这是预期的校验结果，不是服务器崩溃。

健康/小区断言接受所有已记录的状态；存档断言同时接受无存档与已保存存档。这检查的是响应
一致性，不是运行就绪。合法的 `degraded` 响应也可能通过其契约断言，而小区仍有故障。请检查
`state`、`ready`、`sms_ready`、`voice_ready` 以及 Console 警告；Docker 的状态感知健康探针
是另一道独立门禁。

工厂预设可编辑且持久化。日常操作请保持 `verify_factory_defaults=false`；仅在有意检查原始
工厂值时启用它。它绝不改变请求是否发送。

## 4. 短信与通话验收

- `POST /sms`：HTTP 202 / `submitted` 表示已提交，不表示已收件。API 下发仅限安全 ASCII，
  最长 159 字节；中文/UCS-2 负例仍然正确地期望被拒绝。
- `GET /sms`：打补丁后的原生观察可能包含解码为 UTF-8 的 BMP UCS-2 中文。未知文本保持
  null；长短信片段不做重组。
- 范围是 `current_start`，不是完整的持久历史。管理进程重建后、小区启动前，预期数组为空且
  `session:null`；签约绑定和原始日志仍保留。
- 101 等系统短码不需要虚构的手机 IMSI。身份来源字段区分日志观察与当前签约查询。
- 用手机测试呼叫 2600（回声）和 2602（测试音），再进行双向互拨。Postman 读取活动通话/话单；
  HTTP 测试通过不能验证手机音频。

详细流程：[OPERATIONS.zh-CN.md](../docs/OPERATIONS.zh-CN.md)、
[API.zh-CN.md](../docs/API.zh-CN.md)、[OpenAPI](../docs/api/openapi.yaml)。

## 5. 离线维护检查

在仓库根目录执行：

```bash
node scripts/tests/postman_start_modes.test.cjs
go test ./internal/contract
```

这些检查解析导出 JSON 并针对本地样本执行脚本；它们不联系服务器，也不启动射频。请重新导入
更新后的集合以使用修正的脚本；已导入的旧副本不会自行更新。
