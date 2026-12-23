[English](UHD-RX-RECOVERY.md) | [简体中文](UHD-RX-RECOVERY.zh-CN.md)

# UHD 接收超时恢复

## 已观察故障

固定版本的 OpenBTS UHD 适配器把一次空的 `recv(..., 0.1, true)` 超时视为不可恢复，并立即退出
transceiver。随后观察到的故障是约九秒后 OpenBTS 的 TRX 时钟看门狗超时。由于剩余的
SIP/SMS/语音辅助进程仍在，小区状态变为 `degraded` 而非 `stopped`。该故障链已被观察到多次；
这不是 Docker 网络导致射频故障的证据。

UHD 将 `ERROR_CODE_TIMEOUT` 定义为在实现层超时之前未收到数据包，并不证明设备已永久断开。
参见[官方 RX 元数据参考](https://files.ettus.com/manual/structuhd_1_1rx__metadata__t.html)与
[接收 API](https://files.ettus.com/manual/classuhd_1_1rx__streamer.html)。

## 有界恢复

- 在同一接收循环内对空超时结果重试，最多十次超时并设置 1,000 毫秒单调时钟预算。保留原有的
  100 毫秒接收调用超时。线程调度或驱动阻塞可能超出名义墙上时间；这不提供实时截止保证。
- 要求恢复后的第一个数据包与上一个已接受数据包的结束 tick 精确连续。否则旧的采样环形缓冲可能
  在时间戳空隙中暴露过时/未初始化的 I/Q。空隙、重叠或缺失时间戳仍视为致命错误；不会插入
  合成样本。
- 记录初始等待、成功恢复或耗尽预算。不要重启射频、重置设备时钟，也不要自动重启失败容器。

本修复解决了短暂超时后收到连续样本导致的进程过早退出问题。它不修复持续的 USB/FPGA 故障、
实际丢样、发送超时或其他射频故障。持续失败必须保持可见。

## 验证

原生镜像构建应用 `0005-uhd-rx-timeout-retry.patch`，并通过
`compat/tests/test-uhd-rx-timeout.sh` 使用脚本化输入样本编译实际的补丁后接收方法。测试用例
注入短暂/永久超时以及无效/连续时间戳，不访问 SDR 硬件。

部署后，操作者通过现有的预设或自定义启动 API 启动小区。检查原生日志中是否出现
`Receive recovered after`、`Receive timeout persisted` 或
`Discontinuous receive after timeout`。如果故障持续，请保存相应的 USB/内核证据。仅管理容器
健康不能证明射频长期稳定或手机业务正常。
