# 安全政策

[English](SECURITY.md) | [简体中文](SECURITY.zh-CN.md)

## 支持版本

仅当前 `2.1` 发布线与 `gsm-system:2.1` 镜像接收安全修复；旧镜像、分支与已移除的
Python 工具不再支持。

## 报告漏洞

在启用私密报告时，请通过 `addxemmm/gsm-system` 的 GitHub **private security
advisory**（Security → Advisories）报告，或私下联系维护者。怀疑存在漏洞时不要公开
提交 issue，也绝不粘贴真实令牌、IMSI、SIM 密钥、短信内容、抓包或主机数据。报告请
包含受影响的版本/revision、镜像引用、最小合成复现、影响以及相关请求 ID。

若凭据已暴露，请先吊销/轮换（新 `GSM_API_TOKEN`、更换测试 SIM 密钥、删除泄露
文件），保留私密事故记录，再清理当前文件**以及** Git 历史。普通提交无法使已暴露
密钥失效。

## 威胁模型与部署规则

| 主题 | 说明 |
|---|---|
| 管理面鉴权 | `GSM_API_TOKEN` 留空即通过 Web 与独立 API 对全部操作**匿名**访问；非空则共享单个 `Authorization: Bearer TOKEN`。 |
| 网络暴露 | 容器具有特权，映射 `/dev/bus/usb` 并管理射频/NAT。禁止将 `18082`/`8082` 暴露到公网，仅限可信局域网或使用 SSH 隧道/带鉴权的 TLS 代理。 |
| 传输 | 应用本身为 HTTP，令牌与 API 数据在链路上未加密；跨不可信链路时使用 TLS 终止或 SSH 隧道。 |
| TLS 代理 | 可信代理终止 HTTPS 时精确设置 `GSM_WEB_PUBLIC_ORIGIN`；不要用伪造的 `X-Forwarded-*` 头削弱 origin 校验。 |
| 浏览器令牌 | 控制台仅在当前页面内存保存令牌，不写入浏览器存储、URL 或静态资源。 |
| Host 与 Origin | 这些是防 CSRF/DNS 重绑定的加固，不替代鉴权；匿名模式仍为匿名。 |
| 射频安全 | 在大多数司法辖区未经授权发射即违法；仅使用授权频谱、自有测试 SIM/终端、屏蔽室/屏蔽箱与硬件断射频手段。 |
| 原生组件 | OpenBTS、smqueue、sipauthserve、Asterisk、UHD 与固件保留各自安全/法律条款；见 [docs/THIRD-PARTY.zh-CN.md](docs/THIRD-PARTY.zh-CN.md)。 |

## 密钥处理

- 真实值仅保存在被忽略的根 `.env` 与私有服务器文件中；示例文件（`*.example`）
  只含占位符。
- 绝不将令牌写入 Docker 构建参数、镜像、Compose 文件、Postman 导出、截图、日志、
  issue 报告或 Git。
- 公开注册/免鉴权模式属于原生配置，需审慎评估；实验环境无 PSTN 连接，也不提供
  真实紧急呼叫保证。
- 原生 SQLite 数据库与话单含敏感标识/密钥或通话元数据，应限制权限、私下备份，
  不得上传。

## 范围

本政策覆盖项目自有的 Go 代码、内嵌控制台、脚本与文档，不替代或认证上游原生组件、
固件再分发权利、频谱合规或物理屏蔽。上游问题请同时报告给对应项目。
