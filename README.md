# WA IT Meetup · 西澳华人 IT Meetup 记录

> A growing archive of Western Australia (Perth) Chinese IT Meetup talks — raw transcripts plus polished, readable summaries.
>
> 西澳（珀斯）华人 IT Meetup 的活动存档:每场分享的**逐字转录原文** + **整理好的可读概括(网页版)**。

---

## 📌 这是什么 / What this is

这是一个用来沉淀 **西澳华人 IT/AI 线下分享会** 内容的仓库。每办一场 Meetup,就新建一个以日期命名的文件夹,里面保存:

1. **原始转录** —— 现场录音转成的文字稿(带时间戳),以及 AI 生成的结构化纪要。
2. **概括网页** —— 在转录基础上整理出的、设计精良的 HTML 概括页面,方便阅读、回顾与分享。

目标:把口头分享变成**可检索、可阅读、可传播**的知识资产。

## 🗂 目录结构 / Structure

```
WA_IT_Meetup/
└── 20260613_meetup/                 # 一场 Meetup = 一个 YYYYMMDD_meetup 文件夹
    ├── index.html                   # ★ 总览首页(从这里开始看,链向 summary/ 内各页)
    ├── origial_transcript/          # 原始素材(注:文件夹名沿用拼写 origial)
    │   ├── README.md                # 该场会议的文字版纪要总览
    │   └── 2026-06-13 chinese it meetup/
    │       ├── Bright.md            # 各嘉宾:顶部 AI 纪要 + 分隔线后的逐字稿
    │       ├── Grace.md
    │       ├── Mina.md
    │       └── Jason.md
    └── summary/                     # 各嘉宾详情页(自成一体,完全离线可用)
        ├── bright.html
        ├── grace.html
        ├── mina.html
        └── jsen.html
```

**命名约定**:每场活动用 `YYYYMMDD_meetup` 作为文件夹名;新活动照此新增即可。

## 🎤 当前活动 / Current event

### 2026-06-13 · 珀斯华人 IT Meetup
主题围绕「**AI 时代如何求职、如何做产品、如何用好 AI**」,四位嘉宾依次分享:

| 时间 | 嘉宾 | 角色 | 主题 | 概括页 |
|------|------|------|------|--------|
| 14:08 | **Bright** | 资深工程师 / 招聘官 | AI 时代求职与面试(招聘官视角) | [bright.html](20260613_meetup/summary/bright.html) |
| 15:00 | **Grace** | 建筑师转 AI 产品 / Data Science | AI 产品开发与市场策略(自研产品 WooTan) | [grace.html](20260613_meetup/summary/grace.html) |
| 15:38 | **Mina** | 产品经理 / 面试达人 | 求职与面试准备(面试者视角) | [mina.html](20260613_meetup/summary/mina.html) |
| 16:39 | **Jsen** | AI 技术布道者 | 工作生活中的 AI:从消费者到创作者 | [jsen.html](20260613_meetup/summary/jsen.html) |

➡️ **总览首页:[20260613_meetup/index.html](20260613_meetup/index.html)** — 嘉宾阵容、贯穿全场的主题、全场精华、金句墙与现场议程(链向 `summary/` 内各嘉宾详情页)。

## 👀 如何查看 / How to view

概括网页是**纯静态、无外部依赖**的 HTML,双击即可打开,无需联网或安装任何东西:

```bash
open 20260613_meetup/index.html
```

从首页点进每位嘉宾的详情页;每个详情页都包含:**内容大纲 → 核心知识点 → PPT/幻灯片重现 → 原话金句(带时间戳) → 关键 takeaways**。

## ⚠️ 内容来源与说明 / Notes

- **转录**来自现场录音的语音转文字,可能存在少量识别误差(尤其人名)。人名以组织方确认为准:原始文件 `Mina.md` 现以 **Mina**、`Jason.md` 现以 **Jsen** 为准(原始转录文件名保留不动以存档)。
- 每份转录顶部的**结构化纪要**与 `summary/` 中的网页,均为 **AI 辅助整理**。
- **PPT / 幻灯片**部分:转录为纯音频文字,无原始幻灯片文件,故该部分是依据演讲内容做的**结构化重现**(网页中已注明)。
- 原始脚本由 **Bright Qi** 提供。
