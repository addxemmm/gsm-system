[English](DEPLOY.md) | [简体中文](DEPLOY.zh-CN.md)

# Deploy 2.1

## Docker Hub image

For a verified registry image, explicitly export
`GSM_IMAGE=addxemmm/gsm-system:2.1` and use `--skip-build --skip-cleanup`.
Pull and inspect the image first; set `GSM_VERSION` and `GSM_REVISION` to its
reviewed version/revision labels rather than the local checkout revision.
The deployment retains the identity and health gates, disables implicit build/pull
at container replacement, and rejects other repository/tag overrides.
Compare the published revision with the installed application before switching:
a newly pulled registry tag can still contain older code. The site Compose Web
listener override preserves `18082`, even when an older image defaults to `8080`.
Only export `GSM_IMAGE`; do not put secrets on the command line.

On hosts shared with other projects, use `--skip-cleanup` with the deployment
script to retain all image identity, HTTP and binary-health gates while skipping
automatic cleanup. Then remove only explicitly verified obsolete GSM objects;
do not run a global builder prune without confirming its cross-project impact.
This option does not skip health checks or remove data volumes.

> Development machines edit, test Go, and synchronize committed source only.
> Docker builds, container changes, SDR probes, and RF acceptance run on the SDR
> host.

Release 2.1 uses exactly:

- `deploy/docker/Dockerfile`;
- `deploy/docker/docker-compose.yml`;
- optional `deploy/docker/docker-compose.api.yml` for explicit API publishing;
- Compose project `gsm-system-live`;
- Compose service `gsm-system`, container `gsmsystem-uhd4`;
- external volume `docker_gsm-data`;
- the single runtime image tag `gsm-system:2.1`; application/OCI version remains
  `2.1.0`, and the exact source revision remains in OCI/binary metadata.

The former `.uhd4` Docker/Compose definitions are retired. There is no Xenial
production fallback for the Artix-7-compatible board.

### Manual container startup

Compose sets `restart: "no"`: the GSM container does not start automatically
after host/Docker restart or automatically restart after exit. Docker itself and
unrelated containers keep their existing policies. An explicit deployment still
starts the management container; it does not automatically start the radio cell.

For an existing container, change only the restart policy without interrupting
its current run, then verify it:

```bash
docker update --restart=no gsmsystem-uhd4
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' gsmsystem-uhd4
# Expected: no
```

After a reboot, manually start the existing container when needed:
`docker start gsmsystem-uhd4`. Then follow [QUICKSTART.md](QUICKSTART.md) to inspect
state, reapply stopped-state NAT if needed, and explicitly start the cell via API.
For new code/configuration deployment, use the gated release script instead.

## 1. Preconditions

The default published port is Web `18082`; the independent API is unpublished
and loopback-bound inside the container. Set `GSM_EXPOSE_API=true` in root `.env`
to let this deployment script also publish API `8082`. Host ports can be changed
with `GSM_WEB_PORT` and `GSM_API_PORT`. See [WEB-CONSOLE.md](WEB-CONSOLE.md).
The test environment may explicitly expose both ports at the same time.

On `HOST`:

```bash
docker --version
docker compose version
lsusb | grep 2500
ss -tlnp | grep -E ':18082[[:space:]]' || echo '18082 is free'
# Only for explicit standalone API exposure
ss -tlnp | grep -E ':8082[[:space:]]' || echo '8082 is free'
ip route
docker network ls
docker volume inspect docker_gsm-data >/dev/null || docker volume create docker_gsm-data
```

The production service uses its own Docker bridge, by default
`172.31.240.0/24`. Confirm that this subnet does not overlap any host, LAN,
VPN, LTE, container, or routed network before `compose up`; set a different
non-overlapping `GSM_BRIDGE_SUBNET` in `.env` when needed. It must also remain
separate from the OpenBTS handset/GPRS pool `192.168.99.0/24`.

The operator must have Docker access without interactive sudo. The current
operator policy retains only the active `gsm-system:2.1` image and no stopped
rollback container. Every healthy deployment removes superseded GSM tags/images,
stopped managed GSM containers, and unused Docker build cache. LTE containers,
LTE images, and the external business-data volume remain untouched.

## 2. Startup configuration and vendor inputs

### Project timezone

Set `TZ=Asia/Shanghai` in the root `.env` (the default, UTC+08:00), or another
installed IANA name such as `Asia/Hong_Kong` or `UTC`, before creating the
container. The same setting controls container `date`, Go/native process logs
and API timestamp display. Invalid names fail startup explicitly. This changes
timezone presentation, not the host/kernel clock; do not manually add eight
hours to system time. The standalone Go YAML setting is `timezone`; a nonempty
`TZ` environment variable takes precedence. Recreate the container to apply a
changed deployment timezone. CDR files retain UTC storage and are converted
only when queried.

SMS queries are limited to the latest cell start recognized by this management
process. After container/API recreation, `GET /api/v1/sms` returns an empty
current-start view until a new cell start establishes a boundary. Persistent
logs and subscriber bindings remain intact; historical runs are not relabeled
using the new timezone.

Fresh data volumes seed `GPRS.Enable=1`, two C0 packet-data channels and
`GGSN.DNS=${GSM_GPRS_DNS:-1.1.1.1}`. The DNS must be a reachable upstream IPv4
resolver, not a container/host loopback stub. Existing OpenBTS database settings,
including an explicitly disabled GPRS service, are preserved on recreation.
This initializes packet-data configuration; it does not start the cell or prove
handset Internet connectivity. See [SIM and GPRS acceptance](SIM.md).

The multi-stage Dockerfile builds upstream UHD/OpenBTS components from the
pinned, server-side `third_party/` cache. Initialize or verify it on the server:

```bash
cd ~/gsm-system
./scripts/prefetch_vendor.sh
```

The build verifies `third_party/REVISION_MANIFEST.tsv`. Python/Mako is an
upstream UHD builder-stage dependency, not project-owned management runtime.

## 3. Synchronize committed HEAD

From Windows PowerShell:

```powershell
pwsh -NoProfile -File scripts/deploy_from_windows.ps1 -HostAlias vm-sdr
# Optional remote gsm-system:2.1 build; does not run compose up:
pwsh -NoProfile -File scripts/deploy_from_windows.ps1 -HostAlias vm-sdr -Build `
  -ComposeFile deploy/docker/docker-compose.yml -ProjectName gsm-system-live
```

The script archives committed `HEAD`, uses a unique remote staging directory,
mirrors the tracked tree, preserves operator-owned `third_party/`, `.git`, env,
and release-revision inputs, and records the 12-character revision. Uncommitted
or untracked changes are not deployed.

## 4. Back up pre-2.1 state

Stop the old cell and pause all config/subscriber writes. Back up these as one
operational set before replacing an older container:

1. `/etc/OpenBTS/OpenBTS.db`;
2. `/etc/OpenBTS/sipauthserve.db`;
3. `/etc/OpenBTS/smqueue.db`;
4. `/var/lib/asterisk/sqlite3dir/sqlite3.db`;
5. `/var/log/asterisk/cdr-csv/Master.csv`, if present.

Use SQLite `.backup`, `umask 077`, mode `0600`, and `PRAGMA quick_check` for each
database. Store a timestamped copy below `/data/backups/pre-2.1-STAMP/` and
initialize the matching `/data/state/` files only after all checks succeed.
Back up each of the four databases with SQLite online backup and verify it; copy
the CDR in the same batch. Never mix different batches as a rollback set.

Example skeleton (replace `OLD_CONTAINER` only after inspection):

```bash
old=OLD_CONTAINER
stamp=$(date -u +%Y%m%dT%H%M%SZ)
docker inspect "$old" --format '{{range .Mounts}}{{println .Name .Destination}}{{end}}'
docker exec "$old" sh -ceu '
  umask 077
  stamp=$1
  backup=/data/backups/pre-2.1-$stamp
  mkdir -p "$backup/OpenBTS" "$backup/asterisk"
  sqlite3 /etc/OpenBTS/OpenBTS.db ".backup $backup/OpenBTS/OpenBTS.db"
  sqlite3 /etc/OpenBTS/sipauthserve.db ".backup $backup/OpenBTS/sipauthserve.db"
  sqlite3 /etc/OpenBTS/smqueue.db ".backup $backup/OpenBTS/smqueue.db"
  sqlite3 /var/lib/asterisk/sqlite3dir/sqlite3.db ".backup $backup/asterisk/sqlite3.db"
  for db in "$backup"/OpenBTS/*.db "$backup"/asterisk/sqlite3.db; do
    [ "$(sqlite3 "$db" "PRAGMA quick_check;")" = ok ]
    chmod 600 "$db"
  done
  if [ -f /var/log/asterisk/cdr-csv/Master.csv ]; then
    mkdir -p "$backup/asterisk/cdr-csv"
    cp /var/log/asterisk/cdr-csv/Master.csv "$backup/asterisk/cdr-csv/"
    chmod 600 "$backup/asterisk/cdr-csv/Master.csv"
  fi
' sh "$stamp"
```

Do not use `docker compose down -v`; the external volume is operator-owned and
must survive project replacement. Do not treat volume deletion as a normal
upgrade or rollback step.

## 5. Build, start, and publish

After the Windows `-Build` flow, run the no-RF image fixture first, then deploy
the already-built stable runtime tag:

```bash
cd ~/gsm-system
scripts/tests/test_image.sh gsm-system:2.1
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live --skip-build
```

The image test has no USB/RF access and checks OCI/Go identity, vendor manifest,
`/dev/log`, native DB/CDR persistence across recreation, and actual Asterisk
ODBC/CDR-module/dialplan loading.

For a server-side integrated prefetch/build/deploy flow:

```bash
cd ~/gsm-system
./scripts/prefetch_vendor.sh
./scripts/deploy_to_ubuntu.sh \
  --compose-file deploy/docker/docker-compose.yml \
  --project-name gsm-system-live
```

The script resolves `VERSION` and the 12-character source revision and builds
only `gsm-system:2.1`. Before deployment it verifies the OCI version/revision
labels and `gsm-system --version`; it then verifies the Compose image ID, polls
the non-RF `/api/v1/cell` endpoint, and runs the state-aware binary health probe.
Only after every gate passes does it delete stopped managed GSM containers,
superseded GSM tags/images, and unused build cache. It never runs `system prune`
or removes a volume, network, LTE container, or LTE image.

### API authentication

Copy `.env.example` to the repository-root `.env`. `GSM_API_TOKEN=` disables
Bearer authentication; a non-empty value enables it. The deploy script passes
the file to Compose without `source`/`eval`, and runs its HTTP probe inside the
new container so a token configured only in `.env` works without a shell export.
Never commit `.env` or print its value.

`GSM_BIND_ADDRESS` selects the host address for the sole published port,
TCP 8082. Its example value `0.0.0.0` listens on every host interface; use the
SDR host's LAN address to bind only that interface. Do not publish SIP 5060,
OpenBTS 5062, smqueue 5063, sipauthserve 5064, CLI 49300, TRX 5700, or either
RTP range: these native components communicate inside one container. Continue
to enforce the intended LAN access policy in the host firewall; do not disable
or replace Docker's global firewall rules.

### Host-network profile migration

The `network` field remains required, but under bridge networking it names an
interface **inside** the GSM container. With this single-network Compose file,
that interface is `eth0`. Before recreating an older host-network deployment,
keep the cell stopped and atomically change `/data/last_start.json` from a host
NIC such as `ens33` to `eth0`. Update every saved user preset the same way and
record the before/after configuration diff. Do not start RF merely to rewrite
or validate the file; the migration changes only `network`.

For token/timezone-only changes, first stop the cell using its current API
credentials, then edit root `.env`. Apply the changed Compose environment through
the same release/health/cleanup gates without rebuilding the image. Retain the
`.release-revision` matching that image; do not replace it with a newer docs-only
HEAD.

```bash
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live --skip-build
```

`--skip-build` selects the already-built `gsm-system:2.1` image and still checks
its recorded revision before deployment. `--skip-health` deliberately omits
health validation and therefore also skips all cleanup.

Compose recreates the service when the effective environment changes; an
unchanged invocation need not recreate it. Each later explicit cell start checks
and restores missing NAT before radio launch. Stopped-state `PUT /api/v1/network`
with `{"iface":"eth0"}` remains available for independent verification.
A docs-only update requires neither an image build nor a container restart:
sync only documentation if needed. Full `deploy_from_windows.ps1` sync records
HEAD as `.release-revision`, so follow a full sync with a matching build rather
than editing labels to pass the mismatch check.

Compose uses the binary's read-only `--healthcheck`: a stopped cell is healthy,
and a running cell is healthy only when `ready=true`; `transitioning` and
`degraded` are unhealthy. The probe honors `GSM_API_TOKEN`, starts no native
process, and is management/process-state evidence rather than RF or handset
acceptance.

## 6. Acceptance

1. Development: `go test ./...`, `go vet ./...`, Linux cross-build.
2. Server: all four isolated image suites below, with no production data or RF.
3. Verify image labels/version, Compose image ID, `/health`, `/cell`, `/profile`;
   confirm only Web TCP 18082 is published by default (or both Web/API when
   `GSM_EXPOSE_API=true`), and the container has `eth0`.
   By default only the Web port is published; when standalone API is explicitly
   enabled, verify both ports; native service ports are not published.
4. Confirm `/data/state` databases and `/data/log` ownership/modes.
5. Start one permitted single-ARFCN cell; check process state without treating
   `ready` as RF acceptance.
6. Attach dedicated test SIMs; compare `/connections` and `/subscribers`.
7. Bind a unique test number; test 2600/2602, short Chinese handset SMS in both
   directions, safe-ASCII API submission and independent receipt timing; then
   place a two-way call and inspect real CDR history.
8. Stop the cell; recreate the container; verify profile/database/log/CDR
   persistence and that no cell auto-transmits.

Record exact image ID/tag (`gsm-system:2.1`), revision, timestamps, API request IDs, and native
logs. Local tests or a successful HTTP probe alone do not prove RF readiness.
The management plane was deployed and its non-RF acceptance completed on
2026-09-08. Continue to distinguish that result from the pending handset/RF
acceptance.

For the latest deployed runtime revision and acceptance evidence, see
[`RELEASE-2.1.md`](RELEASE-2.1.md). The saved uplink is `eth0`; business data
and LTE state must remain unchanged across deployment and cleanup.

Welcome-default migration and the state-aware container probe have offline
coverage, but handset SMS transmit/receive and packet-data/DNS/Internet remain
pending end-to-end acceptance.

Offline build/deploy contract checks:

```bash
sh deploy/docker/test-persistent-state.sh
sh scripts/tests/test_prefetch_vendor.sh
sh scripts/tests/test_deploy_to_ubuntu.sh
sh scripts/tests/test_build_contract.sh
```

```powershell
pwsh -NoProfile -File scripts/tests/deploy_from_windows.Tests.ps1
```

Final-image checks on the SDR server:

```bash
for suite in test_image test_callerid_image test_sms_image test_presets_image; do
  sh "scripts/tests/${suite}.sh" gsm-system:2.1 || exit 1
done
```

These suites clean their own isolated containers/volumes. Native build gates
also exercise GMM parsing, UHD timeout recovery and UCS-2 decoding against
production methods, including original-source negative controls where provided.
Record tests and handset acceptance separately; see [OPERATIONS.md](OPERATIONS.md).

## 7. Logs and persistence

- `/data/last_start.json`: `0600`, atomic write + fsync;
- `/data/log/smqueue.log`, `openbts-syslog.log`, `system.log`: `0600`, 16 MiB,
  one `.1` backup via the Go `/dev/log` collector;
- `/data/log/openbts.log`: OpenBTS stdout, 16 MiB plus one `.1` backup; append on restart, with readiness detected only from the current process output;
- `/data/log/asterisk/cdr-csv/Master.csv`: persisted Asterisk CDR path;
- `/data/state/OpenBTS/` and `/data/state/asterisk/`: native databases.

The collector owns `/dev/log` only when safe; it never overwrites an active
socket or regular file.

## 8. Current-version recovery

No previous GSM image or stopped rollback container is retained on the server.
Recover by synchronizing the intended current source revision and redeploying
the current version; do not select an `OLD12SHA` tag. Restore business data only
from an explicitly selected compatible backup, without deleting the external
`docker_gsm-data` volume.
