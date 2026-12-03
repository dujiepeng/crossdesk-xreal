# CrossDesk XREAL 三连屏横铺方案与调研

本项目记录基于开源远程桌面 [CrossDesk](https://github.com/dujiepeng/crossdesk)（及其底层引擎 [MiniRTC](https://github.com/dujiepeng/minirtc)）在 **XREAL AR 眼镜** 上实现远程电脑 **“三连屏横铺”** 办公体验的架构调研、可行性结论与分阶段实施计划。

- **当前版本**：`0.1.0`
- **关联 Fork 仓库**：
  - 主项目：[dujiepeng/crossdesk](https://github.com/dujiepeng/crossdesk)（已同步子模块指向个人 Fork）
  - 传输引擎：[dujiepeng/minirtc](https://github.com/dujiepeng/minirtc)

---

## 核心可行性结论

**完全可行。** 结合 [XREAL SDK 3.0+](https://docs.xreal.com/) 与 CrossDesk 现有能力：

1. **被控端（macOS / Windows）基础完备**：CrossDesk 桌面端已内置 macOS `CGVirtualDisplay` 与 Windows `usbmmidd_v2` 虚拟显示器模块，支持在无外接物理屏或有物理屏环境下扩展虚拟显示。
2. **控制端（Android 宿主 + XREAL 眼镜）基础完备**：CrossDesk 已具备基于 `arm64-v8a` JNI + MiniRTC + MediaCodec 硬解（H.264 / H.265 / AV1）的原生 Android 控制端，支持支持投屏（USB-C DP Alt Mode）的 Android 手机直接驱动 XREAL 眼镜，也支持封装为 `.aar` 接入 Unity + XREAL SDK 3.0。
3. **三连屏横铺技术路线对比与当前选型**：

| 方案 | 实现方式 | 优点 | 局限 |
| --- | --- | --- | --- |
| **方案 A：真·三路独立视频流** | 被控端同时采集并推送 3 块物理/虚拟显示器流（`Display1/2/3`），XREAL Unity 端 3 路硬解分别映射至左/中/右空间面板 | 原生操作系统多屏体验；可按注视方向对侧屏降帧省电 | 需改造多流并发采集与订阅协议；移动端 3 路并发硬解发热与带宽压力较高 |
| **方案 B：单路超宽虚拟屏（当前选型）** | 被控端按需创建 1 块 `3840×1080`（32:9，可选 `3840×1200` / `4096×1080`）超宽虚拟屏，复用单路视频流；眼镜端直接超宽全屏或在 3D 空间内按 UV 切片为左/中/右三块弧形面板 | 传输协议几乎零改动；单路硬解开销低、兼容 4096px 硬件编解码宽度上限、落地快 | 操作系统层面为单块超宽屏而非 3 块独立逻辑屏 |

---

## 文档导航

- [CrossDesk 项目学习总结](./Summary.md)：CrossDesk 仓库结构、多端形态、桌面分层架构、ID / IP 直连与安全架构、构建及版本管理体系梳理。
- [XREAL 三连屏横铺（方案 B）实施计划](./docs/xreal-ultrawide-plan.md)：面向 macOS/Windows 被控端与支持投屏 Android 手机 + XREAL 眼镜的分阶段改造计划。
- [变更日志](./changelog.md)：版本迭代与文档更新记录。
