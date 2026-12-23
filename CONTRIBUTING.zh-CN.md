# 参与贡献

[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md)

感谢参与改进 `gsm-system`。这是实验室射频管理工具，正确性、显式状态语义与可复现
证据优先于功能数量。

## 开始前

- 修改行为前请阅读 [AGENTS.md](AGENTS.md)、[docs/RULES.zh-CN.md](docs/RULES.zh-CN.md) 与
  [docs/API.zh-CN.md](docs/API.zh-CN.md)。
- 绝不提交真实令牌、IMSI、Ki/OPc、电话号码、主机地址、日志、抓包、Docker 数据库
  或私有 `.env` 文件。
- 仅在屏蔽设施中使用自有测试 SIM 与终端；开发机负责编辑、测试 Go 与管理 Git，
  不构建/运行 Docker、不运行常驻服务、不发射射频。

## 工作流

1. 从 `main` 创建短生命周期分支（`folk/<topic>` 即可），每个 PR 只做一件事。
2. 改动最小且正确，优先标准库与现有模式，不随意新增依赖。
3. 行为、测试与文档同步更新：
   - API/响应结构变更：同一变更集内更新 `internal/api`、`docs/API.md`、
     `docs/api/openapi.yaml`、`postman/` 与 `internal/contract` 测试。
   - 配置变更：更新 `configs/app.yaml.example`、`.env.example`、
     `docs/CONFIGURATION.md` 与相关部署指南。
   - 控制台变更：保持 `internal/webui/static` 仅内嵌资源（无 CDN）；可见行为变化
     时更新 `docs/WEB-CONSOLE.md` / `docs/USAGE.md`。
   - 运行/安全规则变更：更新 `docs/RULES.md`、`docs/OPERATIONS.md`，如适用同时
     更新 `docs/TROUBLESHOOTING.md`。
4. 清理废弃代码、路由、文档与测试，不保留兼容垫片。2.1 已刻意移除旧根路径与
   配置字段。

## 检查

开发机（不运行 Docker/射频）：

```bash
gofmt -l .
go vet ./...
go test ./...
# 工具链支持时执行竞态检查：
go test -race ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/gsm-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

可选前端与 Postman 检查（Node）：

```bash
node scripts/tests/postman_start_modes.test.cjs
node scripts/tests/web_ui.test.cjs
```

离线部署契约检查：

```bash
sh deploy/docker/test-persistent-state.sh
sh deploy/docker/test-timezone.sh
sh scripts/tests/test_prefetch_vendor.sh
sh scripts/tests/test_build_contract.sh
sh scripts/tests/test_deploy_to_ubuntu.sh
sh scripts/tests/test_tag_release.sh
sh scripts/tests/test_publication_inputs.sh
```

仅在 SDR 服务器执行：

- Docker 镜像构建、隔离镜像测试（`scripts/tests/test_*_image.sh`）与门禁部署脚本。
- 射频/真机验收。影响射频、短信、语音、GPRS 或 USB 行为的改动必须附脱敏后的
  硬件型号、镜像摘要/revision、命令与观察证据。

本地 Go 测试与 HTTP 健康检查不能证明射频验收。

## 提交与 PR 规范

- 中英双语提交主题：`<scope>: <what> / <中文说明>`，例如
  `docs: add operator guide / 补全使用说明`。每次提交只做一项逻辑变更。
- PR 说明问题、改动、同步的文档/API、执行的命令与结果，以及未完成的射频验收边界。
  关联相关 issue。
- 保持 `VERSION` 与运行时标签符合 `docs/RELEASING.md` 的发布策略；普通 PR 不修改
  版本或发布镜像。

## 缺陷报告

报告需包含版本/revision（`gsm-system --version`）、Compose 文件与覆盖配置、
`GET /api/v1/health`、`/cell`、`/profile`（脱敏）、相关容器/原生日志、SDR 型号、
频段/信道以及已尝试的步骤。不要公开真实密钥或完整签约数据库。

安全问题请走 [SECURITY.zh-CN.md](SECURITY.zh-CN.md) 的私密渠道，不要公开提交 issue。
