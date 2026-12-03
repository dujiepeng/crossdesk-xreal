# XREAL 三连屏横铺（方案 B：单路超宽虚拟屏）实施计划

## 1. 目标与总体架构

在 **macOS / Windows 被控端** 与 **支持投屏的 Android 手机 + XREAL 眼镜控制端** 之间，采用 **方案 B（单路超宽虚拟屏）** 实现低改动、低延迟的“三连屏横铺”远程办公体验：

```mermaid
flowchart LR
    Host["被控端 (macOS / Windows)<br/>按需创建 3840×1080 超宽虚拟屏"] -->|"单路 MiniRTC 视频流<br/>(H.265 / H.264 / AV1, 32:9)"| Android["Android 宿主手机<br/>CrossDesk 原生硬解"]
    Android -->|"USB-C DP Alt Mode"| Glass["XREAL 眼镜<br/>三连屏横铺 / 曲面超宽屏"]
```

### 为什么选 `3840×1080`（32:9）作为默认超宽档位
- 大多数硬件编解码器（Windows NVENC/AMF/QSV、macOS VideoToolbox、Android MediaCodec）对 H.264/H.265 单路最大宽度为 **4096 px**，`3840×1080` 兼容几乎所有设备（而 `5760×1080` 会触发大量设备硬编/硬解失败并回退软件编解码）。
- `3840×1080` 等效于两块完整 1080p 或三块 `1280×1080` 竖长工作区并排（非常契合三栏代码/文档/终端横铺）。同时预留 `4096×1080`（约 `34:9`）和 `3840×1200`（`32:10`）作为可选档位。

---

## 2. 分阶段改造计划

### 阶段一：被控端超宽虚拟屏支持（macOS & Windows）

1. **macOS 虚拟显示器扩展**（`apps/desktop/src/platform/macos/virtual_display/headless_display.mm`）
   - 在 `CreateDisplay()` 的 `CGVirtualDisplayMode` 列表中新增超宽分辨率模式：`3840×1080`、`3840×1200`、`4096×1080`（60 / 120 Hz）。
   - 调整 `MacHeadlessDisplay::Update()` 的触发策略：在原有“无物理屏自动启用”基础上，增加可选的 **“按需/始终启用超宽虚拟屏”** 配置项，使有物理显示器的 Mac 也能切出独立超宽虚拟屏供远控。
2. **Windows 虚拟显示器扩展**（`apps/desktop/src/platform/windows/virtual_display/usbmmidd_virtual_display.cpp` 及驱动配置）
   - 检查并扩展 `usbmmidd_v2` 的分辨率预设与注册表自定义模式，支持 `3840×1080`、`3840×1200`、`4096×1080`。
   - 同样支持在有物理屏时按需开启超宽虚拟屏，并在断开最后控制端时自动清理恢复。
3. **画质与编码分辨率核查**（`apps/desktop/src/gui/features/devices/session_device_manager.cpp` 与 `deps/submodules/minirtc`）
   - 核查 `High` / `Medium` 画质档位下是否存在按宽度 `1920` 等比缩放的上限（防止 `3840×1080` 被压扁成 `1920×540`），必要时增加“超宽原生/高宽度”画质策略或按总像素预算计算缩放比例。
4. **桌面设置与配置持久化**（`config_center`、`features/settings`、`ui/main_window.slint`）
   - 增加“启用超宽虚拟屏”及分辨率预设配置（默认关闭，不影响原有用户行为）。

---

### 阶段二：Android 宿主 + XREAL 眼镜端呈现（二选一或渐进式）

#### 选项 2A：基于现有 `apps/android` 快速落地（推荐先做，适合 XREAL One 等支持原生 32:9 超宽模式的眼镜）
- **改造内容**：
  - 在 Android 端（`apps/android`）增加 **“超宽投屏 / XREAL 模式”**：
    - 支持全屏无黑边/按宽度铺满显示（适配外接显示输出到眼镜的 32:9 超宽模式）；
    - 默认请求较高宽度画质档位，并允许一键切换到被控端的超宽虚拟屏；
    - 适配外接蓝牙键鼠（隐藏虚拟鼠标条、完整转发绝对/相对鼠标与组合键）；
    - 手机屏幕可进入**息屏触控板模式**（省电防误触，同时可作为触控板操作远端光标）。
- **优点**：复用全部现有 Android 代码，不引入 Unity 工程，编译快、维护成本极低。

#### 选项 2B：新建 Unity + XREAL SDK 3.0 空间三连屏客户端（`apps/xreal-unity`）
- **适用场景**：如果眼镜本身不带硬件 3DoF/超宽模式（如 Air / Air 2 / Air 2 Pro），或者希望在 3D 空间中把超宽画面真正**UV 切分成左 / 中 / 右三块带夹角的弧形独立屏幕**并支持头部 3DoF/6DoF 悬停。
- **改造内容**：
  - 将 `apps/android` 的原生核心（MiniRTC + `rtc_bridge.cpp` + MediaCodec 解码器）封装为 `.aar` 插件，对外暴露 `SurfaceTexture` 纹理 ID 与键鼠输入接口；
  - 新建 Unity（OpenGL ES 3.0 + XREAL SDK 3.0）场景：构建左/中/右三块弧形 Mesh，将同一张 `3840×1080` 外部纹理按 UV `[0, 1/3]`、`[1/3, 2/3]`、`[2/3, 1]` 映射上屏；
  - 将射线命中或外接鼠标坐标反向映射回整张超宽屏的 `[0, 1]` 归一化坐标，通过 `crossdesk_wire` 发回被控端。

---

## 3. 版本、注释与提交规范

- 确认开启开发前，先新建独立功能分支（如 `feat/xreal-ultrawide`）。
- 严格遵循项目规范：每行新增代码编写中文注释；每次修改验证通过后使用 `scripts/version.py` 迭代版本号、更新 `changelog.md` 并执行本地 `git commit`（不自动 push）。

---

## 4. 待确认事项

在开始编码前，请确认以下 3 点：
1. **是否需要新建开发分支**（建议新建 `feat/xreal-ultrawide`）？
2. **阶段二（手机/眼镜端）优先选 选项 2A（改造现有 Android 客户端） 还是 选项 2B（新建 Unity + XREAL SDK 3.0 空间三连屏）**，或者先完成阶段一 + 2A 验证后再做 2B？
3. **当前主力开发验证的被控端是 macOS 还是 Windows**（决定我们优先联调哪一端）？
