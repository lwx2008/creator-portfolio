# Creator Portfolio｜作品集草稿

## Personal Creator Workbench｜个人 AI 创作者工作台

**中文**　拍完一条口播后，我想少花时间在长原片里找口误、反复拖动试听。工作台提供带时间码的词级转写，可以定位重说和重复措辞、标记拟删区间，再生成短样片审看。一次 Windows 桌面实测从真人口播里定位了重复的「真的」，剪出了 22.9 秒样片，并核对了删点前后的画面、字幕和音轨。

**English**　I built this desktop workbench to spend less time scrubbing through recordings for repeated words and retakes. A word-level transcript lets me locate and mark a cut, then render a short preview for review. In one Windows desktop test, I located a repeated word in a real recording, rendered a 22.9-second preview, and checked the picture, captions, and audio around the cut.

### 原片口误 → 定位 → 样片对比 / Speech slip → Locate → Compare the preview

| 步骤 / Step | 演示 / Evidence |
| --- | --- |
| 原片口误 / Speech slip | 转写节选「他又没来问你，**真的**非要过去……」。这一句开头的「真的」重复了前文的措辞。<br>In the source transcript, the speaker says *zhēnde* (“really”) again at the start of the next phrase. |
| 定位 / Locate | 工作台的拟删记录标出原片 **00:40.90–00:41.44**。这段剪掉后，接缝落在样片 **00:14.77** 左右。<br>The edit marks **00:40.90–00:41.44** in the source recording. The cut lands at about **00:14.77** in the preview. |
| 样片对比 / Preview comparison | 左 **00:14.62**「他又没来问你」，右 **00:14.92**「非要过去」。两帧取自同一剪后样片，图解跨过接缝继续显示。<br>The left frame is at **00:14.62**, just before the cut. The right frame is at **00:14.92**, just after it. The graphic stays on screen across the cut. |

![工作台剪后样片的接缝前后两帧 / Workbench preview frames on both sides of the cut](assets/workbench-cut-comparison.png)

原片一侧以转写节选展示。可公开的原片与样片试听对照待补。  
The source side is shown as a transcript excerpt. A shareable before-and-after audio comparison is still pending.

## Personal AI Radar｜个人 AI 情报站

**中文**　我做这个工具，是为了看 GitHub 热榜时能先用中文判断项目是否值得点开，再回到作者的 README 核对。Windows 版已经跑通一次真实案例：保留 Astryx 在日榜快照里的名次，用公开 README 生成中文解读，缓存后在榜单卡片显示，并保留原文入口。

**English**　I built Radar to decide which trending GitHub projects are worth a closer look, then verify the details in the author’s README. In one Windows desktop test, Radar used Astryx’s public README to generate and cache a Chinese brief. The project card showed the saved daily rank, the cached brief, and its source.

### GitHub 热榜 → 中文摘要 → 原始来源 / GitHub Trending → Chinese brief → Original source

1. **热榜 / Trending.** 本地保存的 2026-11-12 GitHub 日榜快照中，`meta/astryx` 排第 1。 In the saved daily snapshot from November 12, 2026, `meta/astryx` is ranked #1.
2. **中文摘要 / Chinese brief.** 卡片说明它是 Beta 阶段的 React 设计系统，并提示适用场景和 React 19 及以上的要求。 The brief describes a beta design system for React, who might use it, and the React 19 or later requirement.
3. **原始来源 / Original source.** 卡片展开后可看到 GitHub 原简介和「解读依据 · README」。 The expanded card shows GitHub’s original description and links to the README used for the brief. [Astryx README](https://github.com/meta/astryx#readme) · [GitHub 仓库 / Repository](https://github.com/meta/astryx)

![情报站的 Astryx 日榜卡片、中文解读和原文入口 / Radar’s Astryx card with rank, Chinese brief, and source](assets/radar-astryx-trending-card.png)

截图来自隔离验收窗口，使用已保存的公开日榜快照和实际生成的中文解读。  
The screenshot comes from an isolated test window using a saved public ranking snapshot and the generated Chinese brief.
