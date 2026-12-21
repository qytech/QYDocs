# AudioPlayer 模块

Android 高保真音频播放组件，支持 DSD、MQA、SACD、CUE 分轨、网盘 / WebDAV 等场景。

## 依赖

`1.2.14` 从 [QYTech Maven Pages](https://github.com/qytech/maven-releases) 获取，对应[源码标签 v1.2.14](https://github.com/qytech/service-audioplayer/tree/v1.2.14)。在 `settings.gradle.kts` 的 `dependencyResolutionManagement.repositories` 中添加以下仓库，保留 `google()` 和 `mavenCentral()` 解析传递依赖：

```kotlin
maven("https://qytech.github.io/maven-releases/") {
    content { includeModule("io.github.qytech", "audioplayer") }
}
```

在应用模块添加依赖：

```kotlin
implementation("io.github.qytech:audioplayer:1.2.14")
```

AudioPlayer `1.2.14` 与 `1.2.13` 均使用 Oboe 1.11。同一应用集成 Cdrom 或 Qobuz Connect 时，请配套使用 Cdrom `0.2.12` 和 Qobuz Connect `0.0.5`。Cdrom `0.2.9`–`0.2.12` 均基于 Oboe 1.11，不能与基于 Oboe 1.10 的 Cdrom `0.2.8` 或 Qobuz Connect `0.0.3` 混用。请在 QYTech 仓库过滤条件中同时加入 `cdrom`。[仓库配置示例](../HiFiPlayer/index.md)

## 功能特性

- ✅ DSD（DFF / DSF）原生播放，支持 Native DSD、DoP 和 D2P 输出模式
- ✅ MQA 完整识别与展开，支持手动控制展开开关
- ✅ SACD ISO 整轨 / 分轨播放，支持相邻曲目连续无缝播放（RAW / DST，Native / DoP / D2P），保留专辑原有曲间间隔
- ✅ CUE 分轨解析与无缝切歌，兼容常见文本编码和多种音频文件关联方式
- ✅ 网盘 / WebDAV 网络播放，支持缓存、拖动与请求取消
- ✅ 解析常见音频容器中的同步或非同步内嵌歌词
- ✅ USB / DOP / D2P 硬件输出
- ✅ 多格式支持：FLAC、WAV、APE、MP3、AAC、DTS、MQA、DSD、PCM
- ✅ 下一音源预加载与连续切换
- ✅ 最大输出采样率设置与自动重采样
- ✅ 完善的资源释放与状态管理，支持暂停、恢复、切歌及设备状态变化
- 支持已适配设备与固件上的 HDMI ARC 输入播放，应用使用无参入口 `HdmiArcPlayer()`
- ✅ 支持 Dolby（AC3 / E-AC3 / TrueHD）与 DTS-HD HDMI 透传（Passthrough），经由 IEC 61937 / MAT 封包传输

## USB 独占输出 Native DSD64

在支持 USB Host 的 Android 设备上，连接山灵 UA4。在用户选择 USB 独占输出时从协程请求本次连接的权限，将返回的设备名交给本地 Native 播放器。

```kotlin
import android.content.Context
import com.qytech.audioplayer.player.BaseNativePlayer
import com.qytech.audioplayer.player.UsbNativeDsd
import kotlinx.coroutines.Dispatchers

suspend fun selectUsbDsd(context: Context, player: BaseNativePlayer): Boolean {
    val device = UsbNativeDsd.requestDevice(context, Dispatchers.IO) ?: return false
    player.setUsbNativeDsdDevice(device)
    return true
}
```

在准备双声道 DSD64 曲目前配置播放器并选择 Native DSD。用户取消授权时保留现有输出；拔出后需重新授权。退出独占输出时调用 `setUsbNativeDsdDevice(null)`，结束播放时按播放器生命周期停止并释放资源。

## HDMI ARC 输入接入

按 [接入指南](HDMI-ARC-INTEGRATION.md) 添加依赖、连接电视，再复制 [Kotlin Demo](HDMI-ARC-DEMO.md) 的两个文件并在页面注册一次。应用使用 `HdmiArcPlayer()`，无需查询设备信息或配置音频参数。

ARC 输入与 HDMI 输出互斥。保持工作线程串行调用，失败、退出或切源前等待释放；回调不直接控制播放器。输出选择和自动恢复由应用管理，详见指南的注意事项。

## 进度定位

调用 `seekTo(positionMs)`（`positionMs` 为毫秒）可定位播放进度。连续快速调用时，库会保留最后一次定位目标并减少重复暂停、清空音频输出造成的播放停滞；显式调用 `pause()` 仍按暂停语义处理。

## 读取内嵌歌词

`AudioProbe` 会把容器元数据中的 `syncedlyrics`、`lyrics` 或 `unsyncedlyrics` 映射到 `AudioMetadata.lyrics`。没有内嵌歌词时该字段为 `null`。

```kotlin
val metadata = AudioProbe.probeFile("/storage/usb/Music/song.flac")
val embeddedLyrics: String? = metadata?.lyrics
```

歌词可能是带时间轴的 LRC 文本，也可能是纯文本；SDK 不负责把纯文本转换为时间轴。

## 中断阻塞操作并释放资源

存储设备拔出、网络卷卸载或连接中断时，先调用 `requestAbort()` 请求底层尽快退出正在进行的打开、读取、预加载或 Seek，再调用 `forceRelease()` 完成资源回收：

```kotlin
audioPlayer.requestAbort()
audioPlayer.forceRelease()
```

`requestAbort()` 是非阻塞请求，不能替代 `forceRelease()`。业务侧仍需在 Service 或其他明确的生命周期 owner 中持有播放器，并保证后续释放路径只执行一次。

打开音源或读取音频信息时，若操作因超时等原因中断、且不是应用主动取消，播放器会进入错误状态并通过 `PlayerListener.onError(...)` 通知应用，不再持续停留在准备状态。

---

## 更新日志

### v1.2.14（2026-12-09）

- 修复可定位 DSF 文件从非首个 CUE 曲目起播时可能跳过开头音频或定位错误的问题。定位按声道块计算，不将内嵌封面大小计入音频码率。播放接口不变。

### v1.2.13（2026-12-03）

- 暂停时保持 AudioTrack 或 Oboe 输出流打开，恢复播放时复用已有输出流。
- 检查 DoP 输出流的实际采样率。设备不能提供当前曲目所需的 DoP 载波时，对该曲目回退到 DSD 转 PCM。

### v1.2.12（2026-11-21）

- 增加 UA4 双声道 USB Native DSD64 输出，支持暂停、跳转和停止时回收 USB 资源。
- 支持通过持久读取授权或宿主私有文档提供方的描述符播放文件，修复仅提供声道数时的 WavPack 多声道识别。

### v1.2.11（2026-11-16）

- 修复 CUE 分轨无缝边界和播放错误时的完成回调竞态。

### v1.2.10（2026-11-11）

- 移除 `io.github.qytech:core` 依赖，并补充 Maven 发布所需的占位 `sources` / `javadoc` 制品。
- `CharsetNativeHelper` 增加 macOS 本机单元测试动态库加载支持；Android 公开接口及 Oboe `1.11` 兼容要求与 `1.2.9` 保持一致。
- Maven 坐标：`io.github.qytech:audioplayer:1.2.10`。

### v1.2.9（2026-10-27）

- 支持 Dolby 与 DTS-HD 的 HDMI 透传（Passthrough）：通过 IEC 61937 / MAT 封装格式传输 AC3、E-AC3、TrueHD 与 DTS-HD 有效载荷。
- 完善 TrueHD EOF 尾部音频排空（drain）并严格校验丢弃无效 E-AC3 尾包。
- 优化底层播放后端失败传播、快进到曲尾的正常结束处理及 Native 声道布局初始化。
- Maven 坐标：`io.github.qytech:audioplayer:1.2.9`。

### v1.2.8（2026-10-23）

- 修复打开音源或读取音频信息被中断后可能一直停留在准备状态的问题；非主动取消时返回错误，便于应用提示失败或重试。
- 修复音频输出恢复后可能无法收到播放完成通知的问题。
- 修复部分 DSD 音源起播异常的问题。
- 修复停止播放后收到延迟错误时可能重新启动音频输出的问题。
- 修复 DSD 转 PCM 播放在恢复输出后采样率不符合设备限制的问题。
- Maven 坐标：`io.github.qytech:audioplayer:1.2.8`。

### v1.2.7（2026-10-19）

#### 新增

- 在已适配的设备与固件上支持 HDMI ARC 输入播放，使用无参入口 `HdmiArcPlayer()`；应用无需查询设备信息或配置采集参数。
- 提供 [ARC 接入指南](HDMI-ARC-INTEGRATION.md) 和 [Kotlin Demo](HDMI-ARC-DEMO.md)，包含准备、播放、暂停、恢复、停止和释放示例。

#### 修复与优化

- 未识别到可用 ARC 输入或输入不能启动时明确返回失败；持续输入错误进入错误状态，启动错误不会被播放成功状态覆盖。
- 改善 ARC 输入格式切换、停止及释放后的播放稳定性。
- 修复部分普通 FLAC 音频被误判为 DTS，导致无声或提前结束的问题。
- 修复 DTS-in-FLAC 播放尾部被截断及连续播放时音频遗漏的问题。
- 将音频输出依赖升级至 Oboe 1.11。

#### 升级说明

- Maven 坐标：`io.github.qytech:audioplayer:1.2.7`。
- 同一应用中的 Oboe 音频组件须使用配套版本，详见上方依赖说明。
- 曾使用带参数 ARC 构造的应用须改为 `HdmiArcPlayer()` 并重新编译。
- ARC 输入与用户选择的 HDMI 输出互斥；输出选择、切源及连接恢复由应用管理。

### v1.2.6 (2026-10-13)

#### 修复与优化

- 修复 DSD 与 PCM 播放切换、停止及释放后的输出模式状态同步，避免沿用旧模式。
- 修复无缝切歌回退重新准备后未刷新音频元数据的问题。

#### 升级说明

- Maven 坐标：`io.github.qytech:audioplayer:1.2.6`。

### v1.2.5 (2026-09-20)

#### 修复与优化

- 修复连续快速调用 `seekTo(positionMs)` 后可能停滞且无法自动恢复播放的问题，确保定位后的音频输出使用最新请求。

#### 升级说明

- Maven 坐标：`io.github.qytech:audioplayer:1.2.5`。

### v1.2.4 (2026-09-20)

#### 修复与优化

- 优化连续快速调用 `seekTo(positionMs)`（例如拖动进度条）时的处理，减少重复暂停、清空输出引发的播放停滞，并保留最后一次定位目标。

#### 升级说明

- Maven 坐标：`io.github.qytech:audioplayer:1.2.4`。

### v1.2.3 (2026-09-09)

#### 新增

- 支持 SACD ISO 相邻曲目的连续无缝播放，覆盖 RAW、DST 两种存储格式及 Native、DoP、D2P 输出模式，保留专辑原有曲间间隔。

#### 修复与优化

- 修复部分 SACD 曲间边界可能重复或遗漏音频，以及连续切曲后进度更新不准确的问题。
- 修复重采样播放时曲尾少量音频丢失的问题。
- 减少部分 AAC/M4A 文件连续播放时的多余间隔。
- 修复拖动进度后偶发播放停滞、无法自动进入下一曲的问题。
- 提升不同格式音源之间切换的稳定性。

### v1.2.2 (2026-09-07)

- 修复DSD暂停播放导致切歌问题：修复v1.2.0修改导致DSD暂停在切换问题
- 修复AudioFocus问题：移除库对AudioFocus的处理，直接有宿主处理AudioFocus，避免冲突

### v1.2.0 (2026-09-05)
- 解决歌曲乱码：升级字符编码识别，准确显示歌曲名、歌手、专辑及 CUE 歌单中的多语言文字。
- 提升切歌响应：优化网络流媒体与网盘音乐的加载机制，切歌和暂停响应更迅速、不卡顿。
- 改善输出切换：切换耳机、同轴、光纤及 USB DAC 等不同输出设备时更平滑，避免切换瞬间产生杂音或无声。
- 修复无缝播放：修复整轨 CUE 音乐切换曲目后，播放进度条偶现停留在 0 的问题。
- 提升运行稳定性：降低后台运行内存占用，改善长时间连续播放的稳定性。

### v1.1.12 (2026-09-02)

- 修复特定切歌与服务重连同时发生时，播放器可能无响应的问题。
- 优化播放器停止、切歌和资源释放的并发处理，提升连续操作稳定性。

### v1.1.11 (2026-08-26)
- 修复 WAV 拖动进度误切下一曲

### v1.1.10（2026-08-18）

- 修复 CUE 整轨无缝切换到第二首及后续曲目后，音频播放正常但进度持续停留在 0、需要暂停再恢复才能更新的问题。

### v1.1.9（2026-08-14）

- 提升 CUE 文件的文本编码兼容性，支持更多中文、繁体中文、日文、韩文及西文曲目信息。
- 优化 CUE 与整轨音频文件的关联，对文件名大小写、扩展名差异和相对目录的兼容性更好。
- 优化包含多个音频文件的 CUE 分轨识别。
- 提升多个候选音频文件同时存在时的匹配准确性。

---

### v1.1.8（2026-08-12）

- 修复无缝切歌可能停止或卡顿的问题。
- 优化网络音源连续播放体验。

---

### v1.1.7（2026-08-07）

- 新增 `AudioPlayer.requestAbort()`，用于请求 Native 或流媒体播放器尽快中断阻塞中的打开、读取、预加载与 Seek。
- 支持从常见音频容器元数据中读取同步或非同步内嵌歌词，并通过 `AudioMetadata.lyrics` 返回。
- 优化 Native 播放器中断与音频输出停止流程，便于存储移除或网络中断后继续执行资源回收。

### v1.1.6（2026-08-03）

- 修复 APE CUE 分轨残音及 Seek 延迟问题，修复 CUE 分轨可能闪退问题

---

### v1.1.5（2026-07-28）

- 修复 AudioTrack 输出定位后缓冲区状态异常导致的播放失败问题，提升 Seek 及输出切换后的播放稳定性。

---

### v1.1.4

- 新增 `dtsPassthroughEnabled` 参数（Boolean，默认 `false`），用于控制 DTS 音频是否通过 HDMI 透传。当 HDMI 支持 DTS 透传时，设置为 `true` 即可启用透传输出。

### v1.1.3

- 新增 `mqaUnfoldEnabled` 参数（Boolean，默认 `true`），用于控制 MQA 解码时是否自动展开至最高采样率。设置为 `false` 时可锁定输出采样率，避免部分 DAC 对展开后高采样率不支持的问题。

### v1.1.2

- 新增下一音源预加载与连续切换能力，减少连续播放时的等待时间。
- 新增最大输出采样率设置。播放高于设定值的 PCM 或 D2P 音频时，可自动向下重采样至指定采样率。
- 完善 DSD 播放配置，支持 Native DSD、DoP 和 D2P 输出模式。
- 优化网络音源的缓存、拖动和请求取消行为，提升 WebDAV、HTTP 等远程音源的播放体验。
- 优化音频输出与资源释放流程，提高暂停、恢复、切歌及存储设备或 DAC 状态变化时的稳定性。
- 修复部分 FLAC 文件不兼容问题。

> **特别说明**
>
> - `maxSampleRate` 默认值为 `0`，升级后不会改变原有输出采样率策略。
> - 最大采样率是用户指定的输出策略，不代表播放器能够自动识别 DAC 的全部能力。如果 DAC 不支持指定采样率，播放器会进入错误状态并通过 `PlayerListener.onError(...)` 通知业务层，不会导致应用崩溃。

### v1.1.1

- 添加 `forceRelease`，防止 USB 播放中拔出设备时闪退

### v1.1.0

- 修复部分文件 MQA 无法识别的问题

### v1.0.9

- 修复部分文件乱码和元数据空白的问题

### v1.0.8

- 优化网盘资源播放起播速度

### v1.0.7

- 添加 MQA 支持，新增三个 MQA 状态字段

```kotlin
data class MediaInfo(
    val sourceId: String,
    val sampleRate: Int,
    val channels: Int,
    val bitrate: Long,
    val bitDepth: Int,
    val format: String,
    val title: String = "Unknown Title",
    val artist: String = "Unknown Artist",
    val album: String = "Unknown Album",
    // MQA 状态：0=非 MQA；非 0=已识别/认证
    val mqaUiState: Int = 0,
    // MQA 原始采样率 (Hz)
    val mqaOriginalRate: Int = 0,
    // MQA 展开后的输出采样率 (Hz)
    val mqaOutputRate: Int = 0,
)
```

---

### v1.0.6

- 修复部分文件专辑信息获取错误问题

### v1.0.5

- 修复 DSD 和 PCM 之间切换可能存在的播放异常

### v1.0.4

- 修复 DSD512 卡顿问题

### v1.0.3

- 修复切换输入输出时可能导致无法播放的问题

### v1.0.2（2026-05-08）

- 修复了 ISO 在没有无缝播放情况下可能出现下一曲开头问题
- 修复了网盘播放时可能出现的闪退情况

### v1.0.1

- 修复输入输出切换时的兼容性问题

### v1.0.0

- 修复了 ISO 和 CUE Seek 异常问题

---

### v0.9.9

- 修复了无缝播放修改导致的 Seek 异常问题

### v0.9.8

- 优化了无缝播放的体验

### v0.9.7

> 注：0.9.6 升级了 Gradle 版本，此版本暂时回退

- 修复了低于 44.1kHz 采样率播放异常问题

### v0.9.5

- 优化了 GC 频繁问题

### v0.9.4

- 添加了 SACD 之间的无缝切换
- 修复了部分无缝播放异常问题

### v0.9.3

- 修复部分 CUE 无缝播放问题

### v0.9.2

- 修复了索尼精选 Seek 0 异常问题

### v0.9.1

- 修复了索尼精选 Seek 状态异常问题

### v0.9.0

- 修复了局域网 `webdav` 播放时失败的问题

---

### v0.8.9

- 修复 `DST` 二次封装格式的音频检测不全问题

### v0.8.8

- 添加无缝播放功能，目前针对 SACD 和其他曲目之间暂时不支持无缝

```kotlin
playerManager.setNextMediaSource(
    DefaultMediaSource(
        uri = nextNextAudio.sourceId
    )
)
```

### v0.8.7

- 针对 DSD 整轨文件修改起播为 Byte Seek 提速

### v0.8.6

- 修复内嵌封面获取失败问题

### v0.8.5

- 修复 DTS 格式二次封装为 FLAC 格式时播放杂音问题

### v0.8.3

- 修复 APE 暂停之后继续播放进度跳变问题

### v0.8.2

- 更新部分 ID3 乱码问题

### v0.8.1

- 修复了 DSD CUE 文件播放非第一曲时进度不对的问题

### v0.8.0

- 修复了 CUE 部分指向的音频原文件错误问题
- 修复了 APE 进度更新异常问题
- 修复了 DFF 文件 Seek 不对的问题

---

### v0.7.7

- 修复了同轴光纤时 DOP 可能出现异常问题

### v0.7.6

- 修改了 AudioTrack 创建逻辑

### v0.7.5

- 修复了 64Bit 音频显示问题
- 修复了 DSD128 以上的 DSD 音频 Seek 慢的问题

### v0.7.4

- 修复了本地 CUE 和网络 CUE 播放参数的兼容性问题

### v0.7.3

- 修复 `AudioPlayerFactory` 播放 CUE 时同时传入 Offset 和 CUE+TrackId 时可能出现播放异常

### v0.7.2

- `PlayerListener` 添加了 `onMetadata(mediaInfo: MediaInfo)` 接口

```kotlin
data class MediaInfo(
    val sampleRate: Int,
    val channels: Int,
    val bitrate: Long,
    val bitDepth: Int,
    val format: String,
    val title: String = "Unknown Title",
    val artist: String = "Unknown Artist",
    val album: String = "Unknown Album",
)
```

### v0.7.1

- 修复 Seek 失败问题

---

### v0.6.9

- 修复了部分文件播放时进度播放异常的问题

### v0.6.8

- 修复了开机第一次播放 DSD512 时可能出错的问题

### v0.6.7

- 修复了扫描时文件夹中存在专辑或封面图时的关联问题

### v0.6.6

- 修复了 D2P 和 DOP 参数问题

### v0.6.5

- 修复了网盘播放 CUE 时分轨异常问题
- 修复了 SACD DST 可能出现无法自动下一首问题

### v0.6.4

- 修复了网络 CUE 扫描时元数据错误
- 修复了 DTS 播放时闪退问题
- 修复了播放到最后 3 秒就触发 Complete 的问题

### v0.6.3

- 修复了整轨 Seek 问题
- 修复了扫描网络资源时文件名显示错误问题
- 修复了 CUE 解析音频和实际音频对不上问题
- 修改了网盘的起播缓存大小，默认最小 3 秒或 256K

### v0.6.2

- 修复网络参数对本地播放的影响

### v0.6.0

- 添加了 WebDAV 的音频扫描功能

```kotlin
val webDavUrl = "https://dav.jianguoyun.com/dav/音频测试/左右声道测试_PCM_44.1k.wav"
val webDavUser = ""
val webDavPwd = ""

AudioProbe.probeFile(webDavUrl, webDavUser = webDavUser, webDavPwd = webDavPwd)
AudioProbe.probe(webDavUrl, ScanProfile.WebDav(webDavUser, webDavPwd))
```

---

### v0.5.8

- 修复了网盘数据扫描问题
- 修复了网盘播放问题
- 新增了部分网盘播放和扫描参数

### v0.5.0

- 修复了频繁切歌可能出现的异常

### v0.4.9

- 修复了 `DffAudioFrame` 被移除但其他库仍在使用的问题

### v0.4.8

- 优化了扫描和解析文件速度
- 优化了播放和切歌速度
- 优化了 SACD 播放逻辑，NATIVED2P、DOP 都正常播放
- 优化了 CUE 播放，传入 CUE 文件和对应 TrackID
- 新增了 `PlayerListener` 合并了之前的 `OnProgressListener` 和 `OnPlaybackStateChangeListener`

```kotlin
public interface PlayerListener {
    fun onPrepared()
    fun onProgress(track: Int, current: Long, total: Long, progress: Float)
    fun onError(code: Int, msg: String)
    fun onComplete()
    fun onStateChanged(state: PlaybackState)
}
```

---

### v0.4.6

- 修复了 DST 播放异常问题
- 添加了 ISO 文件扫描同目录下封面图功能

## TODO

- [x] 修复 DST native 播放卡顿问题
- [x] 修复 DST Seek 问题
