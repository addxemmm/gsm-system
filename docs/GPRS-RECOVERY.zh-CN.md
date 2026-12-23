[English](GPRS-RECOVERY.md) | [简体中文](GPRS-RECOVERY.zh-CN.md)

# GPRS 身份交换与 NAT 恢复

## 已观察故障

9 月 9 日的检查发现电路域通话/短信正常，但未观察到手机分组数据 IP。虽然 GPRS 已启用且
容器转发已开启，重启后却缺少 GSM MASQUERADE 规则。原生日志反复报告
`Attempt to send TBF assignment on CCCH to MS without an IMSI?`，随后下行 TBF 失败。
SGSN 快照中有一个已注销且无 PDP IP 的上下文。这是两个不同的故障点；仅修复 NAT 并不能完成
GPRS 附着。容器 HTTP 与独立 HTTPS 探测正常，只能证明容器出口可达，不能证明手机出口可达。

## 尚未取得 IMSI 时的分配

手机可以使用临时身份开始分组注册。此时 SGSN 需要先发送 Identity Request 才能知道 IMSI。
在固定版本的公开 OpenBTS 源码中，`sendAssignmentCcch` 在 IMSI 为空时立即返回，恰好阻塞了
获取 IMSI 所需的下行过程。

补丁 `0007-gprs-pre-imsi-ccch-assignment.patch` 仅针对现有 GPRS Immediate Assignment 路径
移除了该提前返回。公开版本的寻呼队列发送的是按 TLLI 寻址的预构造分配，而不是基于 IMSI 的
GSM 寻呼。它不伪造 IMSI、不复制电路域注册身份、不授予签约接入、不改变鉴权，也不猜测合并
外地/本地 TLLI。

该推理特定于固定版本的公开寻呼实现。如果上游增加了 IMSI 寻呼组，在更改源码修订前必须重新
验证此补丁及其队列/构造函数假设。普通电路域寻呼保持不变。

## 网络前置检查

所有显式小区启动形式现在都会在输入/接口/硬件检查之后、原生服务启动之前调用同一个幂等的
GSM NAT 辅助逻辑。该规则仅限源 `192.168.99.0/24`、所选容器出口网卡和 MASQUERADE。
仅在不存在时添加；命令失败返回 HTTP 503，且不启动原生服务。API `PUT /network` 共享该辅助
逻辑，并保留其停止态前置条件。不修改任何 sysctl 或全局防火墙策略。

`persisted:false` 仍然准确：规则存在于网络命名空间，而不是保存的防火墙服务中。后续显式启动
会恢复缺失的规则；不存在容器或射频自动重启。`restart: "no"` 仍是 Compose 策略。

## 验证边界

### 有 PDP 地址但网页失败

9 月 9 日的后续手机测试已到达 `GmmRegisteredNormal` 并取得 PDP 地址。有界 TUN 头部检查显示
DNS 请求与上游响应的间隔约为 3–5 ms；但这不能证明响应已通过空口送达。下行分配/ACK 失败
仍在重复出现。`G` 图标、连接 API 中的 IP，或 TUN 处收到 DNS 回复，都不等于端到端验收。

当前安装正在测试以下保守配置（使用原生 CLI 命令，不新增 HTTP 路由）。这些值写入该安装的
OpenBTS 数据库；它们不是全局镜像默认值，也不需要重建镜像：

```text
devconfig GPRS.Codecs.Downlink 1
devconfig GPRS.Codecs.Uplink 1
config GPRS.Multislot.Max.Downlink 1
config GPRS.Multislot.Max.Uplink 1
```

首先仅将编码从 `1,4` 改为 `1`：同一 MS 累计传输了更多双向载荷，近期解码/ACK 统计也有所
改善。随后空闲态下行分配失败仍然存在；作为下一阶段试验，将每 MS 的时隙上限从下行 `3` /
上行 `2` 降至 `1` / `1`。在评判新时隙上限前请先重新连接手机，并核验实际分配的 TN 列表。
现有分配不会因配置更改立即重写。

不要把 CLI 的 PDCH FER 等同于手机下行 FER：它是基站接收解码统计。固定版本的自动 CS1/CS4
选择器双向都使用接收突发 RSSI，而不是下行 ACK 质量自适应闭环。当前证据支持本安装的 CS1
试验，并不构成 CS4 普遍有缺陷的结论。请保持频点、发射功率、PDCH 池及其他变量不变。上述
原始值可用于在试验无效时恢复。RX 增益仍是之前的临时运行设置，与这些持久 GPRS 键相互独立。

手机检查：本测试关闭 Wi-Fi，允许移动数据和测试 SIM 数据漫游，APN 代理/端口留空，并临时禁用
严格的 Private DNS 以隔离加密 DNS 建立失败。先测试小型显式 HTTP 页面，再测试大型 HTTPS
页面。这些是诊断步骤，不是网络已修复的证明。

- 原生回归必须覆盖未知/已知 IMSI，保留 TLLI 寻址，调用相关生产队列/构造方法，并复现原始
  源码的失败。
- Go 回归检查 NAT 创建/幂等/失败以及启动顺序。隔离短信镜像套件使用惰性防火墙替身，不涉及
  真实射频或生产防火墙规则。
- 真机验收需要手机重新附着、SGSN/PDP 已注册状态、分组 IP、双向 TUN/NAT 流量、DNS 解析以及
  一个小型网页。仅有电话/短信成功是不够的。

实际验证结果参见 [SIM 配置](SIM.zh-CN.md)、[运维](OPERATIONS.zh-CN.md)以及带日期的
[发布记录](RELEASE-2.1.md)。
