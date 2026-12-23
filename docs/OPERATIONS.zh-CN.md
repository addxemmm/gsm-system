[English](OPERATIONS.md) | [简体中文](OPERATIONS.zh-CN.md)

# 2.1 操作与排障手册

本页是操作流程，不是实时健康报告。带日期的部署证据见 [RELEASE-2.1.md](RELEASE-2.1.md)；
精确请求负载见 [API.zh-CN.md](API.zh-CN.md)。

## 1. 启动配置

| 配置 | 含义 |
|---|---|
| `GSM_API_TOKEN=` | 留空关闭 Bearer 鉴权；非空则启用 |
| `TZ=Asia/Shanghai` | 默认 UTC+08:00；支持其他已安装的 IANA 时区 |
| `GSM_BIND_ADDRESS` | 发布 TCP 8082 的宿主机地址，建议填目标 LAN 接口 |
| `GSM_BRIDGE_SUBNET` | 不得与 LAN/VPN/LTE 或手机 GPRS 地址池重叠 |
| profile `network=eth0` | 容器出口网卡，不是宿主机网卡 |

真实值保存在被忽略的根 `.env` 与私有 Postman 环境中。不要提交令牌、SIM 密钥或实际签约数据。
环境变更请使用 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) 中的带门禁部署流程；修改 Postman 变量不会
改变服务器配置。时区控制展示，而不是内核时钟。CDR 存储保持 UTC，API 展示使用项目时区。

## 2. 日常操作顺序

1. 读取 `GET /health`、`GET /cell`、`GET /profile` 和 `GET /presets`。不要凭容器处于 Up 就判定
   业务健康。
2. 检查 `/network?iface=eth0`；每次显式启动都会在射频拉起前修复缺失的 NAT。停止态诊断时仍可
   使用 `PUT /network` 并传 `{"iface":"eth0"}`；重复 PUT 返回 `changed:false`。请另行检查
   只读的 `ipv4_forwarding`。
3. 选择一种 `POST /cell` 形式：`{"preset_id":"0"}`、完整自定义配置，或 `{}` 复用现有的有效
   上次存档。绝不要混用形式。预设 CRUD 只保存配置，不启动射频。
4. 检查 `GET /cell` 的 `running/ready`，然后重新接入测试手机。对比 `/connections` 观察值与
   持久 `/subscribers` 绑定。连接行不是在线设备。
5. 分层验证业务：2600 → 2602 → 互拨；双向手机中文短信 → ASCII API 下发；GPRS 单独检查。
6. 使用 **`DELETE /api/v1/cell`** 停止。在进行网络/配置变更或部署前，确认 `state=stopped` 且
   所有原生进程标志为 false。

## 3. 状态不等于送达

| 证据 | 证明 | 不证明 |
|---|---|---|
| `/health` HTTP 200、`ok:true` | 管理处理器已响应 | 射频或手机健康 |
| `/cell state=stopped` | 原生小区服务已停止 | 容器故障 |
| `/cell state=running, ready=true` | 五个托管进程存活 | 通话质量、短信收件、互联网 |
| `/cell state=degraded` | 原生服务集合不完整 | 唯一根因 |
| Docker `healthy` | 状态感知管理探针通过 | 长时间射频稳定 |
| 短信 HTTP 202 | OpenBTS CLI 已接受提交 | 送达回执 |
| `/connections ip:null` | 未观察到分组数据 IP | 短信故障或已证实的 NAT 故障 |

Postman 契约测试可能在格式正确的 degraded 快照上通过。请始终查看状态和警告；绿色 schema 断言
不是部署健康门禁。参见 [Postman 说明](../postman/README.zh-CN.md)。

## 4. 短信记录、身份与时延

- **中文：** 新的原生观察支持 BMP UCS-2 中文；API 下发仍为安全 ASCII，最长 159 字节。不支持的
  DCS、畸形数据、emoji/代理码元及多片段限制见 [SMS-UNICODE.zh-CN.md](SMS-UNICODE.zh-CN.md)。
  接收端支持中文并不表示 API 可以发送中文。
- **范围：** `scope=current_start` 选取当前已知小区启动窗口内的观察。停止会冻结窗口；下一次
  已接受的启动会重置窗口；管理进程重建后从 `session:null` 开始。参数拒绝或重复启动 409 不会
  清除窗口。原始历史日志仍保留，之前排队而现在才处理的消息可能作为当前观察出现。
- **空身份：** 服务短码 101/411/2600/2602 没有手机 IMSI。缺失身份仅在存在唯一且一致的当前
  绑定时补全；来源字段区分观察值与查询时查找。未知保持 null。
- **去重：** 同一进程代际内按身份/qtag 合并重复观察。正文相同但不同的消息仍分别记录。多片段
  不合并。
- **时延：** 101 快速回复不能证明另一部手机的寻呼正常。固定版本 smqueue 等待确认 15 秒，
  失败后等待 60 秒再重试，某些查询错误可能等待 300 秒。这些是可能的延迟放大路径，而不是对每条
  慢短信的实测解释。不要仅仅修改读取但未使用的 `SIP.Timeout.MessageResend` 设置就宣称改善。

可复现测试请使用两部私有测试设备，在报告中以 A/B 命名，每次尝试使用不同的短文本，一次只发
一条消息。记录发送/接收时间、API request_id 和当前 session ID。分别对比 A→B、B→A 与
API→A/B。未收到回执必须明确记录；日志中存在观察不等于送达回执。只分享脱敏元数据，不要分享
真实 IMSI、SIM 密钥或私有短信正文。

## 5. 通话与测试号码

| 顺序 | 测试 | 预期 |
|---|---|---|
| 1 | 2600 | 回声，最长 60 秒，按 # 退出 |
| 2 | 2602 | 测试音，最长 30 秒 |
| 3 | A→B 与 B→A | 振铃、正确绑定来电号码、双向语音 |
| 4 | `/calls/history` | 实际 CDR 状态与时间 |

服务号码为内置且保留，不是签约绑定。如果两项诊断都失败，在归咎于对端号码路由前，请检查原生
进程状态、TCH 分配和 SIP 结果。SIP cause 3/no-route 与观察到的 SIP 502/cause 27、L2 错误或
仍等待释放的信道不同。主叫号码问题请对比当前绑定、CDR 与 Asterisk 路由；不要替换成任意主叫
号码。参见 [VOICE-DIAGNOSTICS.zh-CN.md](VOICE-DIAGNOSTICS.zh-CN.md)。

### 分组数据是独立路径

请按顺序检查：GPRS 已启用及手机数据/漫游设置 → SGSN/PDP 激活与观察到的手机 IP → 经容器 TUN
和转发/NAT 的分组流量 → 可达的上游 DNS → 手机 HTTP/HTTPS。仅有已分配 IP 或
`rule_present:true` 不够。新卷默认启用 GPRS；重建保留现有数据库设置，包括主动禁用。不要仅凭
短信/语音时延报告调整 GPRS 信道分配。参见 [SIM.zh-CN.md](SIM.zh-CN.md)。

## 6. 降级与证据采集

以下**只读**检查请在 SDR 服务器上运行，而不是开发机。替换容器前先阅读日志。日志输出可能包含
私有标识和短信内容；请在本地检查并在分享前脱敏。

```bash
date -Is
docker inspect --format '{{.Config.Image}} {{.Image}} {{.State.Status}} {{.State.Health.Status}}' gsmsystem-uhd4
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --version
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --healthcheck
docker exec gsmsystem-uhd4 date -Is
docker logs --tail 150 gsmsystem-uhd4
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/openbts-syslog.log
docker exec gsmsystem-uhd4 tail -n 150 /data/log/smqueue.log
journalctl -k --since '-15 min' --no-pager
```

`--healthcheck` 在 degraded/transitioning 状态下有意以非零退出；请继续收集其他证据。内核日志
可能需要服务器常规的提权日志读取权限。transceiver 占用射频时，不要运行竞争性的 UHD 设备扫描。

关注 `Receive recovered after`、`Receive timeout persisted` 或
`Discontinuous receive after timeout`。该补丁仅容忍有限次短暂等待且样本连续的情况。真实丢样
或持续的 USB/FPGA 故障仍会停止服务；辅助进程可能仍在，导致 degraded。不要通过反复重启射频
来掩盖该状态。检查后请显式停止小区并确认已停止，再由操作者决定是否重新启动。参见
[UHD-RX-RECOVERY.zh-CN.md](UHD-RX-RECOVERY.zh-CN.md)。

## 7. 发布与清理核对表

- 运行时标签保持 `gsm-system:2.1`；实现标识来自 OCI 与二进制 revision。较新的文档提交并不
  意味着较旧的运行时实现被误部署。
- 遵循 [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md)，代码/镜像变更时运行全部四套隔离镜像测试，然后在
  清理前验证新容器。
- 清理会移除过时的 GSM 运行对象与未使用的构建缓存，不会移除 LTE、业务卷、绑定或短信/CDR
  历史。Go/Ubuntu 构建基础镜像可能保留。不保留回滚容器/镜像。
- 仅文档/Postman 变更需要离线检查和提交/推送，不需要重建、重启射频或新的运行时 revision
  标记。

```bash
docker ps -a --format '{{.Names}} {{.Image}} {{.Status}}'
docker images --format '{{.Repository}}:{{.Tag}} {{.ID}}'
docker volume ls
docker system df
```

这些清单命令不会删除任何内容。避免广泛的 `docker system prune` 或卷清理；请在门禁成功后使用
发布脚本的限定范围清理。
