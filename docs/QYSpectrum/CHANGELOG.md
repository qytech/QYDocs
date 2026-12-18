# QYSpectrum 更新日志

## 0.0.3 - 2026-12-11

### 变更

- 将默认频谱预设调整为 8192 点 Blackman 窗（`PlaybackSpectrumTap` / `QYSpectrum.createPlaybackTap` 默认 `fftSize` 由 `4096` 改为 `8192`）。
- `SpectrumProcessor` 改为惰性加载原生库 `libqy_spectrum.so`。
- 补充预设与有限性（finiteness）校验修复，并重新构建 16 KB 页对齐的 `arm64-v8a/libqy_spectrum.so`。
- Maven Central 正式坐标：`io.github.qytech:qyspectrum:0.0.3`（AAR SHA-256：`4e624b543392440a645acebfd207e0e4c95ec412d231f06d1c2f17680d5cdd0a`）。

## 0.0.2 - 2026-12-11

### 新增与修复

- 支持完整配置透传、动态频段零拷贝 `renderInto` 与暂停/恢复（`pause`/`resume`）控制。
- 统一 20 段预设，完善 PDM 校准配置标识，并将 `bandsDb` 输出钳位至 `[-80, 0]`。
- 修复释放前停止捕获与暂停状态重置问题，并升级 `libqy_spectrum.so` 为 16 KB 页对齐。
- Maven Central 正式坐标：`io.github.qytech:qyspectrum:0.0.2`。

## 0.0.1-snapshot - 2026-09-16

### 新增

- 初始预发布快照：基于 ARM NEON SIMD 与 Rust Direct JNI（`libqy_spectrum.so`）的音频频谱与弹道 VU 引擎，提供 `QYSpectrum.createCaptureSession(...)`（含 Rockchip PDM 硬件音量校准与 `CaptureSessionState` 状态机）、`PlaybackSpectrumTap` 无锁后级 PCM 接入端点与 `SpectrumFastPath`。
- Maven 坐标：`io.github.qytech:qyspectrum:0.0.1-snapshot`（仅 `arm64-v8a`，Android API 29+）。
