# cognee 部署清单

Cognee 记忆服务 + token broker（OpenCode 长期记忆的后端）。

## 定位

**本仓是该应用部署清单的唯一真源**（catalog 模式，与 `link-seek/go-proxy` 同构）：

```
本仓 push deploy/**  → publish workflow → OCI: swr.../link-seek/cognee-manifests:latest
                                       → k8s-platform/clusters/prod/catalog/cognee.yaml（只写 URL + path）
                                       → Flux OCIRepository → Kustomization(path ./deploy) → 滚动
```

镜像构建**不在本仓**。定位结论：应归 `link-seek/docker-images` 的 `docker/cognee-mcp/` 线
（与其他应用镜像同一工厂）；迁入前 `cognee-mcp-trial@sha256:5e6d33…` 作为冻结 digest 使用，
换镜像必须先在该仓加 bake、产出新 digest，再改本仓 pin。

## 结构

```
deploy/kustomization.yaml   # 唯一入口
deploy/*.yaml               # Deployment/Service/StatefulSet/IngressRoute/PVC...
```

## 约定

- 镜像以 **digest** pin（`@sha256:`），禁 tag-only；tag 漂移不可审计。
- Secret 不落库：只写 `secretKeyRef`/`secretName`，真值在集群 Secret。
- 变更流程：PR → CI → 合并 main → Flux 拉取自动滚动；回滚 = revert 提交。
- 从 k8s-platform 迁入时的逐字副本；任何后续改动只在本仓进行。

## 历史

2026-12-13 从 `k8s-platform/clusters/prod/apps-staged/cognee-trial` 迁出（逐字复制）；此前是试用实例，现转正式。

同日补入 `deploy/pvc.yaml`：`cognee-data` 原先未纳入版本管理，命名空间重建即丢失；
线上规格为 `lh-r-cog-data` / RWX / 10Gi（见 k8s-platform 审计 runbook）。

## 当前架构（2026-12-30 起）

```
cognee-ui (Deployment)  ── /api/* ──▶ cognee-api (Deployment, uvicorn 1 worker)
                                          │
                                          ├─ 关系库: Postgres (StatefulSet cognee-postgres, 10Gi RWO, postgres:18-alpine)
                                          ├─ 向量库: LanceDB 文件（/cognee-storage/system 下）
                                          ├─ 图库:   Ladybug 文件（/cognee-storage/system 下）
                                          └─ 原始数据: /cognee-storage/data（PVC cognee-data-v2, RWX 10Gi）
cognee-token-broker (Deployment) ── 用 COGNEE_USERS 换短期 JWT 给 OpenCode 插件
```

- 关系库密码：`POSTGRES_PASSWORD`（Infisical `platform-cognee` → Secret `cognee-trial-env`），
  经 `talos-prod` 的 `infisical-write-values` 写入；`cognee-postgres` 与 `cognee-api` 都只引用
  `secretKeyRef`，真值不落库。
- 2026-12-25 从 SQLite 迁移到 Postgres：迁移 Job 复制 33 张表 / 20829 行，lancedb/ladybug 文件与
  dataset UUID 未动，没有重新 embedding；2026-12-30 删除旧 SQLite 文件（`/cognee-storage/system/databases/cognee_db*`）。
- 单实例 Postgres 足够当前规模；图库/向量库仍为嵌入式文件（官方对单 Pod 形态的默认选择），
  要多副本再考虑 Neo4j / pgvector。

## 记忆采集与建图策略

- 插件 `opencode-cognee` 0.5.1（烘在 `opencode-tools` / `opencode-team` 镜像里）：
  `COGNEE_CAPTURE_MODE=add` → idle 捕获只调 `/api/v1/add`（落 raw data，不 chunk/embedding/建图、零 LLM）。
- 定时建图：CronJob `cognee-cognify-retry`（本仓 `deploy/cronjob-cognify-retry.yaml`）
  - `schedule: 0 4,16 * * *`（UTC = 北京时间 12:00 / 00:00）；
  - 对 `xieyucheng` / `yingxin` / `team` 的 dataset，凡状态不是 `DATASET_PROCESSING_STARTED`
    就触发一次后台 `POST /api/v1/cognify`，参数 `dataPerBatch=1, chunksPerBatch=1`（最多 3 并发）；
  - 既处理新 item（增量，已建图 item 跳过），也兜底重试 `DATASET_PROCESSING_ERRORED`；
  - 凭据复用 `cognee-broker-env/COGNEE_USERS`。
- `opencode-le` 是独立实例（独立账号 `le`、独立 secret `opencode-le-env/COGNEE_USERS`），
  其定时建图 CronJob `cognee-cognify-schedule` 在 `link-seek/opencode-le` 仓。
- 手动 `memory_remember` 工具仍走 `/api/v1/remember`（立刻入库+建图）。
- 注意：Cognee 没有"只 indexing 不抽图"的接口，indexing 是 `cognify` 的第一阶段；
  因此 `/add` 捕获的新记忆在下一个定时窗口跑完 `cognify` 前不可搜（`CHUNKS` 也不行）。
- 上游 OpenDesign 限流/524 失败不会自动重试，由上述 CronJob 在下一个窗口重试；
  `AUTO_RATE_LIMIT=true`（默认）在 429/超时后自动开 15 分钟 RPM 限流兜底。

## 访问与权限

- 入口 `https://cognee.linkseek.net.cn`：**灰云直连源站** `120.77.76.20`（`link-seek/cloudflare` 仓管理；
  2026-12-25 从橙云改灰云，消除经 LAX 的 1–25s 绕行），无 Cloudflare Access，登录由 Cognee UI 自身负责。
- 公网注册入口已在 Traefik 层封堵：`POST /api/v1/auth/register` 被重写到不存在路径返回 404
  （`deploy/ingressroute-cognee-ui.yaml`）；集群内部直连 API 仍可注册，属可信域。
- 账号：`xieyucheng` / `yingxin` / `team`（凭据在 `platform-cognee-broker` 的 `COGNEE_USERS`）、
  `le`（独立 secret）；`default_user@example.com` 超级账号已于 2026-12-30 停用（`is_active=false`）。
- 数据集按用户隔离：每人只能列出自己的 `u_<id>`；跨用户直接访问 dataset 返回 403（已实测）。

## 运维注意

- `cognee-api` 启动依赖 Postgres：节点故障导致 Postgres 所在节点 NotReady 时，API 会因启动卡住
  被 `startupProbe`（10s×30=300s）反复 SIGKILL（exit 137），Postgres 恢复后自动恢复；
  这是 2026-12-30 早上 27 次重启的原因，不是 OOM，也不是 LLM 限流。
- 日志里 `HFValidationError: '@cf/baai/bge-m3'` 是 tokenizer 回退到 TikToken 的警告（集群到
  huggingface.co 不通），不影响功能。
- `opencode-cognee` 的 npm publish 通道因 `NPM_TOKEN` 失效（历史已知问题），插件通过 GitHub tag
  tarball 打进镜像，不影响使用。
- 未做：Cognee 镜像迁入 `docker-images/docker/cognee-mcp`（当前冻结 digest `5e6d33…`）。

## 监控与备份

- **错误告警**：CronJob `cognee-error-watch`（本仓 `deploy/cronjob-error-watch.yaml`）每 30 分钟检查
  `xieyucheng/yingxin/team` 的 dataset 状态，发现 `DATASET_PROCESSING_ERRORED` 发邮件到
  `MAIL_DEFAULT_TO`（内容含失败 run id / error_class / started_at；同一失败 24h 内不重复提醒，状态文件
  在 PVC 上 `/cognee-storage/.cognee-error-watch-state.json`）。
- **备份**：CronJob `cognee-postgres-backup`（`deploy/cronjob-postgres-backup.yaml`）每天 18:30 UTC
  （北京 02:30）`pg_dump | gzip` 到 PVC `cognee-data-v2` 的 `/cognee-storage/backups/`，保留 7 天。
  注意：备份与数据同在 `cognee-data-v2` 卷上，只防误删/逻辑损坏，不防卷或节点级丢失；要异地备份需另接 OBS/S3。
- SMTP 配置来自 Infisical `platform-cognee`（`SMTP_HOST/PORT/USER/PASS/FROM`、`MAIL_DEFAULT_TO`）。
- 命名仍沿用 `cognee-trial` 命名空间 / `cognee-mcp-trial` 镜像 / `cognee-data-v2` PVC（实际已转生产）。

## 历史

2026-12-13 从 `k8s-platform/clusters/prod/apps-staged/cognee-trial` 迁出（逐字复制）；此前是试用实例，现转正式。
