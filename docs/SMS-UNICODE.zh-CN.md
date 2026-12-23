[English](SMS-UNICODE.md) | [简体中文](SMS-UNICODE.zh-CN.md)

# 原生中文短信解码

## 根因与变更

固定版本 smqueue 修订 `e168a262db311231c51cf7295f9bd1f440567485` 中的
`SMS/SMSMessages.cpp:TLUserData::decode` 仅处理 DCS `0` 和 `244..247`。
DCS `0x08` 抛出 `SMSReadError`；`smqueue.h:get_text` 捕获后不返回任何解码文本。
因此，即使 Go 解析器正确接受了有效的 UTF-8 hex，带键的 `GSM_SMS_V1` 观察也不包含中文正文。

补丁 `0006-smqueue-ucs2-decode.patch` 为 `0x08` 及带 class 的 `0x18..0x1b` 增加严格的
BMP UCS-2 解码。它按位反转读取八位组后组合大端码元，输出 UTF-8，按可用字节数与
140 八位组上限检查 TP-UDL，限制任何 UDH 跳过范围，并拒绝奇数文本长度或代理码元。
不支持的 DCS 仍不支持；不引入替代字符或对原始字节的编码猜测。UDH 仅被跳过，不做重组，
也不被解释为送达回执。

编码定义：[3GPP TS 23.038，第 4 节与 6.2.3，来自 ETSI](https://www.etsi.org/deliver/etsi_ts/123000_123099/123038/18.00.00_60/ts_123038v180000p.pdf)。

## 转发边界

现有的原生 TPDU 路径**不会**把解码得到的 UTF-8 重新编码为 GSM7：
`smsc.cpp:recode_tpdu(SUBMIT)` 将 `submit->UD()` 传给 `create_sms_delivery`；
`TLDeliver` 复制该 `TLUserData`；`TLDeliver::writeBody` 写入其 DCS、UDHI 和用户数据。
`TLUserData::write` 保留原始打包字节。补丁仅修改 `decode() const`，不改这些转发方法。

## 确定性测试

在 SDR 构建主机上对固定源码应用 0006 后：

```sh
sh compat/tests/test-sms-ucs2.sh third_party/smqueue/SMS/SMSMessages.cpp
go test ./internal/parser ./internal/api ./internal/contract
```

原生测试工具提取**生产** `decode`、`parse` 和 `write` 方法，以 C++11 警告即错误编译，并使用
带边界检查的 BitVector 测试替身。它测试中文、混合 BMP、GSM7 回归、带 class 的 DCS、
8/16 位拼接头、空/最大载荷、畸形长度、不支持的 DCS 和代理码元，以及解码后线上载荷不变。
它还会反向应用补丁并验证原始代码拒绝 DCS `0x08`。Go 测试检查无损 UTF-8 hex → 解析器 →
API JSON 以及文档限制。

原生完整编译与双手机验收是独立门禁。2026-09-08 修订 `8466188416a7` 的发布已通过原生镜像
编译、提取方法回归/负向对照、Go race/vet 以及四套隔离镜像测试。双手机空口验收仍待完成。
请双向测试短中文文本，并将手机内容与带键观察对比；只检查元数据/错误计数，不要公开真实短信
内容或签约身份。投递延迟、寻呼、语音建立和 UHD 恢复是独立问题；本解码器变更不证明这些路径
健康。
