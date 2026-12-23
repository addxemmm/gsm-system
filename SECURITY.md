# Security policy / 安全政策

## Supported versions / 支持版本

Security fixes are provided for the current `2.1` release line and the
`gsm-system:2.1` image. Older local images, forks and removed Python tooling are
not supported. 仅当前 2.1 发布线与 `gsm-system:2.1` 镜像接收安全修复；旧镜像、
分支与已移除的 Python 工具不再支持。

## Reporting a vulnerability / 报告漏洞

Use GitHub **private security advisory** on `addxemmm/gsm-system`
(Security → Advisories) when private reporting is enabled, or contact the
maintainer privately. Do not open a public issue for a suspected vulnerability and never
paste live tokens, IMSIs, SIM keys, SMS content, captures or host data. Include
the affected version/revision, image reference, minimal synthetic reproduction,
impact and any request IDs. 请通过私有渠道报告，不公开漏洞细节或真实业务数据。

If a credential was exposed, revoke/rotate it first (new `GSM_API_TOKEN`, change
test SIM keys, remove leaked files), preserve a private incident record, then
clean current files **and** Git history. A normal commit does not invalidate an
already exposed secret. 密钥暴露时先吊销/轮换并保留私下事故记录，再清理当前文件与历史。

## Threat model and deployment rules / 威胁模型与部署规则

| Topic / 主题 | Reality / 说明 |
|---|---|
| Management API auth / 管理面鉴权 | `GSM_API_TOKEN` empty means **anonymous** access to every API operation through Web and standalone API. A non-empty value requires one shared `Authorization: Bearer TOKEN`. / 令牌留空即匿名；非空为共享 Bearer 令牌 |
| Network exposure / 网络暴露 | The container is privileged, maps `/dev/bus/usb` and manages RF/NAT. Never expose `18082`/`8082` to the Internet. Restrict to a trusted LAN or use an SSH tunnel/authenticated TLS proxy. / 禁止暴露公网，仅可信网络访问 |
| Transport / 传输 | The application serves HTTP; bearer tokens and API data are unencrypted on the wire. Use TLS termination or SSH tunneling across untrusted links. / 应用为 HTTP |
| TLS proxy / TLS 代理 | Set the exact `GSM_WEB_PUBLIC_ORIGIN` when a trusted proxy terminates HTTPS; do not weaken origin checks with spoofed `X-Forwarded-*` headers. / 精确配置外部 origin |
| Browser token / 浏览器令牌 | The console keeps tokens in current-page memory only and never writes them to browser storage, URLs or static assets. / 令牌仅存页面内存 |
| Host/Origin checks / Host 与 Origin | These are anti-CSRF/DNS-rebinding hardening, not authentication. Anonymous mode remains anonymous. / 不替代鉴权 |
| RF safety / 射频安全 | Unauthorized transmission is illegal in most jurisdictions. Use only authorized spectrum, owned test SIMs/terminals, shielded rooms/enclosures and a physical RF kill path. / 仅在授权频谱与屏蔽环境使用 |
| Native components / 原生组件 | OpenBTS, smqueue, sipauthserve, Asterisk, UHD and firmware retain their own security/legal terms; see [docs/THIRD-PARTY.md](docs/THIRD-PARTY.md). / 原生组件保留各自条款 |

## Secret handling / 密钥处理

- Keep real values only in the ignored root `.env` and private server files.
  Examples (`*.example`) contain placeholders only.
- Never bake tokens into Docker build args, images, Compose files, Postman
  exports, screenshots, logs, issue reports or Git.
- Public registration/open-attendance modes are native configuration; review
  them deliberately. The lab has no PSTN connection and provides no real
  emergency-calling guarantee.
- Native SQLite databases and CDR files contain sensitive identifiers/keys or
  call metadata. Restrict permissions, back up privately and never upload them.
  原生数据库与话单含敏感数据，限制权限并私下备份，不上传。

## Scope / 范围

This policy covers project-owned Go code, embedded console, scripts and
documentation. It does not certify native upstream components, firmware
redistribution rights, spectrum compliance or physical shielding. Report
upstream issues to the corresponding projects as well. 本政策不替代上游组件、
固件授权、频谱合规或物理屏蔽验收。
