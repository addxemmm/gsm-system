[English](DEPLOY.md) | [简体中文](DEPLOY.zh-CN.md)

# 部署 2.1

## Docker Hub 镜像

使用已核验的注册中心镜像时，显式导出 `GSM_IMAGE=addxemmm/gsm-system:2.1`，并使用
`--skip-build --skip-cleanup`。请先拉取并检查镜像；将 `GSM_VERSION` 与 `GSM_REVISION` 设为
其经审阅的版本/revision 标签，而不是本地检出的 revision。部署会保留镜像身份与健康门禁，
阻止替换容器时的隐式构建/拉取，并拒绝其他仓库/标签覆盖。切换前请对比已发布 revision 与已
安装应用：新拉取的注册中心标签仍可能包含更旧的代码。站点 Compose 的 Web 监听覆盖会保留
`18082`，即使旧镜像默认使用 `8080`。仅导出 `GSM_IMAGE`；不要把密钥放到命令行。

在与其他项目共享的主机上，为部署脚本加上 `--skip-cleanup`，以保留全部镜像身份、HTTP 与二进制
健康门禁，同时跳过自动清理。随后只移除经过明确核验的过时 GSM 对象；在确认跨项目影响前，不要
运行全局构建缓存清理。此选项不会跳过健康检查，也不会删除数据卷。

> 开发机仅编辑、测试 Go 并同步已提交源码。Docker 构建、容器变更、SDR 探测及射频验收均在
> SDR 主机执行。

2.1 发布恰好使用：

- `deploy/docker/Dockerfile`；
- `deploy/docker/docker-compose.yml`；
- 可选的 `deploy/docker/docker-compose.api.yml`，用于显式发布 API；
- Compose 项目 `gsm-system-live`；
- Compose 服务 `gsm-system`，容器 `gsmsystem-uhd4`；
- 外部卷 `docker_gsm-data`；
- 单一运行时镜像标签 `gsm-system:2.1`；应用/OCI 版本保持 `2.1.0`，精确源码 revision 保留在
  OCI/二进制元数据中。

旧的 `.uhd4` Docker/Compose 定义已退役。Artix-7 兼容板卡不存在 Xenial 生产回退方案。

### 容器仅手动启动

Compose 设置 `restart: "no"`：GSM 容器不会随宿主机/Docker 重启自动启动，也不会在退出后自动
重启。Docker 自身及其他容器保留现有策略。显式执行部署仍会启动管理容器；它不会自动启动射频
小区。

对于现有容器，可在不中断当前运行的情况下仅修改重启策略，然后核验：

```bash
docker update --restart=no gsmsystem-uhd4
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' gsmsystem-uhd4
# 预期：no
```

重启后需要时手动启动现有容器：`docker start gsmsystem-uhd4`。然后按照
[QUICKSTART.zh-CN.md](QUICKSTART.zh-CN.md) 检查状态、按需重新应用停止态 NAT，并通过 API 显式
启动小区。新代码/配置部署请改用带门禁的发布脚本。

## 1. 前置检查

默认发布端口为 Web `18082`；独立 API 不在宿主机发布，并在容器内绑定回环。在根 `.env` 中设置
`GSM_EXPOSE_API=true`，可让该部署脚本同时发布 API `8082`。宿主机端口可通过 `GSM_WEB_PORT`
与 `GSM_API_PORT` 修改。参见 [WEB-CONSOLE.zh-CN.md](WEB-CONSOLE.zh-CN.md)。测试环境可显式
同时开放两个端口。

在 `HOST` 上：

```bash
docker --version
docker compose version
lsusb | grep 2500
ss -tlnp | grep -E ':18082[[:space:]]' || echo '18082 is free'
# 仅显式开放独立 API 时检查
ss -tlnp | grep -E ':8082[[:space:]]' || echo '8082 is free'
ip route
docker network ls
docker volume inspect docker_gsm-data >/dev/null || docker volume create docker_gsm-data
```

生产服务使用自己的 Docker bridge，默认 `172.31.240.0/24`。在 `compose up` 前请确认该子网不与任何
宿主机、LAN、VPN、LTE、容器或路由网络重叠；需要时在 `.env` 中设置不同的、不重叠的
`GSM_BRIDGE_SUBNET`。它还必须与 OpenBTS 手机/GPRS 地址池 `192.168.99.0/24` 保持分离。

操作者必须无需交互式 sudo 即可访问 Docker。当前运维策略仅保留活动的 `gsm-system:2.1` 镜像，
不保留停止的回滚容器。每次健康部署都会移除被取代的 GSM 标签/镜像、停止的托管 GSM 容器以及
未使用的 Docker 构建缓存。LTE 容器、LTE 镜像和外部业务数据卷保持不变。

## 2. 启动配置与上游源码缓存

### 项目时区

在创建容器前，在根 `.env` 中设置 `TZ=Asia/Shanghai`（默认，UTC+08:00），或其他已安装的 IANA
名称，例如 `Asia/Hong_Kong` 或 `UTC`。同一设置控制容器 `date`、Go/原生日志以及 API 时间戳
展示。非法名称会明确导致启动失败。这改变时区展示，而非宿主机/内核时钟；不要手动给系统时间
加八小时。独立 Go 的 YAML 设置为 `timezone`；非空 `TZ` 环境变量优先。部署时区变更后需重建容器
生效。CDR 文件仍以 UTC 存储，仅在查询时转换。

短信查询限于本管理进程识别的最新一次小区启动。容器/API 重建后，在新的小区启动建立边界前，
`GET /api/v1/sms` 返回空的 current_start 视图。持久日志与签约绑定保持完整；历史轮次不会使用
新时区重新标注。

全新数据卷会初始化 `GPRS.Enable=1`、两个 C0 分组数据信道以及
`GGSN.DNS=${GSM_GPRS_DNS:-1.1.1.1}`。DNS 必须是可达的上游 IPv4 解析器，而不是容器/宿主机回环
桩。现有 OpenBTS 数据库设置（包括主动禁用的 GPRS 服务）在重建时保留。这仅初始化分组数据
配置；它不会启动小区，也不证明手机能上网。参见 [SIM 与 GPRS 验收](SIM.zh-CN.md)。

多阶段 Dockerfile 从固定版本的服务器端 `third_party/` 缓存构建上游 UHD/OpenBTS 组件。请在
服务器上初始化或核验它：

```bash
cd ~/gsm-system
./scripts/prefetch_vendor.sh
```

构建会核验 `third_party/REVISION_MANIFEST.tsv`。Python/Mako 是上游 UHD 构建阶段依赖，不是项目
自有的管理面运行时。

## 3. 同步已提交 HEAD

在 Windows PowerShell 中：

```powershell
pwsh -NoProfile -File scripts/deploy_from_windows.ps1 -HostAlias vm-sdr
# 可选远程构建 gsm-system:2.1；不运行 compose up：
pwsh -NoProfile -File scripts/deploy_from_windows.ps1 -HostAlias vm-sdr -Build `
  -ComposeFile deploy/docker/docker-compose.yml -ProjectName gsm-system-live
```

脚本归档已提交的 `HEAD`，使用唯一的远程暂存目录，镜像受跟踪的目录树，保留运维持有的
`third_party/`、`.git`、env 与发布 revision 输入，并记录 12 位 revision。未提交或未跟踪的改动
不会被部署。

## 4. 备份旧状态

停止旧小区并暂停所有配置/签约写入。替换旧容器前，请将以下内容作为一个运维集合一起备份：

1. `/etc/OpenBTS/OpenBTS.db`；
2. `/etc/OpenBTS/sipauthserve.db`；
3. `/etc/OpenBTS/smqueue.db`；
4. `/var/lib/asterisk/sqlite3dir/sqlite3.db`；
5. `/var/log/asterisk/cdr-csv/Master.csv`（如存在）。

对每个数据库使用 SQLite `.backup`、`umask 077`、权限 `0600` 和 `PRAGMA quick_check`。在
`/data/backups/pre-2.1-STAMP/` 下保存带时间戳的副本，并且仅在所有检查成功后初始化对应的
`/data/state/` 文件。
四份数据库逐一使用 SQLite 在线备份并检查；CDR 同批复制。不得混用不同批次作为回滚集。

示例骨架（仅在检查之后替换 `OLD_CONTAINER`）：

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

不要使用 `docker compose down -v`；外部卷归运维持有，必须在项目替换后继续存在。禁止将删卷作为
普通升级或回滚步骤。

## 5. 构建、启动与发布

在 Windows `-Build` 流程之后，先运行无射频的镜像测试，再部署已构建好的稳定运行标签：

```bash
cd ~/gsm-system
scripts/tests/test_image.sh gsm-system:2.1
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live --skip-build
```

镜像测试不访问 USB/射频，并检查 OCI/Go 身份、上游清单、`/dev/log`、重建后的原生数据库/CDR
持久化，以及实际的 Asterisk ODBC/CDR 模块/拨号计划加载。

服务器端集成式预取/构建/部署流程：

```bash
cd ~/gsm-system
./scripts/prefetch_vendor.sh
./scripts/deploy_to_ubuntu.sh \
  --compose-file deploy/docker/docker-compose.yml \
  --project-name gsm-system-live
```

脚本解析 `VERSION` 与 12 位源码 revision，仅构建 `gsm-system:2.1`。部署前它会校验 OCI
版本/revision 标签以及 `gsm-system --version`；随后校验 Compose 镜像 ID，轮询非射频
`/api/v1/cell` 端点，并运行状态感知的二进制健康探针。只有在所有门禁都通过后，它才会删除停止的
托管 GSM 容器、被取代的 GSM 标签/镜像以及未使用的构建缓存。它从不运行 `system prune`，也不会
移除卷、网络、LTE 容器或 LTE 镜像。

### API 鉴权

将 `.env.example` 复制到仓库根 `.env`。`GSM_API_TOKEN=` 留空关闭 Bearer 鉴权；非空值启用。
部署脚本不通过 `source`/`eval` 加载该文件，而是在新容器内运行 HTTP 探针，因此仅配置在 `.env`
中的令牌无需 shell 导出也能工作。绝不提交 `.env` 或打印其值。

`GSM_BIND_ADDRESS` 为唯一发布的端口 TCP 8082 选择宿主机绑定地址。其示例值 `0.0.0.0` 监听所有
宿主机接口；使用 SDR 主机的 LAN 地址可仅绑定该接口。不要发布 SIP 5060、OpenBTS 5062、
smqueue 5063、sipauthserve 5064、CLI 49300、TRX 5700 或任一 RTP 范围：这些原生组件在同一个
容器内通信。请继续在宿主机防火墙中执行目标 LAN 访问策略；不要禁用或替换 Docker 的全局防火墙
规则。

### host 网络存档迁移

`network` 字段仍为必填，但在 bridge 网络下它指定 GSM 容器**内部**的接口。使用这份单网络
Compose 文件时，该接口为 `eth0`。在重建旧的 host 网络部署前，保持小区停止，并原子地将
`/data/last_start.json` 中的宿主机 NIC（例如 `ens33`）改为 `eth0`。以相同方式更新所有已保存的
用户预设，并记录修改前后的配置差异。不要仅为重写或校验该文件而启动射频；迁移只修改 `network`。

仅修改令牌/时区时，先用当前 API 凭据停止小区，再编辑根 `.env`。通过相同的发布/健康/清理门禁
应用修改后的 Compose 环境，无需重建镜像。保留与该镜像匹配的 `.release-revision`；不要将其替换
为更新的纯文档 HEAD。

```bash
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live --skip-build
```

`--skip-build` 选择已构建的 `gsm-system:2.1` 镜像，并在部署前仍检查其记录的 revision。
`--skip-health` 有意省略健康校验，因此也会跳过所有清理。

当有效环境发生变化时 Compose 会重建服务；环境未变的调用无需重建。之后每次显式小区启动都会在
射频拉起前检查并恢复缺失的 NAT。停止态 `PUT /api/v1/network` 与 `{"iface":"eth0"}` 仍可用于
独立核验。纯文档更新既不需要构建镜像，也不需要重启容器：按需仅同步文档即可。完整
`deploy_from_windows.ps1` 同步会将 HEAD 记录为 `.release-revision`，因此完整同步后应构建匹配的
镜像，而不是编辑标签来绕过不匹配检查。

Compose 使用二进制的只读 `--healthcheck`：小区停止时健康；运行时仅当 `ready=true` 才健康；
`transitioning` 与 `degraded` 不健康。探针遵循 `GSM_API_TOKEN`，不启动任何原生进程，是管理/
进程状态证据，而非射频或真机验收。

## 6. 验收顺序

1. 开发：`go test ./...`、`go vet ./...`、Linux 交叉构建。
2. 服务器：运行下方全部四套隔离镜像测试，不使用生产数据或射频。
3. 核验镜像标签/版本、Compose 镜像 ID、`/health`、`/cell`、`/profile`；确认默认仅发布 Web TCP
   18082（或在 `GSM_EXPOSE_API=true` 时同时发布 Web/API），且容器具有 `eth0`。
   默认仅 Web 端口；显式开启独立 API 时检查两个端口，原生服务端口不发布。
4. 确认 `/data/state` 数据库与 `/data/log` 的归属/权限。
5. 启动一个允许的单 ARFCN 小区；检查进程状态，不要把 `ready` 当作射频验收。
6. 接入专用测试 SIM；对比 `/connections` 与 `/subscribers`。
7. 绑定唯一测试号码；测试 2600/2602、双向短中文手机短信、安全 ASCII API 下发及独立收件时间；
   然后进行双向通话并检查真实 CDR 历史。
8. 停止小区；重建容器；验证存档/数据库/日志/CDR 持久化，并确认没有小区自动发射。

记录精确的镜像 ID/标签（`gsm-system:2.1`）、revision、时间戳、API request ID 以及原生日志。
本地测试或一次成功的 HTTP 探针本身不能证明射频就绪。管理面已于 2026-09-08 部署并完成非射频
验收。请继续将该结果与待完成的真机/射频验收区分开。

最新已部署运行时 revision 与验收证据见 [`RELEASE-2.1.md`](RELEASE-2.1.md)。已保存的出口网卡为
`eth0`；业务数据与 LTE 状态在部署和清理期间必须保持不变。

欢迎默认迁移与状态感知容器探针已有离线覆盖，但手机短信收发以及分组数据/DNS/互联网仍待端到端
验收。

离线构建/部署契约检查：

```bash
sh deploy/docker/test-persistent-state.sh
sh scripts/tests/test_prefetch_vendor.sh
sh scripts/tests/test_deploy_to_ubuntu.sh
sh scripts/tests/test_build_contract.sh
```

```powershell
pwsh -NoProfile -File scripts/tests/deploy_from_windows.Tests.ps1
```

SDR 服务器上的最终镜像验收：

```bash
for suite in test_image test_callerid_image test_sms_image test_presets_image; do
  sh "scripts/tests/${suite}.sh" gsm-system:2.1 || exit 1
done
```

各套件自行清理隔离资源。原生构建门禁还针对生产方法验证 GMM 解析、UHD 超时恢复和 UCS-2 解码，
并在提供时包含原始源码负向对照。请分开记录测试与真机验收；参见
[OPERATIONS.zh-CN.md](OPERATIONS.zh-CN.md)。

## 7. 日志与持久化

- `/data/last_start.json`：`0600`，原子写入 + fsync；
- `/data/log/smqueue.log`、`openbts-syslog.log`、`system.log`：`0600`，16 MiB，通过 Go
  `/dev/log` 收集器保留一份 `.1` 备份；
- `/data/log/openbts.log`：OpenBTS stdout，16 MiB 加一份 `.1` 备份；重启时追加，就绪检测仅取
  当前进程输出；
- `/data/log/asterisk/cdr-csv/Master.csv`：持久化的 Asterisk CDR 路径；
- `/data/state/OpenBTS/` 与 `/data/state/asterisk/`：原生数据库。

收集器仅在安全时占有 `/dev/log`；它绝不会覆盖活动 socket 或普通文件。

## 8. 当前版本恢复

服务器不保留旧 GSM 镜像或停止的回滚容器。恢复时请同步目标当前源码 revision 并重新部署当前版本；
不要选择 `OLD12SHA` 标签。仅可从明确选定的兼容备份恢复业务数据，且不得删除外部
`docker_gsm-data` 卷。
