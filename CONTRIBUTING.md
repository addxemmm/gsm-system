# Contributing

[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md)

Thanks for helping improve `gsm-system`. This is a laboratory radio-management
tool: correctness, explicit state semantics and reproducible evidence matter
more than feature count.

## Before you start

- Read [AGENTS.md](AGENTS.md), [docs/RULES.md](docs/RULES.md) and
  [docs/API.md](docs/API.md) before changing behavior.
- Never commit real tokens, IMSIs, Ki/OPc, phone numbers, host addresses, logs,
  captures, Docker databases or private `.env` files.
- Only use owned test SIMs/terminals in shielded facilities; development
  machines edit, test Go and manage Git — they do not build/run Docker, run
  resident services or emit RF.

## Workflow

1. Work on a short-lived branch from `main` (`folk/<topic>` is fine). Keep one
   concern per pull request.
2. Make the smallest correct change; prefer the standard library and existing
   patterns. Do not add dependencies without justification.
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

## Checks

Development machine (no Docker/RF):

```bash
gofmt -l .
go vet ./...
go test ./...
# Optional race check when the toolchain supports it:
go test -race ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/gsm-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

Optional JS/Postman checks (Node):

```bash
node scripts/tests/postman_start_modes.test.cjs
node scripts/tests/web_ui.test.cjs
```

Offline deployment contract checks:

```bash
sh deploy/docker/test-persistent-state.sh
sh deploy/docker/test-timezone.sh
sh scripts/tests/test_prefetch_vendor.sh
sh scripts/tests/test_build_contract.sh
sh scripts/tests/test_deploy_to_ubuntu.sh
sh scripts/tests/test_tag_release.sh
sh scripts/tests/test_publication_inputs.sh
```

SDR server only:

- Docker image builds, isolated image suites (`scripts/tests/test_*_image.sh`)
  and the gated deployment script.
- RF/handset acceptance. A PR affecting radio, SMS, voice, GPRS or USB behavior
  must describe the exact hardware, image digest/revision, commands and observed
  evidence (sanitized).

Never claim that local Go tests or HTTP health checks prove RF acceptance.

## Commit and PR style

- Bilingual commit subject: `<scope>: <what> / <中文说明>`, for example
  `docs: add operator guide / 补全使用说明`. One logical change per commit.
- PR description: problem, change, docs/API updated, commands run with results,
  and any RF acceptance limit. Link related issues.
- Keep `VERSION` and runtime tags aligned with the release policy in
  `docs/RELEASING.md`; do not bump versions or publish images in a normal PR.

## Reporting bugs

Include version/revision (`gsm-system --version`), Compose file and overrides,
`GET /api/v1/health`, `/cell`, `/profile` (redacted), relevant container/native
logs, SDR model, band/channel and steps already tried. Never include real
secrets or full subscriber databases.

Security issues go through [SECURITY.md](SECURITY.md), not public issues.
