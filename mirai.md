## 自构建

oss:自构建
- What:
  - 试维护 fork：[laaaaaaaaaxxxx/camoufox](https://github.com/laaaaaaaaaxxxx/camoufox)；上游：[daijro/camoufox](https://github.com/daijro/camoufox)。
- status:
  - 2026-11-21 建立维护分支；当时未自构建、发版或部署。

oss:分支
- What:
  - 镜像分支为 `main`，补丁分支为 `custom`（默认）。
- Rules:
  - `main` 只跟进 `upstream/main`；自有补丁只进 `custom`。
  - `custom` 以上游浏览器 release tag 为同步基线，初始基线为 [v158.0.1-beta.41](https://github.com/daijro/camoufox/releases/tag/v158.0.1-beta.41)。
