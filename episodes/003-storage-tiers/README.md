# EP.03 · 一条视频的存储之旅

![封面](cover/cover.svg)

## 一句话

一条视频上传后，会先转码、切片，再按访问频率分成热、温冷、极冷三层，分别放进 SSD、氦气机械盘和 LTO 磁带。分层的目的不是炫技，是用访问频率换存储成本。

## 章节

| 时间 | 内容 |
|---|---|
| 00:00 | 上传之后：转码、切片、进对象存储 |
| 00:31 | 三笔成本：转码、存储、带宽 |
| 01:02 | 按访问频率分成热、温冷、极冷 |
| 01:33 | 热层：SSD 扛随机访问 |
| 02:02 | 温冷层：氦气盘的大容量与顺序读 |
| 02:48 | 极冷层：LTO 磁带为什么只适合极冷 |
| 03:27 | 解冻：磁带怎么被读出来 |
| 04:01 | 冷门视频点开时：回源 1–3 秒 |
| 04:30 | 一年的成本：存 vs 看 |
| 05:00 | 总结：用访问频率换成本 |

## 文件

| 文件 | 说明 |
|---|---|
| [out/storage-tiers.mp4](out/storage-tiers.mp4) | 成片，5:26，1080p30，H.264 + AAC |
| [slides/index.html](slides/index.html) | 网页播放器，也是渲染源 |
| [slides/data.js](slides/data.js) | 由 `pipeline/tts.py` 生成的时间轴与字幕 |
| [script.md](script.md) | 分镜、口播稿、事实口径 |
| [research/notes.md](research/notes.md) | 数字来源与待核实项 |
| [audio/narration.m4a](audio/narration.m4a) | 拼接后的完整配音 |
| [audio/manifest.json](audio/manifest.json) | 场景起点、时长、逐句字幕 |
| [subtitles/storage-tiers.srt](subtitles/storage-tiers.srt) | 上传 B 站时可作为 CC 字幕 |
| [cover/cover.svg](cover/cover.svg) | 矢量封面 |
| B 站 | [BV1SDyVzDERF](https://www.bilibili.com/video/BV1SDyVzDERF) · AIGC 2026 合集 |
| [cover/cover.html](cover/cover.html) | 封面设计源文件（可生成 B 站用 PNG） |

## 制作说明

- 配音：`zh-CN-YunxiNeural`，语速 `+15%`，逐场合成后按 0.35s 间隔拼接，最终响度归一化。
- 结构：先讲“一条视频上传后变成什么”，再讲“三笔钱”，然后才讲“分三层”和每种介质；标题全部用陈述句，不用反问式标题。
- 画面：白底、大字；热层红、温冷层米色、极冷层琥珀；同一份 HTML 也是网页播放器。
- 时间轴：`audio/manifest.json` 是唯一时间来源；改旁白后重新跑 `make audio`。
- 成本数字：2026 年公开零售价/行业量级，不是平台报价；平台内部策略未公开，片中讲通用机制。

## 本地预览

```bash
python3 -m http.server 8780 --directory episodes/003-storage-tiers
# 浏览器打开 http://127.0.0.1:8780/slides/
```

## 复现

```bash
make audio  EPISODE=episodes/003-storage-tiers
make render EPISODE=episodes/003-storage-tiers
make cover  EPISODE=episodes/003-storage-tiers
```
