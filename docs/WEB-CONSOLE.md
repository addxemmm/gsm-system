[English](WEB-CONSOLE.md) | [简体中文](WEB-CONSOLE.zh-CN.md)

# Web console

## Interface tour

The screenshots below use a disposable preview with no subscriber data or RF
device. They illustrate the interface, not an operational radio acceptance.

![Chinese dashboard](images/web-console-zh.png)

![English field guide](images/web-guide-en.png)

## One image, two entry points

The static console is embedded in the Go binary. No external font/CDN, JavaScript
package download or Node process is needed in the runtime container. The Web
listener serves static files and forwards same-origin `/api/v1` requests to the
same authenticated Go handler used by the independent API listener.

```text
Browser → HOST:18082 → Go Web + embedded assets
                          └ /api/v1 → existing Go API
Postman / integration → HOST:8082 ────────────┘  optional
Native GSM / SIP / RTP / CLI remain inside the container
```

| Startup setting | Default | Meaning |
|---|---|---|
| `GSM_WEB_PORT` | `18082` | Published Web host port |
| `GSM_API_PORT` | `8082` | Published API host port, only when enabled |
| `GSM_EXPOSE_API` | `false` | Deployment-script API overlay selection |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | Use the actual LAN address to limit exposure |
| `GSM_API_TOKEN` | empty | Same optional token at both entry points |
| `GSM_WEB_PUBLIC_ORIGIN` | empty | Exact external origin behind a trusted TLS proxy |
| `TZ` | `Asia/Shanghai` | Runtime timezone |

Default Compose publishes **only 18082** and binds the separate API to container
loopback. Web must still expose `/api/v1` for interactive operations: this is
port isolation, not an authentication boundary. A blank token gives every client
able to reach Web full API access; use a trusted LAN or configure a token and TLS
termination when appropriate. Do not expose this privileged radio-management
container directly to the Internet.

## Deploy

The current source defaults to Web `18082` and API `8082`, including the internal
Web listener and Docker mapping. The already-published `v2.1.0` image and existing
containers are unchanged; they used Web `8080`. Do not mix the new Compose file
with that older image without explicitly aligning its listener configuration.
Existing `.env` values override defaults: change `GSM_WEB_PORT=8080` to `18082`
when migrating, and update bookmarks/Postman/public-origin settings as needed.

Use the normal gated deployment script. It reads Compose-resolved `.env` values
without executing that file. Enabling a different host port requires recreating
the container; radio startup is always explicit and restart policy remains `no`.

For TLS termination, explicitly set e.g. `GSM_WEB_PUBLIC_ORIGIN=https://gsm.example.invalid`.
The Web handler checks this exact origin instead of trusting arbitrary forwarded
headers. Leave it blank for direct LAN access; include no path/query/credentials.

```dotenv
# Default Web-only
GSM_WEB_PORT=18082
GSM_EXPOSE_API=false
GSM_API_PORT=8082

# Test installation: change only this flag to expose both
# GSM_EXPOSE_API=true
```

```sh
./scripts/deploy_to_ubuntu.sh --skip-build
```

`GSM_EXPOSE_API` is a deployment-script option, not built-in Compose syntax.
For inspection with direct Compose, explicitly select the same overlay:

```sh
# Web only
docker compose --env-file .env -f deploy/docker/docker-compose.yml config --services
# Both ports
docker compose --env-file .env -f deploy/docker/docker-compose.yml \
  -f deploy/docker/docker-compose.api.yml config --services
```

Do not publish SIP, RTP, TRX, CLI, SQLite or the syslog socket. Changing published
ports does not change the bridge uplink (`eth0`) or GPRS handset pool.

## Operator workflow

1. Select Chinese/English; configure a token if the server requires one. Tokens
   are never bundled into assets or inferred from server configuration.
2. Read the dashboard's live process state. Unknown, failed and stopped are
   distinct from healthy; HTTP availability does not prove handset Internet.
3. Choose a preset, enter a complete custom profile, or reuse the saved profile.
   Review and explicitly confirm start/stop operations. Browsing does not start RF.
4. Manage number bindings, send SMS, browse current-launch SMS and call records.
   Submitted SMS is not a delivery receipt; empty or unavailable fields remain
   distinguishable rather than being replaced by made-up content.
5. Inspect network forwarding/NAT and use guided GPRS troubleshooting. Native
   radio/phone confirmation is still needed for voice and packet-data acceptance.

The interface supports keyboard focus, responsive layouts, reduced-motion
preferences, visible pending/error states and request IDs. History is paginated;
visible-page polling runs every 12 seconds after the prior refresh completes and
must not silently trigger mutation or radio operations.

## Troubleshooting

The UI formats timestamps in the browser's local timezone; API timestamps retain
their server-supplied offset. Container/native/API timezone is configured by `TZ`.

- `401`: check the token in this browser session; both ports use the same token.
- Web works but Postman 8082 fails: check `GSM_EXPOSE_API` and recreate with the
  deploy script. Postman can also use Web-origin `http://HOST:18082/api/v1`.
- `degraded` is a backend observation, not a UI loading error. Inspect logs and
  process readiness before repeating start requests.
- API port isolation does not disable API access from the Web port. Authenticate
  and restrict network access according to the deployment threat model.

See [API](API.md), [deployment](DEPLOY.md), [GPRS](GPRS-RECOVERY.md),
[release process](RELEASING.md) and [acceptance record](RELEASE-2.1.md).
