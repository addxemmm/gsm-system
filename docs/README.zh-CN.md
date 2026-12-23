# 文档索引 — gsm-system 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

所有现行文档都提供英文（规范路径）与中文（`.zh-CN.md`）版本，对应唯一的 2.1 发布线。建议按
“快速开始 → 使用手册 → 专题参考”阅读；带日期的历史记录、归档旧版说明以及法律声明/许可文件
保留原有格式并按原路径链接。涉及 Docker、SDR 或射频的命令仅在 SDR 服务器执行。

## 入门

| 文档 | 内容 |
|---|---|
| [../README.zh-CN.md](../README.zh-CN.md) | 项目总览、特性、架构、环境、快速开始、配置摘要与文档导航 |
| [QUICKSTART.zh-CN.md](QUICKSTART.zh-CN.md) | 端到端首次运行：部署但不发射、检查状态、启动一个合法测试小区、绑定、短信、语音、网络与停止 |
| [USAGE.zh-CN.md](USAGE.zh-CN.md) | 完整操作手册：前置条件、控制台导览、全部操作流程、API 示例、结果解读、安全停止与验证 |
| [TROUBLESHOOTING.zh-CN.md](TROUBLESHOOTING.zh-CN.md) | 现象 → 检查 → 处理表、错误码、日志、安全恢复与常见问题 |

## 参考

| 文档 | 内容 |
|---|---|
| [CONFIGURATION.zh-CN.md](CONFIGURATION.zh-CN.md) | 全部根 `.env`/Compose 变量、YAML 配置项、端口、overlay、存储路径与优先级规则 |
| [ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md) | 组件、内嵌控制台、小区生命周期、进程名、内部端口、日志、持久化与安全边界 |
| [API.zh-CN.md](API.zh-CN.md) | 完整 `/api/v1` 契约：响应包络、状态码、错误、字段与分页 |
| [api/openapi.yaml](api/openapi.yaml) | 机器可读 OpenAPI 3.0 契约 |
| [../postman/README.zh-CN.md](../postman/README.zh-CN.md) | Postman 导入、环境变量、启动模式、断言与结果解读 |
| [../postman/gsm-system.postman_collection.json](../postman/gsm-system.postman_collection.json) | 只读 / 小区启动 / 写操作 / 反例集合 |
| [../postman/gsm-system.postman_environment.example.json](../postman/gsm-system.postman_environment.example.json) | 无密钥占位符示例环境 |
| [WEB-CONSOLE.zh-CN.md](WEB-CONSOLE.zh-CN.md) | 控制台与独立 API 监听、部署开关、令牌、Host/Origin 与 TLS 行为 |
| [RULES.zh-CN.md](RULES.zh-CN.md) | 运行规则：状态位置、生命周期规则、预设矩阵、短信/通话/网络边界与变更纪律 |

## 运维

| 文档 | 内容 |
|---|---|
| [DEPLOY.zh-CN.md](DEPLOY.zh-CN.md) | 前置条件、构建与部署门禁、备份、升级、清理、回滚/恢复、时区与上游源码缓存 |
| [OPERATIONS.zh-CN.md](OPERATIONS.zh-CN.md) | 日常操作顺序、健康与送达语义、证据采集与降级处理 |
| [RELEASING.zh-CN.md](RELEASING.zh-CN.md) | 版本策略、标签触发的发布流水线、发布内容与重试规则 |
| [../docs/releases/2.1.0.md](releases/2.1.0.md) | 带日期的 2.1.0 发布说明 |
| [RELEASE-2.1.md](RELEASE-2.1.md) | 带日期的部署与验收记录及已验证边界 |
| [AUDIT-2026-09.md](AUDIT-2026-09.md) | 历史审计记录 |
| [MIGRATION.zh-CN.md](MIGRATION.zh-CN.md) | 从旧布局迁移、已移除路由/配置字段与预设 v1→v2 |
| [../CONTRIBUTING.zh-CN.md](../CONTRIBUTING.zh-CN.md) | 变更提交方式、必需检查、文档同步与提交规范 |
| [../SECURITY.zh-CN.md](../SECURITY.zh-CN.md) | 支持版本、威胁模型、漏洞报告与密钥处理 |

## 射频与功能专题

| 文档 | 内容 |
|---|---|
| [SDR.zh-CN.md](SDR.zh-CN.md) | 支持的 B210/正版/兼容硬件、射频约束、内部端口、归属与证据 |
| [../firmware/uhd/README.zh-CN.md](../firmware/uhd/README.zh-CN.md) | 随附 UHD/FPGA 固件来源与校验和 |
| [SIM.zh-CN.md](SIM.zh-CN.md) | 连接观察与持久签约、注册证据、号码绑定与 GPRS 说明 |
| [SMS-UNICODE.zh-CN.md](SMS-UNICODE.zh-CN.md) | 原生中文短信解码补丁、支持的编码与边界 |
| [VOICE-DIAGNOSTICS.zh-CN.md](VOICE-DIAGNOSTICS.zh-CN.md) | 测试号码 `2600`/`2602` 与语音证据解读 |
| [GPRS-RECOVERY.zh-CN.md](GPRS-RECOVERY.zh-CN.md) | GPRS 身份交换、NAT 门禁与分组数据验证边界 |
| [UHD-RX-RECOVERY.zh-CN.md](UHD-RX-RECOVERY.zh-CN.md) | 有界 UHD 接收超时恢复与日志含义 |
| [THIRD-PARTY.zh-CN.md](THIRD-PARTY.zh-CN.md) | 随附原生组件、源码/声明义务与固件来源 |
| [API_LEGACY.md](API_LEGACY.md) | 已退役 v1 接口历史说明 |
| [legacy/README.v1.md](legacy/README.v1.md) | 旧版说明存档，仅历史参考 |

## 文档约定

- 版本标签区分为 `2.1`（运行时标签）/ `2.1.0`（应用版本），`API v1` 为契约代际；
  带日期的记录是历史证据，不替代当前操作说明。
- “健康”、`ready` 与“已提交”分别只描述管理面、托管进程与上游提交，不代表送达、
  射频成功或质量。
- 不提交真实令牌、IMSI、密钥、号码、主机地址、日志或抓包；使用 `*.example` 文件
  作为模板。
