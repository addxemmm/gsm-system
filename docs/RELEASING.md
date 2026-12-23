[English](RELEASING.md) | [简体中文](RELEASING.zh-CN.md)

# Releases and Docker Hub

## Version policy

| Item | Contract |
| --- | --- |
| Release line | **2.1**, unchanged until explicitly requested |
| Source version | `VERSION`, currently **2.1.0**, reviewed changes only, never automatic |
| Git tag and GitHub Release | **v2.1.0**, bound to one exact commit |
| Fixed version image | **addxemmm/gsm-system:2.1.0**, never replace with a different artifact |
| Release-line alias | **addxemmm/gsm-system:2.1**, promoted after verification |
| Durable identity | Manifest `sha256` digest + full Git commit |
| Existing server | **gsm-system:2.1**, explicit deployment only |

No `latest`, revision-suffixed public tags, automatic version bumps or automatic
server restarts. Ordinary commits run CI, not a Docker Hub release. A future
explicitly approved patch such as `2.1.1` produces `v2.1.1`, image `2.1.1` and
updates alias `2.1`. Older full-version images and release records remain.

## Pipeline

```text
reviewed main commit
       │
       ├─ dry-run: full pipeline without upload (optional)
       └─ push vX.Y.Z
                ↓
       validate tag + VERSION + ancestry
                ↓
       fetch pinned native sources
                ↓
       Go + Web + Postman + contracts
                ↓
       build + five isolated image suites
                ↓
       push the tested image ID
                ↓
       verify digest + promote 2.1
                ↓
       bilingual Release + source bundle
```

`.github/workflows/release.yml` runs on ephemeral GitHub Linux runners. A fresh
checkout is completed by `scripts/prefetch_vendor.sh`, verifying pinned commits,
submodules and the coredumper archive checksum. Builder caching speeds later
runs. No live container, volume, log or operator `.env` is exported. No self-hosted
runner is installed on the SDR server and no USB/RF access is used.

Five final-image suites cover caller ID, persistence/Asterisk/ODBC/timezone, SMS,
presets and Web. They do **not** prove handset RF, call quality, SMS latency or
GPRS Internet connectivity. Hardware acceptance stays separate in
[2.1 history](RELEASE-2.1.md).

## GitHub configuration

Repository **addxemmm/gsm-system** → Settings → Secrets and variables → Actions:

| Kind | Name | Value |
| --- | --- | --- |
| Secret | `DOCKERHUB_USERNAME` | Docker Hub account |
| Secret | `DOCKERHUB_TOKEN` | Repository read/write PAT |
| Variable | `DOCKERHUB_IMAGE` | `addxemmm/gsm-system` |

Do not put token values in Git, command arguments, Postman or release notes.
PRs do not receive publication credentials. Visibility is not changed by YAML.

For registry-enforced immutability, configure a Hub immutable-tag rule for full
versions only, e.g. `^[0-9]+\.[0-9]+\.[0-9]+$`; keep `2.1` mutable. The workflow
also serializes publication and checks existing artifacts. Protect `main` and
`v*` tags against unreviewed changes, force-push and deletion. These account
settings are separate from the workflow file.
[Docker immutable tags](https://docs.docker.com/docker-hub/repos/manage/hub-images/immutable-tags/).

## Day-to-day release

1. Update code, bilingual docs and dated history. Change `VERSION` **only when
   explicitly approved**. Add matching bilingual `docs/releases/X.Y.Z.md`; the
   workflow appends it to the generated validation/digest record.
2. Test, commit, push and merge to `main`. In Actions run release with
   `dry_run=true` for full cloud build/tests without uploading.
3. From a clean checkout of the accepted commit:

   ```sh
   sh scripts/tag_release.sh --plan
   sh scripts/tag_release.sh --push
   ```

   The helper reads **committed** VERSION, verifies main contains the commit,
   and creates/pushes an annotated tag. It never bumps versions or moves tags.
   `GSM_GIT_REMOTE` defaults to `github`.
4. Follow Actions → release. Success produces bilingual notes, digest and source
   artifacts. Deployment to the SDR server remains a separate explicit action.

The tag must be pushed with a user/app credential. A workflow's GITHUB_TOKEN tag
push does not trigger another push workflow; no hidden automatic version-bump
job is used here.
[GitHub triggers](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow).

## Retry and recovery

- Re-run a failed Actions run or dispatch for the **existing** version tag. Never
  delete/move a published tag just to rerun.
- Authentication, rate-limit and network errors are not proof a version is absent.
  Existing content must match before retrying.
- Push success followed by release creation failure can leave an image without a
  Release. Resume the same version; do not overwrite it with a rebuilt artifact.
- A draft checkpoint is created before the first image push. If uploading a large
  source attachment is interrupted, retain the existing draft/assets and supply
  the missing matching attachments before retrying. Required assets are checked
  before alias promotion and publication; an incomplete source bundle is not silently
  published.
- Older-version retries must not move `2.1` backwards. Source changes after a
  publication need an explicitly approved new patch version. Fix a failed dry-run
  before creating an immutable version tag.

## Pull and deploy

```sh
docker pull addxemmm/gsm-system:2.1
# Exact version
docker pull addxemmm/gsm-system:2.1.0
# For a digest-pinned pull, copy the command from the GitHub Release.
```

Pulling does not start a container. Deployment still uses existing gates and site
configuration, preserving the external business volume. Default Web is 18082;
independent API 8082 requires the overlay. Publication does not change the current
test server's dual-port settings. See [deployment](DEPLOY.md) and [Web](WEB-CONSOLE.md).

## Publication contents

Seed databases are reconstructed before entering the final image, excluding
subscriber/message data and deleted SQLite pages. Native notices and a
corresponding-source bundle accompany publication, including pinned sources,
local compatibility changes and build instructions, not live operator data.
Checks cover explicit structures/allowlists, not a universal secret-free or
license-compliance certification.

OpenBTS, UHD, Asterisk and firmware have their own terms; project MIT does not
replace them. Clone-board firmware has vendor provenance but no included
redistribution grant. See [third-party inventory](THIRD-PARTY.md).

## Legacy tooling

`go run ./scripts/release` remains for historic server-image promotion and digest
verification. Its internal revision tags/manual flags are **not** the normal
new-release path. Use the workflow and tag helper above.
