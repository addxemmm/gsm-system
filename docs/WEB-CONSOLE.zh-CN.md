[English](WEB-CONSOLE.md) | [简体中文](WEB-CONSOLE.zh-CN.md)

# Web 管理台

## 界面导览

以下截图来自无签约数据、无射频设备的一次性预览。它们仅用于展示界面，不代表实际无线业务验收。

![中文仪表盘](images/web-console-zh.png)

![英文接入指南](images/web-guide-en.png)

## 一个镜像，两个入口

静态控制台内嵌在 Go 二进制中。运行时容器不需要外部字体/CDN、JavaScript 包下载或 Node 进程。
Web 监听器提供静态文件，并将同源 `/api/v1` 请求转发给与独立 API 监听器相同的、带鉴权的 Go
处理器。

```text
浏览器 → HOST:18082 → Go Web + 内嵌资源
                          └ /api/v1 → 原有 Go API
Postman / 集成客户端 → HOST:8082 ────────────┘  可选
原生 GSM / SIP / RTP / CLI 保留在容器内部
```

| 启动配置 | 默认 | 含义 |
|---|---|---|
| `GSM_WEB_PORT` | `18082` | 发布的 Web 宿主机端口 |
| `GSM_API_PORT` | `8082` | 发布的 API 宿主机端口，仅在启用时 |
| `GSM_EXPOSE_API` | `false` | 部署脚本是否选择 API overlay |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | 使用实际 LAN 地址以限制暴露面 |
| `GSM_API_TOKEN` | 空 | 两个入口共用同一可选令牌 |
| `GSM_WEB_PUBLIC_ORIGIN` | 空 | 可信 TLS 代理后的精确外部 origin |
| `TZ` | `Asia/Shanghai` | 运行时区 |

默认 Compose **只发布 18082**，独立 API 绑定到容器回环。Web 仍必须公开 `/api/v1` 以支持交互
操作：这是端口隔离，不是鉴权边界。令牌留空时，任何能访问 Web 的客户端都拥有完整 API 访问权；
请使用可信 LAN，或在适当时配置令牌与 TLS 终止。不要将此具有射频管理权限的容器直接暴露到
互联网。

## 部署

当前源码默认使用 Web `18082` 与 API `8082`，包括容器内 Web 监听与 Docker 端口映射。已发布的
`v2.1.0` 镜像与现有容器保持不变；它们使用 Web `8080`。未经显式对齐监听配置，不要把新的
Compose 文件与该旧镜像混用。现有 `.env` 值会覆盖默认值：迁移时请将 `GSM_WEB_PORT=8080` 改为
`18082`，并按需更新书签、Postman 与 public-origin 设置。

请使用正常的带门禁部署脚本。它读取 Compose 解析后的 `.env` 值，而不执行该文件。启用不同的
宿主机端口需要重建容器；射频启动始终是显式的，重启策略仍为 `no`。

TLS 终止时显式设置例如 `GSM_WEB_PUBLIC_ORIGIN=https://gsm.example.invalid`。Web 处理器会校验
这个精确 origin，而不信任任意转发头。直连 LAN 时留空；不要包含路径/查询/凭据。

```dotenv
# 默认仅 Web
GSM_WEB_PORT=18082
GSM_EXPOSE_API=false
GSM_API_PORT=8082

# 测试安装：仅改此标志即可暴露两个端口
# GSM_EXPOSE_API=true
```

```sh
./scripts/deploy_to_ubuntu.sh --skip-build
```

`GSM_EXPOSE_API` 是部署脚本的选项，不是 Compose 内建语法。直接用 Compose 检查时，请显式选择
相同的 overlay：

```sh
# 仅 Web
docker compose --env-file .env -f deploy/docker/docker-compose.yml config --services
# 两个端口
docker compose --env-file .env -f deploy/docker/docker-compose.yml \
  -f deploy/docker/docker-compose.api.yml config --services
```

不要发布 SIP、RTP、TRX、CLI、SQLite 或 syslog socket。更改发布端口不会改变 bridge 出口网卡
（`eth0`）或 GPRS 手机地址池。

## 操作流程

1. 选择中文/英文；服务端要求时配置令牌。令牌绝不打包进页面资源，也不会从服务端配置推断。
2. 查看仪表盘中的实时进程状态。未知、失败、停止与健康彼此区分；HTTP 可达不能证明手机能上网。
3. 选择预设、输入完整的自定义配置，或复用已保存的配置。审阅并显式确认启动/停止操作。仅浏览
   不会启动射频。
4. 管理号码绑定、发送短信、查看本次启动的短信与通话记录。已提交短信不是送达回执；空字段或
   不可用字段保持可区分，不用编造内容替代。
5. 检查网络转发/NAT 并使用引导式 GPRS 排障。语音和分组数据验收仍需要原生射频/手机确认。

界面支持键盘焦点、响应式布局、减少动画偏好、可见的待处理/错误状态以及请求 ID。历史记录分页；
可见页轮询在上一轮刷新完成后每 12 秒执行一次，且不得静默触发写操作或射频操作。

## 排错

界面按浏览器本地时区格式化时间戳；API 时间戳保留服务端提供的偏移。容器/原生/API 时区由 `TZ`
配置。

- `401`：检查此浏览器会话中的令牌；两个端口使用相同令牌。
- Web 正常但 Postman 8082 失败：检查 `GSM_EXPOSE_API` 并使用部署脚本重建。Postman 也可以使用
  Web 同源的 `http://HOST:18082/api/v1`。
- `degraded` 是后端观测状态，不是页面加载错误。在重复发送启动请求前，请先检查日志与进程就绪
  状态。
- API 端口隔离不会禁用 Web 端口的 API 访问。请根据部署威胁模型配置鉴权并限制网络访问。

参见 [API.zh-CN.md](API.zh-CN.md)、[部署](DEPLOY.zh-CN.md)、
[GPRS](GPRS-RECOVERY.zh-CN.md)、[发布流程](RELEASING.zh-CN.md)与
[验收记录](RELEASE-2.1.md)。
