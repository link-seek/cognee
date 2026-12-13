# cognee 部署清单

Cognee 记忆服务 + token broker（OpenCode 长期记忆的后端）。

## 定位

**本仓是该应用部署清单的唯一真源**（catalog 模式，与 `link-seek/go-proxy` 同构）：

```
本仓 push deploy/**  → publish workflow → OCI: swr.../link-seek/cognee-manifests:latest
                                       → k8s-platform/clusters/prod/catalog/cognee.yaml（只写 URL + path）
                                       → Flux OCIRepository → Kustomization(path ./deploy) → 滚动
```

镜像构建**不在本仓**：`cognee-mcp-trial` 镜像的构建仓尚未定位（审计遗留项）；定位前本仓只维护清单。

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
