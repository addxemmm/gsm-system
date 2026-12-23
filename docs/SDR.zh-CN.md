[English](SDR.md) | [简体中文](SDR.zh-CN.md)

# SDR 与射频

## 支持范围

- 硬件：兼容 USRP B210 的 USB3 设备；Compose 以所需权限透传 `/dev/bus/usb`，并使用隔离的
  Docker bridge。
- 运行时：Ubuntu 22.04、UHD 4.1、原生 OpenBTS 5.0 与 Asterisk。
- 项目自有的管理面使用 Go。OpenBTS/UHD 仍为 C/C++，上游 UHD 仅在 Docker 构建阶段使用
  Python/Mako。
- 2.1 发布只有一份生产用 `deploy/docker/Dockerfile` 和一份
  `deploy/docker/docker-compose.yml`；旧 `.uhd4` 定义已退役。

## 射频约束

| 字段 | 2.1 发布规则 |
|---|---|
| `arfcns` | 固定为 `1` |
| GSM 900 `c0` | `0..124` 或 `975..1023` |
| DCS 1800 `c0` | `512..885` |
| `lac` | `1..65279` 软件兼容范围 |
| `ci` | `0..65535` |

在发送任何 `POST /api/v1/cell` 前，请确认本地频谱许可、正确的天线与频段、物理射频切断路径
以及安全隔离。绝不要让正在发射的小区无人值守。

## 健康与归属

`GET /api/v1/health` 是 HTTP/管理面健康报告。
`GET /api/v1/cell` 报告托管进程状态：

- `state`：`stopped|transitioning|degraded|running`；
- `ready`：五个托管进程全部存活；
- `sms_ready`：OpenBTS 与 smqueue 存活；
- `voice_ready`：OpenBTS 与 Asterisk 存活。

这些标志并不声明已锁定射频、发射成功、手机附着、短信送达或语音质量。仅当小区与 transceiver
都停止时才运行独占的 `uhd_usrp_probe`；在 transceiver 占用 B210 时进行探测失败，并不能证明
设备消失。

## 数据网络

```http
GET /api/v1/network?iface=eth0
PUT /api/v1/network
Content-Type: application/json

{"iface":"eth0"}
```

`PUT` 会校验接口，并在小区停止时幂等地应用托管的 MASQUERADE 规则。`eth0` 是容器的 bridge
出口网卡，不是宿主机网卡。OpenBTS 从 `192.168.99.0/24` 分配手机数据地址；该规则将此源地址
转换为 GSM 容器地址，之后由 Docker 的 bridge 在宿主机上执行正常的出站转换。容器 IPv4
转发由 Compose 显式启用。

`persisted:false` 表示该托管规则只存在于**容器网络命名空间**的运行态中，容器重建后必须重新
应用。Go 进程既不修改宿主机的全局 Docker 防火墙，也不接受任意 shell 片段：经过校验的接口名
只作为一个 argv 值传入。

只有 Go 管理 API 以宿主机 TCP 8082 发布。原生回环/容器内路径保持私有：Asterisk SIP 5060、
OpenBTS SIP 5062 与 RTP 16484–16581、smqueue 5063、sipauthserve 5064、OpenBTS CLI 49300、
TRX 5700 以及 Asterisk RTP 20000–22000。外部中继、切换对端或远程 RTP 需要单独审阅的部署
配置；它们不属于默认单容器契约。

## 板卡历史记录

实验室此前验证过 Artix-7 B210 兼容板卡，并搭配匹配的克隆版 FPGA 镜像。原厂 Spartan-6 镜像
可以加载，但会被 FX3 拒绝。请保留与板卡匹配的镜像对，绝不要仅凭上传进度推断兼容性。2.1
契约有意省略具体序列号、宿主机接口和现网名称。

如果 USB 设备卡死或消失，请先停止小区，并在物理层或虚拟机管理程序的 USB 层进行恢复。设备
的 FPGA/transceiver 仍处于活动状态时，不要解绑该在线设备。

## 应保留的证据

SDR 主机发布验收应保留镜像 ID/标签、Compose 状态、`GET /health`、小区生命周期响应、进程/
原生日志、附着证据、短信提交及独立收件证据、已完成通话的 CDR，以及最终停止/持久化检查。
不要仅凭本地 Go 测试就认定 2.1 已验证。
