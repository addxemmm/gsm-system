# Documentation index / 文档索引 — gsm-system 2.1

All guides are bilingual (English followed by Chinese) and describe the single
release line `2.1`. Start with the quick start, then the usage guide, then the
topic-specific references below. Commands that touch Docker, SDR hardware or RF
run only on the SDR host.
全部文档采用中英双语，对应唯一的 2.1 发布线。建议按“快速开始 → 使用手册 → 专题
参考”阅读；涉及 Docker、SDR 或射频的命令仅在 SDR 服务器执行。

## Start here / 入门

| Document / 文档 | Contents / 内容 |
|---|---|
| [../README.md](../README.md) | Project overview, features, architecture, requirements, quick start, configuration summary, doc map / 项目总览、特性、架构、环境、快速开始与文档导航 |
| [QUICKSTART.md](QUICKSTART.md) | End-to-end first run: deploy without transmitting, inspect state, start one legal test cell, binding, SMS, voice, network, stop / 首次部署、检查、启动合法测试小区、短信、语音、网络与停止 |
| [USAGE.md](USAGE.md) | Complete operator manual: prerequisites, console tour, every workflow, API snippets, what results mean, safe stop and verification / 完整使用说明：控制台导览、全部操作流程、API 示例、结果解读与安全停止 |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Symptom → check → action tables, error codes, logs, safe recovery, FAQ / 现象→检查→处理、错误码、日志、恢复与常见问题 |

## Reference / 参考

| Document / 文档 | Contents / 内容 |
|---|---|
| [CONFIGURATION.md](CONFIGURATION.md) | Every root `.env`/Compose variable, YAML key, port, overlay, storage path and precedence rule / 全部环境变量、YAML 配置项、端口、overlay、存储路径与优先级 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components, embedded console, cell lifecycle, process names, internal ports, logging, persistence and security boundaries / 组件、内嵌控制台、生命周期、进程、端口、日志、持久化与安全边界 |
| [API.md](API.md) | Complete `/api/v1` contract: envelopes, status codes, errors, fields and pagination / 完整 `/api/v1` 契约 |
| [api/openapi.yaml](api/openapi.yaml) | Machine-readable OpenAPI 3.0 contract / 机器可读 OpenAPI 3.0 契约 |
| [../postman/README.md](../postman/README.md) | Postman import, environment variables, start modes, assertions and result interpretation / Postman 导入、变量、启动模式、断言与结果解读 |
| [../postman/gsm-system.postman_collection.json](../postman/gsm-system.postman_collection.json) | Read-only / Cell start / Mutations / Negative cases collection / 集合 |
| [../postman/gsm-system.postman_environment.example.json](../postman/gsm-system.postman_environment.example.json) | Example environment with non-secret placeholders / 无密钥示例环境 |
| [WEB-CONSOLE.md](WEB-CONSOLE.md) | Console and standalone API listeners, deployment flags, token, Host/Origin and TLS behavior / 控制台与独立 API 端口、令牌、Host/Origin 与 TLS |
| [RULES.md](RULES.md) | Operating rules: state locations, lifecycle rules, preset matrix, SMS/calls/network boundaries, change discipline / 运行规则与边界 |

## Operations / 运维

| Document / 文档 | Contents / 内容 |
|---|---|
| [DEPLOY.md](DEPLOY.md) | Preconditions, build and deploy gates, backups, upgrade, cleanup, rollback/recovery, timezone and vendor cache / 部署门禁、备份、升级、清理与恢复 |
| [OPERATIONS.md](OPERATIONS.md) | Daily operation order, health versus delivery semantics, evidence collection, degradation handling / 日常顺序、状态语义与证据采集 |
| [RELEASING.md](RELEASING.md) | Version policy, tag-triggered release pipeline, publication contents and retry rules / 版本策略与发布流水线 |
| [../docs/releases/2.1.0.md](releases/2.1.0.md) | Dated 2.1.0 release notes / 2.1.0 发布说明 |
| [RELEASE-2.1.md](RELEASE-2.1.md) | Dated deployment and acceptance record with verified limits / 部署与验收记录 |
| [AUDIT-2026-09.md](AUDIT-2026-09.md) | Historical audit record / 历史审计记录 |
| [MIGRATION.md](MIGRATION.md) | Migration from earlier layouts, removed routes/config fields and preset v1→v2 / 迁移说明 |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | How to propose changes, required checks, docs sync and commit style / 贡献流程 |
| [../SECURITY.md](../SECURITY.md) | Supported versions, threat model, reporting and secret handling / 安全政策 |

## Radio and feature notes / 射频与功能专题

| Document / 文档 | Contents / 内容 |
|---|---|
| [SDR.md](SDR.md) | Supported B210/genuine/compatible hardware, radio constraints, internal ports, ownership and evidence / SDR 硬件、射频约束与端口归属 |
| [../firmware/uhd/README.md](../firmware/uhd/README.md) | Bundled UHD/FPGA firmware provenance and checksums / 固件来源与校验 |
| [SIM.md](SIM.md) | Connection observations versus persistent subscribers, registration evidence, number binding, GPRS notes / 连接观察与签约、号码绑定 |
| [SMS-UNICODE.md](SMS-UNICODE.md) | Native Chinese SMS decoding patch, supported encodings and boundaries / 原生中文短信解码与边界 |
| [VOICE-DIAGNOSTICS.md](VOICE-DIAGNOSTICS.md) | Test numbers `2600`/`2602` and voice evidence interpretation / 测试号码与语音证据 |
| [GPRS-RECOVERY.md](GPRS-RECOVERY.md) | GPRS identity exchange, NAT gate and packet-data verification boundaries / GPRS 身份交换、NAT 与数据业务边界 |
| [UHD-RX-RECOVERY.md](UHD-RX-RECOVERY.md) | Bounded UHD receive timeout recovery and what logs mean / UHD 接收超时恢复 |
| [THIRD-PARTY.md](THIRD-PARTY.md) | Bundled native components, source/notice obligations and firmware provenance / 第三方组件与许可说明 |
| [API_LEGACY.md](API_LEGACY.md) | Historical note on retired v1 interfaces / 旧接口历史说明 |
| [legacy/README.v1.md](legacy/README.v1.md) | Archived legacy overview; historical only / 旧版说明存档，仅历史参考 |

## Documentation conventions / 文档约定

- Version labels stay `2.1` (runtime tag) / `2.1.0` (application version);
  `API v1` is the contract generation. Date-stamped records are historical
  evidence, not current instructions. 版本标签、应用版本与 API 代际含义不同；
  带日期记录是历史证据，不替代当前操作说明。
- “Healthy”, `ready`, and “submitted” describe the control plane, managed
  processes and upstream submission respectively — never delivery, RF success or
  quality. 健康、就绪与已提交均有严格边界，不等于送达、射频成功或质量。
- Never commit real tokens, IMSIs, keys, numbers, host addresses, logs or
  captures. Use the `*.example` files as templates. 不提交真实密钥、用户身份、
  号码、地址、日志或抓包。
