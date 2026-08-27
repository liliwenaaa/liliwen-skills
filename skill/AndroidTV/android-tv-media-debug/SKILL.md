---
name: android-tv-media-debug
description: >-
  Android TV 播放、显示、音画同步排查用的链路、dumpsys 和关注点。用户提到卡死、花屏、
  音画不同步、MediaCodec、OMX、SurfaceFlinger、HWC、AudioFlinger、PTS 时使用。
---

# Android TV 多媒体排查知识

环境：Android 14 AOSP / Android TV / SOC 厂商平台（MediaCodec、AudioFlinger、SurfaceFlinger、HWC、DRM、HDMI）。本树是 NationalChip / virgo。

怎么写结论、取证分级、落到本树文件：见项目规则 `analysis-debug`、`debug-evidence-hygiene`、`soc-android-engineer`。AOSP 公共栈架构需要时再读 `android-software` 的 L2 多媒体 skill。

## 链路

数据在哪产生、转换、消费。

**视频/显示**：App → Player → Media Framework → MediaCodec → Codec2/OMX → BufferQueue → SurfaceFlinger → HWC → Kernel

**音频**：App → AudioTrack → AudioFlinger → Audio HAL → Kernel ALSA

## 常用 dumpsys

| 方向 | 命令 |
|------|------|
| 显示 | `dumpsys SurfaceFlinger` / `--latency` / `--list`；`dumpsys display` / `dumpsys gfxinfo` |
| 媒体 | `dumpsys media.codec` / `media.player` |
| 音频 | `dumpsys media.audio_flinger` / `media.audio_policy` |

画面卡住：SurfaceFlinger vsync 采两次，再按出帧、音频、表层看谁先停。同一时刻只跑一条 adb（见 `adb-serial`）。

## 关注点

播放：PTS/DTS、MediaClock、Audio timestamp、render timing、BufferQueue、Fence、VSYNC、Surface、HWC、HDMI timing

显示：SF transaction、Layer、buffer latch、present fence、HWC validate/present、DRM/KMS

## 日志五问（示例）

谁打印？哪个模块？触发条件？上下游关系？是否能导致用户现象？

例：`AudioTrack: stale timestamp` → 哪个函数打印、为何 stale、HAL `getPresentationPosition` 返回什么、是否会拖垮 video clock。
