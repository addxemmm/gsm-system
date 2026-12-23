# Contributing / 参与贡献

Thanks for helping improve `gsm-system`. This is a laboratory radio-management
tool: correctness, explicit state semantics and reproducible evidence matter
more than feature count. 感谢参与改进 `gsm-system`。这是实验室射频管理工具，正确性、
显式状态语义与可复现证据优先于功能数量。

## Before you start / 开始前

- Read [AGENTS.md](AGENTS.md), [docs/RULES.md](docs/RULES.md) and
  [docs/API.md](docs/API.md) before changing behavior.
- Never commit real tokens, IMSIs, Ki/OPc, phone numbers, host addresses, logs,
  captures, Docker databases or private `.env` files.
- Only use owned test SIMs/terminals in shielded facilities; development
  machines edit, test Go and manage Git — they do not build/run Docker, run
  resident services or emit RF.

## Workflow / 工作流

1. Work on a short-lived branch from `master` (`folk/<topic>` is fine). Keep one
   concern per pull request. 每个 PR 只做一件事。
2. Make the smallest correct change; prefer the standard library and existing
   patterns. Do not add dependencies without justification.
   改动最小且正确，优先标准库与现有模式，不随意新增依赖。
3. Update behavior, tests and documentation together:
   - API/shape change: update `internal/api`, `docs/API.md`,
     `docs/api/openapi.yaml`, `postman/`, and `internal/contract` tests as one
     change set.
   - Configuration change: update `configs/app.yaml.example`, `.env.example`,
     `docs/CONFIGURATION.md` and the relevant deployment guide.
   - Console change: keep `internal/webui/static` assets embedded-only (no CDN);
     update `docs/WEB-CONSOLE.md` / `docs/USAGE.md` when visible behavior changes.
   - Operation/safety rule change: update `docs/RULES.md`,
     `docs/OPERATIONS.md` and, when applicable, `docs/TROUBLESHOOTING.md`.
4. Remove obsolete code, routes, docs and tests instead of keeping compatibility
   shims. Release 2.1 deliberately removed legacy root routes and config fields.
   清理废弃代码、路由、文档与测试，不保留兼容垫片。

## Checks / 检查

Development machine (no Docker/RF) / 开发机（不运行 Docker/射频）：

```bash
gofmt -l .
go vet ./...
go test ./...
# Optional race check when the toolchain supports it / 工具链支持时执行竞态检查：
go test -race ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/gsm-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

Optional JS/Postman checks (Node) / 可选前端与 Postman 检查：

```bash
node scripts/tests/postman_start_modes.test.cjs
node scripts/tests/web_ui.test.cjs
```

Offline deployment contract checks / 离线部署契约检查：

```bash
sh deploy/docker/test-persistent-state.sh
sh deploy/docker/test-timezone.sh
sh scripts/tests/test_prefetch_vendor.sh
sh scripts/tests/test_build_contract.sh
sh scripts/tests/test_deploy_to_ubuntu.sh
sh scripts/tests/test_tag_release.sh
sh scripts/tests/test_publication_inputs.sh
```

SDR server only / 仅在 SDR 服务器执行：

- Docker image builds, isolated image suites (`scripts/tests/test_*_image.sh`)
  and the gated deployment script.
- RF/handset acceptance. A PR affecting radio, SMS, voice, GPRS or USB behavior
  must describe the exact hardware, image digest/revision, commands and observed
  evidence (sanitized).
  影响射频、短信、语音、GPRS 或 USB 行为的改动必须附脱敏后的真机/服务器验证证据。

Never claim that local Go tests or HTTP health checks prove RF acceptance.
本地 Go 测试与 HTTP 健康检查不证明射频验收。

## Commit and PR style / 提交与 PR 规范

- Bilingual commit subject: `<scope>: <what> / <中文说明>`, for example
  `docs: add operator guide / 补全使用说明`. One logical change per commit.
- PR description: problem, change, docs/API updated, commands run with results,
  and any RF acceptance limit. Link related issues.
  提交与 PR 说明问题、改动、同步文档、执行的命令与结果以及未做的验收。
- Keep `VERSION` and runtime tags aligned with the release policy in
  `docs/RELEASING.md`; do not bump versions or publish images in a normal PR.
  普通 PR 不修改版本策略或发布镜像。

## Reporting bugs / 缺陷报告

Include version/revision (`gsm-system --version`), Compose file and overrides,
`GET /api/v1/health`, `/cell`, `/profile` (redacted), relevant container/native
logs, SDR model, band/channel and steps already tried. Never include real
secrets or full subscriber databases. 报告附版本、编排、脱敏状态、日志、硬件与现场步骤，
不要公开真实密钥或完整数据库。

Security issues go through [SECURITY.md](SECURITY.md), not public issues.
安全问题走安全政策的私密渠道。
