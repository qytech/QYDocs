# QYAirPlay2 Android SDK <img src="https://img.shields.io/badge/★_推荐-Recommended-success?style=flat-square" alt="推荐" style="vertical-align: middle;">

QYAirPlay2 为 Android 设备提供局域网 AirPlay 音频接收与播放、歌曲信息与封面，以及对手机的播放控制。接入入口为 `com.qytech.airplay.QYAirPlay2`。

> 本文对应版本 `0.1.10`（2026-12-24）。[更新日志](CHANGELOG.md) · [下载 AAR](https://qytech.github.io/maven-releases/io/github/qytech/qyairplay2/0.1.10/qyairplay2-0.1.10.aar) · [SHA-256](https://qytech.github.io/maven-releases/io/github/qytech/qyairplay2/0.1.10/qyairplay2-0.1.10.aar.sha256)

## 1. 环境与依赖

- Android API 29+，当前仅提供 `arm64-v8a`。
- 手机与设备处于可互通的局域网。
- 默认接收端口为 `7000`；启用前确认端口未被其他服务占用。
- 设备须完成下方 UDP 319/320 配置；安装 AAR 或 APK 不会修改低端口权限。

在项目 `settings.gradle.kts` 的 `dependencyResolutionManagement.repositories` 中添加 QYTech GitHub Pages Maven 仓库。保留 `google()` 和 `mavenCentral()` 以解析传递依赖。

```kotlin
maven("https://qytech.github.io/maven-releases/") {
    content { includeModule("io.github.qytech", "qyairplay2") }
}
```

在使用 SDK 的模块的 `build.gradle.kts` 中添加依赖。

```kotlin
dependencies {
    implementation("io.github.qytech:qyairplay2:0.1.10")
}
```

SDK 已声明以下权限，接入 AAR 时会自动合并到 App 清单：

- 网络访问：`INTERNET`、`ACCESS_NETWORK_STATE`、`CHANGE_WIFI_MULTICAST_STATE`。
- 前台播放服务：`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_MEDIA_PLAYBACK`。

## 2. 固件配置：允许 UDP 319/320

AirPlay 2 的时钟同步需要由接收 App 绑定 **UDP 319 和 320**。固件应将 `/proc/sys/net/ipv4/ip_unprivileged_port_start` 设为 `319`。

该设置调整整个网络命名空间的非特权端口起点，并非只放行两个 UDP 端口。普通 App 不能自行写入此值；system UID 本身也不等于具备低端口绑定能力。权限含义见 [Linux 内核文档](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html#ip-variables)。

### 固件永久配置

以下补丁适用于 RK356X 固件的 `device/rockchip/rk356x/init.rk356x.rc`，加到现有 `on init` 段：

```diff
--- a/device/rockchip/rk356x/init.rk356x.rc
+++ b/device/rockchip/rk356x/init.rk356x.rc
@@ -78,3 +78,5 @@
 on init
+    # AirPlay 2 PTP uses UDP ports 319 and 320.
+    write /proc/sys/net/ipv4/ip_unprivileged_port_start 319
     # Increased power consumption and CPU in exchange for memory
     write /proc/sys/vm/swappiness 100
```

该配置由 `device/rockchip/rk356x/device.mk` 安装到 `/vendor/etc/init/hw/init.rk356x.rc`。重新编译并烧录包含此文件的 vendor 镜像，重启后验证。其他平台应修改实际加载的 vendor init 文件，并确认后续启动脚本没有覆盖该值。

UDP 319/320 应由接收 App 独占；不要另外启动占用这两个端口的 `airplay2d` 或 NQPTP 服务。

### ADB 临时设置

以下命令用于支持 `adb root` 的调试固件。多设备连接时，在每条命令的 `adb` 后加 `-s <设备序列号>`。

```powershell
adb root
adb wait-for-device
adb shell cat /proc/sys/net/ipv4/ip_unprivileged_port_start
adb shell "echo 319 > /proc/sys/net/ipv4/ip_unprivileged_port_start"
adb shell cat /proc/sys/net/ipv4/ip_unprivileged_port_start
```

最后一条应输出 `319`。临时写入在重启后失效；若生产固件不允许 `adb root`，需由固件方集成永久配置。命令说明见 [ADB 官方文档](https://android.googlesource.com/platform/packages/modules/adb/+/refs/heads/main/docs/user/adb.1.md)。

### 重启与监听验证

安装永久配置后执行：

```powershell
adb reboot
adb wait-for-device
adb shell getprop sys.boot_completed
adb shell cat /proc/sys/net/ipv4/ip_unprivileged_port_start
```

待 `sys.boot_completed` 为 `1` 后，确认端口阈值仍为 `319`。启动 App 的 AirPlay 接收功能，再查看监听：

```powershell
adb shell ss -lunp
```

确认 `:319`、`:320` 均有 UDP 监听，且由接收 App 持有。无进程信息时，可在调试固件上先执行 `adb root` 再查看。

阈值正确但绑定失败时，检查端口占用与 SELinux 拒绝日志；已经监听但手机无法发现或播放时，检查局域网组播、设备防火墙及会话协商端口。上述 sysctl 不会自动放行防火墙或绕过 [SELinux 策略](https://source.android.com/docs/security/features/selinux)。

## 3. 启动、状态与停止

在 App 启用 AirPlay 功能时启动，`deviceName` 是手机 AirPlay 列表中显示的名称：

```kotlin
import com.qytech.airplay.QYAirPlay2

QYAirPlay2.start(
    context = context,
    deviceName = "HiFi AirPlay",
    port = 7000,
)
```

在 Activity 或 Fragment 中，使用已有的生命周期作用域观察状态：

```kotlin
import androidx.lifecycle.lifecycleScope
import kotlinx.coroutines.flow.collect
import kotlinx.coroutines.launch

lifecycleScope.launch {
    QYAirPlay2.state.collect { state ->
        println("连接: ${state.isConnected}, 播放: ${state.playbackStatus}")
        println("曲目: ${state.title} - ${state.artist}")
        println("进度: ${state.positionMs}/${state.durationMs} ms")
        println("音量: ${state.volumePercent}%")
        // 显示 state.coverBitmap；为 null 时清除旧封面。
    }
}
```

关闭 AirPlay 功能时停止接收：

```kotlin
QYAirPlay2.stop()
```

`start()`、`stop()` 可在主线程调用，均异步完成。用 `state.isRunning` 确认运行状态，用 `state.lastError` 查看错误；方法返回不表示发送端已经连接或开始播放。

运行期间更改设备名、端口或音量模式时，先调用 `stop()`，等待 `state.isRunning == false` 后再 `start()`。状态收集与监听器应随宿主页面或服务的生命周期释放。

只需断开当前手机、保留接收功能时，调用 `QYAirPlay2.disconnect()`。手机可重新选择设备连接；通过 `state.isConnected` 或 `onDisconnected()` 观察断开结果，失败信息见 `state.lastError`。

切换到其他音源前，可使用带完成回调的重载等待会话与 `AudioTrack` 实际释放：

```kotlin
QYAirPlay2.disconnect { released ->
    if (released) {
        // 输出已释放，可安全启动下一音源
    }
}
```

### 与已有播放器交接

宿主已有本地播放器时，可使用带 `onBeforePlayback` 的 `start()` 重载，在 AirPlay 开始输出前释放原播放器占用的音频输出。旧版 `start()` 调用方式保留；不需要交接时，可省略此回调或传入 `null`。

```kotlin
import com.qytech.airplay.QYAirPlay2
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

QYAirPlay2.start(
    context = context,
    deviceName = "HiFi AirPlay",
    port = 7000,
    softwareVolumeEnabled = true,
    manageMediaSession = false,
    onBeforePlayback = { isCurrent, complete ->
        // hostScope 与 releasePreviousOutput 由宿主提供。
        hostScope.launch(Dispatchers.IO) {
            if (!isCurrent()) return@launch
            val ready = releasePreviousOutput() // 释放完成返回 true，失败返回 false。
            if (isCurrent()) complete(ready)
        }
    },
)
```

- `manageMediaSession = false` 适用于宿主自行管理媒体会话的情况；需要 SDK 管理时设为 `true`。
- 回调在音频工作线程触发，应立即调度宿主工作，不阻塞回调。确认旧输出已释放后调用一次 `complete(true)`，无法准备时调用 `complete(false)`。
- 在实际释放输出和确认结果前检查 `isCurrent()`；如内部还有排队或等待，也应在等待结束后检查。过期请求不得影响当前播放。
- 准备等待上限为 5 秒，及时确认立即继续。拒绝或超时后本次手机连接不再重复请求；重新连接后可再次准备。宿主应在关闭功能时停止接收端，并取消自建任务。

### 前台服务模式

需要库自带的前台服务时，成对使用：

```kotlin
QYAirPlay2.startService(context, "HiFi AirPlay", 7000)

// 不再接收时
QYAirPlay2.stopService(context)
```

前台服务使用默认软件音量模式。由已有播放服务管理生命周期或硬件音量的宿主，直接使用 `start()` / `stop()`。宿主需按目标 Android 版本处理通知权限，并在系统允许的时机启动前台服务。

## 4. 双向音量控制

### 手机调节设备音量

默认 `start(context, deviceName, port)` 使用软件音量。设备已有硬件音量控制时，关闭软件音量，并在三参数 `onVolumeChanged` 回调中设置设备音量：

```kotlin
import com.qytech.airplay.QYAirPlay2Listener
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

val listener = object : QYAirPlay2Listener {
    override fun onVolumeChanged(
        volumeDb: Double,
        volumePercent: Float,
        isCurrent: () -> Boolean,
    ) {
        // hostScope 和 writeDeviceVolume 由宿主提供。
        hostScope.launch(Dispatchers.IO) {
            // 如需等待设备、队列或锁，先完成等待。
            if (!isCurrent()) return@launch
            writeDeviceVolume(volumePercent) // 在此处实际写入硬件。
        }
    }
}

// 在主线程注册。
QYAirPlay2.addListener(listener)
QYAirPlay2.start(
    context = context,
    deviceName = "HiFi AirPlay",
    port = 7000,
    softwareVolumeEnabled = false,
)

// 宿主关闭功能时：
QYAirPlay2.removeListener(listener)
QYAirPlay2.stop()
```

音量事件回调在主线程派发，硬件读写应放工作线程。**在真正写硬件前检查 `isCurrent()`**；若硬件接口内部还会排队、等待锁或先读取设备，必须在这些等待结束后、实际写入前再次检查，丢弃已断开或被另一手机接管的旧请求。该检查不能撤销已经开始的硬件写入。

关闭软件音量后，SDK 不代替宿主调节硬件音量。不要从注册时的初始状态或每次状态更新无条件写硬件；设备音量应跟随有效的 `onVolumeChanged` 事件。原双参数音量回调仍可用于界面显示。

### 设备主动调音后同步到手机

在硬件音量模式下，宿主先调节设备音量。仅当用户操作本机旋钮、按键或界面且硬件已生效时，才将实际档位换算为手机滑块百分比。以下示例假设设备有 `0..200` 档，每档对应 `0.5%`。

```kotlin
import com.qytech.airplay.QYAirPlay2

fun onLocalVolumeApplied(level: Int, muted: Boolean) {
    val state = QYAirPlay2.currentState
    if (!state.isConnected || !state.reverseVolumeReady) return
    val percent = if (muted) 0f else level.coerceIn(0, 200) / 2f
    QYAirPlay2.setVolumePercent(percent)
}
```

- `setVolumePercent` 接收 `0f..100f`，`0f` 表示静音。第 `121` 档传 `60.5f`。设备已提供百分比时直接传入。
- 为避免音量回声，宿主应区分本机操作和手机下发的写入。若共用硬件回读监听，保留写入来源直到回读完成。不要从 `onVolumeChanged`、它触发的硬件回读或 `state` 订阅中再次回传。
- `reverseVolumeReady` 表示当前存在音量控制通道。SDK 优先使用 AirPlay 2 事件通道，缺少该通道时尝试 DACP。请求异步执行，连续调节时只保留排队中的最后一个值。收到应答后仍以手机后续上报的音量为准，失败时查看 `state.lastError`。

## 5. 播放控制与回调

下列方法按需放入对应按钮操作中：

| 方法 | 用途 |
|---|---|
| `play()` / `pause()` | 请求手机恢复 / 暂停播放 |
| `togglePlayPause()` | 切换播放与暂停 |
| `next()` / `previous()` | 下一首 / 上一首 |
| `seekTo(30_000L)` | 跳转到 30 秒，参数单位为毫秒 |
| `setVolumePercent(60f)` | 音量百分比，范围 0..100 |
| `setVolume(-15.0)` | 音量分贝值，范围 -144.0..0.0 dB |
| `disconnect()` / `disconnect { ... }` | 断开当前手机连接（可选等待输出释放完成），保持接收与设备发现 |
| `reannounce()` | 重新广播设备，供手机发现 |

以上方法通过 `QYAirPlay2` 调用。百分比 `0f` 或 `-144.0 dB` 表示静音；`0.0 dB` 表示无衰减。

通过 `state` 或 `currentState` 读取运行状态、连接状态、曲目信息、播放进度、音量和封面。手机播放控制请求失败通过 `state.lastError` 与 `events` 查看，不会触发 `onError`；`onError` 表示接收端运行异常。`disconnect()` 会先停止当前输出，再请求断开连接。

需要传统回调时，实现 `QYAirPlay2Listener` 并调用 `addListener(listener)`。请在主线程注册：首次 `onStateChanged` 在注册调用线程同步执行，后续回调在主线程执行；不再使用时调用 `removeListener(listener)`。

调用 `pause()` 后，请根据 `state.playbackStatus` 更新播放按钮。SDK 不再预先将状态设为 `PAUSED`。等待手机应答时，SDK 仍会更新播放状态和曲目信息。

若控制请求超时，请先核对手机上的播放状态，避免重复切歌。事件通道在额外等待期内收到完整有效的迟到应答后，可继续处理后续请求。若连续超时且仍未收到应答，请在手机的 AirPlay 输出列表中重新选择接收设备并投送。

自动播放期间，如果没有新的 PCM 数据且 `AudioTrack` 播放头持续停滞，`state.playbackStatus` 会变为 `PAUSED`，播放进度随之冻结。收到新 PCM 后，SDK 会重建音频输出，等播放头实际推进后再恢复进度。

暂停时调用 `next()` 或 `previous()` 后，请继续观察 `QYAirPlay2.state` 或监听 `onTrackChanged`。只有手机实际发送了新曲目信息，SDK 才能更新歌名、歌手和专辑。如果音乐 App 在恢复播放后才发送这些信息，接收端也会在那时更新。

手机暂停时若只停止音频流并保留 AirPlay 2 会话，设备可通过 `play()` 请求恢复。手机在同一连接重新建流后继续播放。会话结束或断开后需重新连接。播放、暂停、切歌、进度和音量控制的支持程度取决于手机系统与音乐 App。

### 从 iPhone 首次投送

在 Spotify 等音乐 App 内选择 AirPlay 接收设备后，iOS 可能先建立单设备连接，再切换到音乐播放路由。从 iOS 控制中心选择同一台设备时，手机可能直接建立音乐播放连接。实际行为取决于 iOS 版本、音乐 App 和当前播放状态。

对于符合条件且已认证的单设备连接，SDK 会短暂预留音频和控制端口。预留期间不会播放音频或接管现有输出。手机显示已选中设备时，音频可能还未开始播放。

如果切换输出前手机正在播放，SDK 会检查播放状态、进度和音频包是否仍在推进。满足条件时，SDK 可能向手机请求暂停并恢复一次，帮助完成切换。此时手机上的播放按钮可能短暂变化，切换期间可能跳过几秒内容。若手机未及时确认暂停，SDK 不再请求恢复。若 SDK 在发送恢复指令前收到用户暂停、停止或切换内容的操作，会取消这次恢复。宿主应根据 `state.playbackStatus` 更新按钮，避免在收到暂停回调后自动调用 `play()`。

如果等待几秒后仍未起播，请打开 iOS 控制中心，轻点“正在播放”卡片中的隔空播放按钮，先切回 iPhone，再重新选择接收设备。需要继续播放时，在音乐 App 中轻点播放。

## 6. 升级与使用说明

- 从 `0.1.9` 升级至 `0.1.10` 无需修改调用代码。请使用 AAR 随附的 `libqy_airplay.so`。首次投送和手动重选设备的方法见第 5 节。
- 从 `0.1.8` 升级至 `0.1.9` 无需修改调用代码。使用 AAR 随附的 `libqy_airplay.so`，避免混用旧版原生库。暂停状态、控制超时与音频中断后的处理见第 5 节。
- 从 `0.1.7` 升级至 `0.1.8` 无需修改调用代码。`0.1.8` 修复暂停切歌时的曲目信息丢失问题，并改进实时音频恢复播放和迟到音频包处理。
- 从 `0.1.6` 升级至 `0.1.7` 无需修改调用代码。`0.1.7` 修复 AirPlay 2 实时音频（`stream_type=96`）满窗丢包无声死锁、暂停切歌旧歌片段残留与满窗部分过期级联跳帧，并优化弱网多空洞重传退避。
- 从 `0.1.5` 升级至 `0.1.6` 无需修改调用代码。发布版 SDK 的 `QYAirPlayNetwork` 仅输出告警和错误，宿主开启 Debug 也不会启用协议明细。
- 从 `0.1.4` 升级时，沿用上述 Pages 仓库。需要同步本机音量时，按第 4 节接入本机调音事件。
- 从 `0.1.3` 升级时，先添加上述仓库再更新依赖，现有启动和输出交接接口可继续使用。
- `0.1.3` 新增 `disconnect(complete: (Boolean) -> Unit)`，等待会话和 `AudioTrack` 输出释放后再继续切换其他音源；原有 `disconnect()` 与 `start()` 用法不变。
- `0.1.1` 改善首次播放、切歌、重连及播放恢复；网络抖动时可能短暂停顿并恢复，实际响应取决于发送端、网络与设备。
- 从 `0.0.1-snapshot` 升级后，重新编译所有依赖 SDK 的模块。现有 `QYAirPlay2` 常用方法和双参数音量回调可继续使用。
- 多台手机使用同一设备时，后发起播放的手机会接管当前播放；仅浏览设备不会中断音乐。
- 关闭功能时停止接收端并移除监听，宿主自行创建的协程也应按其生命周期取消。
- API 文档解压后打开 `index.html` 即可查看。对应源码 JAR 包含本版 arm64 动态库的 Native 源码、许可证和重建说明。[API 文档](https://qytech.github.io/maven-releases/io/github/qytech/qyairplay2/0.1.10/qyairplay2-0.1.10-javadoc.jar) · [对应源码](https://qytech.github.io/maven-releases/io/github/qytech/qyairplay2/0.1.10/qyairplay2-0.1.10-sources.jar)

返回[文档首页](../../README.md)。
