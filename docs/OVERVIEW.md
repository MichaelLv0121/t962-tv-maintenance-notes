# Overview

Sanitized observations from maintaining one Amlogic T962-based Android TV. This document combines device notes, backup strategy, font compatibility, boot configuration, and display behavior.

## Device class

- Haier METRO_T962-class Android TV
- Amlogic T962 SoC
- Android 5.1.1
- 3.14 series kernel
- 3840 x 2160 V-by-One panel

Not affiliated with Haier or Amlogic.

## Backup strategy

Partition images were kept locally, not published. Configuration backups should cover:

- `/system/build.prop`
- `/system/etc/hosts`
- `/data/system/users/0/`
- `/data/system/appops.xml`, `/data/system/netpolicy.xml`
- `/data/misc/wifi/`, `/data/misc/bluedroid/`
- `/data/data/com.android.providers.settings/databases/`
- selected app data: launcher, BT client, Fongmi, MyTV, LeanCast, movie8.tv, app market, input method
- `/data/app/*/base.apk`
- user media under `/data/media/0/`

Do not publish raw `/data` images or unfiltered logs; they contain credentials, tokens, Wi-Fi details, and device identifiers. Skip `/data/dalvik-cache` and app caches in normal backups.

Restoring package metadata, app data, and APKs together is safer than restoring only one category.

## Font compatibility

The stock family is Roboto. Replacing system fonts on Android 5.1 can affect line height even when visible glyphs look correct.

- A complete Google Sans build caused Chinese titles in several apps to overlap vertically. Its private-use ligature glyphs and extreme glyph bounds are likely involved. Changing vertical metric tables alone did not fix it.
- A Latin subset of Google Sans from a local project rendered correctly and stayed visually close to Google Sans. It lacks non-Latin scripts, true italics, and the full weight range.
- Inter also rendered correctly and provides a more complete weight range.

Rule of thumb: on old Android TV firmware, prefer static fonts with moderate glyph bounds, no extreme private-use glyphs, and units-per-em close to Roboto.

## Boot stages

Three separate boot visuals exist:

1. Static vendor logo in a logo resource partition.
2. Boot video played before the APK-style animation.
3. Android boot animation ZIP made of PNG frames.

Boot video flag and video file presence both matter. Removing the video file alone produced a black gap; configuring the system to prefer the ZIP animation removed it.

A 512 x 416 animation would be stretched on a 16:9 panel. Place each frame on a 740 x 416 black canvas and update `desc.txt` to keep the source aspect ratio.

## Display behavior

Observed display pipeline:

- UI surface: 1920 x 1080 at 60 Hz
- Output: 3840 x 2160 at 60 Hz
- Panel timing: 60 Hz

The 1080p UI is scaled to the 4K panel by the hardware display path. This reduces GPU and memory bandwidth on older SoCs.

The panel driver rejected attempts to switch to 2160p30 or 1080p60. A logical 4K override changed the reported app size but not the underlying framebuffer and was unstable.

A true 4K Android UI would require boot-image framebuffer changes and likely vendor display component changes. This was not attempted on a daily-use device.
