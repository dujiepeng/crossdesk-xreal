# 变更日志（Changelog）

本文档记录 `crossdesk-xreal` 项目的所有版本与重要变更。

---

## [0.2.0] - 2026-12-03

- **修改版本**：`0.2.0`
- **修改时间**：2026-12-03
- **修改人**：dujiepeng
- **修改内容**：
  1. 在 `dujiepeng/crossdesk` 的 `dev` 分支落地 XREAL One Pro（方案 B + 选项 2A）首版功能（客户端版本迭代至 `1.7.9` / Android Build `8`）：
     - macOS 被控端新增独立 `CrossDesk Ultrawide Display`（首选 `3840×1080@60Hz`）及桌面设置开关；
     - Android 控制端新增 `XrealExternalDisplay` 外接眼镜全屏投屏、手机暗屏触控板模式及超宽自动 `High + 60fps` 画质升级；
     - 新增 `.github/workflows/release-xreal.yml`，支持自动打包 Android arm64 APK 与 macOS Apple Silicon `.pkg` 并发布至 GitHub Release。
  2. 同步创建本仓库 `dev` 分支并更新版本号至 `0.2.0`。

---

## [0.1.0] - 2026-12-03

- **修改版本**：`0.1.0`
- **修改时间**：2026-12-03
- **修改人**：dujiepeng
- **修改内容**：
  1. 初始化 `crossdesk-xreal` 仓库结构与版本号文件（`VERSION`）。
  2. 新增 `README.md`，汇总基于 CrossDesk + MiniRTC 在 XREAL 眼镜上实现“三连屏横铺”的可行性评估结论与方案 A/B 对比，确定以 **方案 B（单路超宽虚拟屏）** 作为优先落地路线。
  3. 提交 `Summary.md`，完整梳理 CrossDesk 项目结构、分层架构、网络与安全机制、构建与本地化规范，以及个人 Fork（`dujiepeng/crossdesk` 与 `dujiepeng/minirtc`）的子模块状态。
  4. 提交 `docs/xreal-ultrawide-plan.md`，详细规划阶段一（macOS/Windows 超宽虚拟屏与高宽度编解码适配）与阶段二（Android 现有客户端超宽投屏模式 / Unity + XREAL SDK 3.0 空间三连屏切片）的实施路线。
