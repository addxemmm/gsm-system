# Security policy

[English](SECURITY.md) | [简体中文](SECURITY.zh-CN.md)

## Supported versions

Security fixes are provided for the current `2.1` release line and the
`gsm-system:2.1` image. Older local images, forks and removed Python tooling are
not supported.

## Reporting a vulnerability

Use GitHub **private security advisory** on `addxemmm/gsm-system`
(Security → Advisories) when private reporting is enabled, or contact the
maintainer privately. Do not open a public issue for a suspected vulnerability and never
paste live tokens, IMSIs, SIM keys, SMS content, captures or host data. Include
the affected version/revision, image reference, minimal synthetic reproduction,
impact and any request IDs.

If a credential was exposed, revoke/rotate it first (new `GSM_API_TOKEN`, change
test SIM keys, remove leaked files), preserve a private incident record, then
clean current files **and** Git history. A normal commit does not invalidate an
already exposed secret.

## Threat model and deployment rules

| Topic | Reality |
|---|---|
| Management API auth | `GSM_API_TOKEN` empty means **anonymous** access to every API operation through Web and standalone API. A non-empty value requires one shared `Authorization: Bearer TOKEN`. |
| Network exposure | The container is privileged, maps `/dev/bus/usb` and manages RF/NAT. Never expose `18082`/`8082` to the Internet. Restrict to a trusted LAN or use an SSH tunnel/authenticated TLS proxy. |
| Transport | The application serves HTTP; bearer tokens and API data are unencrypted on the wire. Use TLS termination or SSH tunneling across untrusted links. |
| TLS proxy | Set the exact `GSM_WEB_PUBLIC_ORIGIN` when a trusted proxy terminates HTTPS; do not weaken origin checks with spoofed `X-Forwarded-*` headers. |
| Browser token | The console keeps tokens in current-page memory only and never writes them to browser storage, URLs or static assets. |
| Host/Origin checks | These are anti-CSRF/DNS-rebinding hardening, not authentication. Anonymous mode remains anonymous. |
| RF safety | Unauthorized transmission is illegal in most jurisdictions. Use only authorized spectrum, owned test SIMs/terminals, shielded rooms/enclosures and a physical RF kill path. |
| Native components | OpenBTS, smqueue, sipauthserve, Asterisk, UHD and firmware retain their own security/legal terms; see [docs/THIRD-PARTY.md](docs/THIRD-PARTY.md). |

## Secret handling

- Keep real values only in the ignored root `.env` and private server files.
  Examples (`*.example`) contain placeholders only.
- Never bake tokens into Docker build args, images, Compose files, Postman
  exports, screenshots, logs, issue reports or Git.
- Public registration/open-attendance modes are native configuration; review
  them deliberately. The lab has no PSTN connection and provides no real
  emergency-calling guarantee.
- Native SQLite databases and CDR files contain sensitive identifiers/keys or
  call metadata. Restrict permissions, back up privately and never upload them.

## Scope

This policy covers project-owned Go code, embedded console, scripts and
documentation. It does not certify native upstream components, firmware
redistribution rights, spectrum compliance or physical shielding. Report
upstream issues to the corresponding projects as well.
