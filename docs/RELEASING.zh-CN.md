[English](RELEASING.md) | [简体中文](RELEASING.zh-CN.md)

# 版本、自动发版与镜像同步

## 版本规则

| 项目 | 契约 |
| --- | --- |
| 发布线 | **2.1**，用户明确要求前保持不变 |
| 源码版本 | `VERSION`，当前为 **2.1.0**，仅在审阅后修改，从不自动升版 |
| Git 标签与 GitHub Release | **v2.1.0**，绑定到唯一确切提交 |
| 固定版本镜像 | **addxemmm/gsm-system:2.1.0**，绝不用不同产物替换 |
| 发布线别名 | **addxemmm/gsm-system:2.1**，验证通过后更新 |
| 持久标识 | Manifest `sha256` 摘要 + 完整 Git 提交 |
| 现有服务器 | **gsm-system:2.1**，仅显式部署 |

不发布 `latest`、带 revision 尾号公开标签，不自动升版，也不自动重启服务器。普通提交运行
CI，而不是 Docker Hub 发布。未来经明确批准的补丁版本（例如 `2.1.1`）会生成 `v2.1.1`、
镜像 `2.1.1` 并更新别名 `2.1`。旧版本的完整版本镜像和发布记录保留。

## 自动化流程

```text
已审核的 main 提交
       │
       ├─ dry-run：完整流水线但不上传（可选）
       └─ 推送 vX.Y.Z
                ↓
       校验 tag + VERSION + 祖先关系
                ↓
       获取固定版本上游源码
                ↓
       Go + Web + Postman + 契约测试
                ↓
       构建 + 五套隔离镜像测试
                ↓
       推送已测试的镜像 ID
                ↓
       校验摘要 + 更新 2.1 别名
                ↓
       双语 Release + 源码包
```

`.github/workflows/release.yml` 在临时 GitHub Linux runner 上执行。全新检出由
`scripts/prefetch_vendor.sh` 补全，校验固定提交、子模块与 coredumper 归档校验和。构建缓存
加速后续运行。不会导出现网容器、数据卷、日志或运维 `.env`。SDR 服务器上未安装自托管 runner，
也不使用 USB/射频访问。

五套最终镜像测试覆盖主叫号码、持久化/Asterisk/ODBC/时区、短信、预设和 Web。它们**不能**
证明手机射频、通话质量、短信时延或 GPRS 互联网连通性。硬件验收单独记录在
[2.1 历史记录](RELEASE-2.1.md)中。

## GitHub 配置

仓库 **addxemmm/gsm-system** → Settings → Secrets and variables → Actions：

| 类型 | 名称 | 值 |
| --- | --- | --- |
| Secret | `DOCKERHUB_USERNAME` | Docker Hub 账号 |
| Secret | `DOCKERHUB_TOKEN` | 该镜像仓库读写 PAT |
| Variable | `DOCKERHUB_IMAGE` | `addxemmm/gsm-system` |

不要把令牌值放入 Git、命令参数、Postman 或发布说明。PR 不会获得发布凭据。YAML 不会更改
仓库可见性。

如需注册中心强制不可变，请仅对完整版本配置 Hub 不可变标签规则，例如
`^[0-9]+\.[0-9]+\.[0-9]+$`；保持 `2.1` 可变。工作流同时会串行化发布并检查既有产物。
请保护 `main` 与 `v*` 标签，防止未经审阅的修改、强推和删除。这些账号设置与工作流文件相互
独立。
[Docker 不可变标签](https://docs.docker.com/docker-hub/repos/manage/hub-images/immutable-tags/)。

## 后续发版

1. 更新代码、双语文档和带日期的历史记录。**仅在明确批准时**才修改 `VERSION`。同步添加
   对应的双语 `docs/releases/X.Y.Z.md`；工作流会将其附加到自动生成的校验/摘要记录中。
2. 测试、提交、推送并合并到 `main`。在 Actions 中以 `dry_run=true` 运行 release，执行完整
   云端构建/测试但不上传。
3. 在已验收提交的干净工作区中：

   ```sh
   sh scripts/tag_release.sh --plan
   sh scripts/tag_release.sh --push
   ```

   该辅助脚本读取**已提交**的 VERSION，确认 main 包含该提交，然后创建并推送注解标签。
   它从不会升版或移动标签。`GSM_GIT_REMOTE` 默认为 `github`。
4. 查看 Actions → release。成功后会生成双语说明、摘要和源码附件。部署到 SDR 服务器仍需
   单独显式操作。

标签必须使用用户/应用凭据推送。工作流使用 GITHUB_TOKEN 推送标签不会触发另一个 push 工作流；
此处不存在隐藏的自动升版任务。
[GitHub 触发条件](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)。

## 重试与故障处理

- 对**既有**版本标签重新运行失败的 Actions 任务或重新派发。绝不要为了重跑而删除/移动已发布
  的标签。
- 认证、限流和网络错误不能证明版本不存在。重试前应先确认既有内容匹配。
- 推送成功但创建 Release 失败可能留下没有 Release 的镜像。请续跑同一版本；不要用重新构建的
  产物覆盖它。
- 首次推送镜像前会创建一个草稿检查点。如果大型源码附件上传中断，请保留现有草稿/附件，并在
  重试前补齐缺失的匹配附件。更新别名和发布前会检查必需附件；不完整的源码包不会被静默发布。
- 旧版本重试不得使 `2.1` 回退。发布后若源码有变化，需要显式批准新的补丁版本。请在创建不可变
  版本标签前修复失败的 dry-run。

## 拉取与部署

```sh
docker pull addxemmm/gsm-system:2.1
# 固定版本
docker pull addxemmm/gsm-system:2.1.0
# 按不可变 digest 拉取时，可复制 GitHub Release 中的命令。
```

拉取不会启动容器。部署仍沿用既有门禁与站点配置，并保留外部业务卷。默认 Web 为 18082；
独立 API 8082 需要 overlay。发布不会改变当前测试服务器的双端口设置。参见
[部署](DEPLOY.zh-CN.md)与 [Web](WEB-CONSOLE.zh-CN.md)。

## 分发内容

种子数据库在进入最终镜像前会重建，排除签约/消息数据与已删除的 SQLite 页。发布同时附带原生
声明与对应源码包，包含固定源码、本地兼容性修改和构建说明，不含现网运维数据。检查覆盖显式
结构/白名单，并非全面的无密或法律合规认证。

OpenBTS、UHD、Asterisk 和固件各自适用其条款；项目 MIT 许可不能替代它们。克隆板固件有供应商
来源记录，但未附再分发授权。参见[第三方清单](THIRD-PARTY.zh-CN.md)。

## 旧手动工具

`go run ./scripts/release` 仍保留用于历史服务器镜像提升与摘要校验。其内部 revision 标签/手动
标志**不是**正常的新发布路径。请使用上述工作流与标签辅助脚本。
