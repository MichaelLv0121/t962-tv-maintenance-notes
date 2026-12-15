# 综合说明（Overview）

对一台 Amlogic T962 安卓电视进行维护时的脱敏观察记录，涵盖设备、备份策略、字体兼容性、开机配置与显示行为。

## 设备类别

- Haier METRO_T962 系列安卓电视
- Amlogic T962 SoC
- Android 5.1.1
- 3.14 系列内核
- 3840 × 2160 V-by-One 面板

与海尔、晶晨无关。

## 备份策略

分区镜像仅保留在本地，未对外发布。配置备份应覆盖：

- `/system/build.prop`
- `/system/etc/hosts`
- `/data/system/users/0/`
- `/data/system/appops.xml`、`/data/system/netpolicy.xml`
- `/data/misc/wifi/`、`/data/misc/bluedroid/`
- `/data/data/com.android.providers.settings/databases/`
- 精选应用数据：桌面、BT 客户端、Fongmi、MyTV、LeanCast、movie8.tv、应用市场、输入法
- `/data/app/*/base.apk`
- `/data/media/0/` 下的用户媒体文件

请勿发布原始 `/data` 镜像或未过滤的日志，其中包含凭据、令牌、Wi-Fi 信息和设备标识符。常规备份请跳过 `/data/dalvik-cache` 及各应用缓存。

将包元数据、应用数据与 APK 一起恢复，比只恢复其中一类更安全。

## 字体兼容性

系统默认字体为 Roboto。在 Android 5.1 上替换系统字体时，即使可见字形看起来正常，也可能影响行高：

- 一份完整的 Google Sans 会导致多个应用中的中文标题上下行重叠。原因很可能与其私有区（PUA）连字字形及极端的字形边界有关。仅修改垂直度量表并不能解决。
- 来自某本地项目的 Google Sans 拉丁子集显示正常，视觉上也接近 Google Sans。但它缺少非拉丁文字、真正的斜体以及完整的字重范围。
- Inter 同样显示正常，且字重范围更完整。

经验法则：在老旧的 Android TV 固件上，优先选择字形边界适中、没有极端私有区字形、UPM（units-per-em）接近 Roboto 的静态字体。

## 开机阶段

存在三类彼此独立的开机画面：

1. logo 资源分区中的静态厂商 Logo。
2. 在 APK 风格动画之前播放的开机视频。
3. 由 PNG 帧组成的 Android 开机动画 ZIP。

开机视频开关标志和视频文件是否存在都会影响流程。仅移除视频文件会出现一段黑屏空档；将系统配置为优先播放 ZIP 动画后，空档消失。

512 × 416 的动画在 16:9 面板上会被拉伸。可将每帧居中放到 740 × 416 的黑色画布上，并相应更新 `desc.txt`，以保持原始宽高比。

## 显示行为

观察到的显示链路：

- UI 画布：1920 × 1080 @ 60 Hz
- 输出：3840 × 2160 @ 60 Hz
- 面板时序：60 Hz

1080p 的 UI 由硬件显示通路缩放到 4K 面板，这在较老的 SoC 上可降低 GPU 与内存带宽压力。

面板驱动拒绝了切换到 2160p30 或 1080p60 的尝试。逻辑 4K 覆盖只改变了系统上报的应用尺寸，底层 framebuffer 未变，且不稳定。

真正的 4K 安卓桌面需要修改 boot 镜像中的 framebuffer 配置，很可能还要改动厂商显示组件。本次未在日常使用的设备上尝试。
