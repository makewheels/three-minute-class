# EP.03 · 一条视频的存储之旅

![封面](cover/cover.svg)

## 一句话

一条视频上传后，平台先转码、切片，再按“有没有人看”分成三层：常看的放 SSD，大部分放机械盘，几乎没人看的放磁带。三层存储，就是用访问频率换成本。

## 章节

| 时间 | 内容 |
|---|---|
| 00:00 | 开场：刚录完一段游戏视频，准备上传 |
| 00:26 | 上传之后：转码、切片 |
| 01:03 | 三笔钱：转码、存储、带宽 |
| 01:38 | 按被点开的次数，分三层 |
| 02:16 | 常看的：SSD |
| 02:36 | 大部分：机械盘 / 氦气盘 |
| 03:13 | 没人看的：磁带与解冻 |
| 03:48 | 点开冷视频：首次回源 |
| 04:08 | 算一笔账：存 vs 看 |
| 04:34 | 总结：用访问频率换成本 |

## 文件

| 文件 | 说明 |
|---|---|
| [out/storage-tiers.mp4](out/storage-tiers.mp4) | 成片，4:59，1080p30，H.264 + AAC |
| [slides/index.html](slides/index.html) | 网页播放器，也是渲染源 |
| [slides/data.js](slides/data.js) | 由 `pipeline/tts.py` 生成的时间轴与字幕 |
| [script.md](script.md) | 分镜、口播稿、事实口径 |
| [research/notes.md](research/notes.md) | 数字来源与待核实项 |
| [audio/narration.m4a](audio/narration.m4a) | 拼接后的完整配音 |
| [audio/manifest.json](audio/manifest.json) | 场景起点、时长、逐句字幕 |
| [subtitles/storage-tiers.srt](subtitles/storage-tiers.srt) | 上传 B 站时可作为 CC 字幕 |
| [cover/cover.svg](cover/cover.svg) | 矢量封面 |
| [cover/cover.html](cover/cover.html) | 封面设计源文件（可生成 B 站用 PNG） |
| B 站 | [BV11Ay5zkEVw](https://www.bilibili.com/video/BV11Ay5zkEVw) · AIGC 2026 合集 |

## 制作说明

- 配音：`zh-CN-YunxiNeural`，语速 `-8%`，每场前留 0.9s、场间 1.4s、片尾 2.5s，让观众有时间消化。
- 结构：先交代场景，再讲平台做什么、花什么钱、怎么分层；标题全部用陈述句。
- 画面：一场只讲一个小点，元素按旁白逐条出现；不做“一屏全亮”。
- 术语：不引入“对象存储”等词；数字只保留少量量级。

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
