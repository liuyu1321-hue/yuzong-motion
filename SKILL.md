---
name: yuzong-motion
description: |
  制作或修改可编辑的代码动画（motion graphics），适用于产品发布片、UI 操作演示、动态解说、口播包装、片头循环、按时间或画面批注改片，以及 HTML/GSAP 与 om 工程的审片、导出。Use for editable motion graphics, launch films, product demos, explainers, frame-specific edits and local video QA.
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.yuzong-motion
  cangjie.capability-count: 6
  cangjie.entrypoint-count: 1
---
# yuzong-motion — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 仅写文案、做静态图、概念咨询或单纯发布内容，使用对应工作流。
- 完整手绘讲解、从文章自动转全片等已有指定流程的需求，遵循当前明确指定的技能与常驻偏好。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 新片按导演方向 → 镜头方案 → 可编辑合成 → 检查和导出执行。逐阶段按路由取卡，配乐或口播放在相应时间轴步骤。
2. 素材能证实主张才进入正片。取实机或提供的内容，记录由来，文字、设备与状态都可查。
3. 把片型和运动语言分别选择。先写观看顺序和节奏，再以最难一镜验证阅读与连续性。
4. 主合成存一个 index.html；可调值、可点对象和分镜稳定标记，同一时点可重复取帧。
5. 音轨先决定节奏网格，录音按词对齐；静音和透明层按交付需要处理。
6. 定点修改保留源差异和旧版本；完成检查、静帧、成片样张和文件信息复核后交付。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 从素材做新片或产品发布片；定动效方向与真实素材 | references/capabilities/direction.md | references/capabilities/treatment.md |
| 写 treatment 和镜头节奏；连续取景与跨设备演示 | references/capabilities/treatment.md | references/capabilities/audio.md、references/capabilities/composition.md |
| 搭 HTML GSAP 工程与可编辑变量；改画幅、排查 seek 或时间轴 | references/capabilities/composition.md | references/capabilities/delivery.md |
| 配乐、卡拍、声效；口播包装、词级字幕或透明 MOV | references/capabilities/audio.md | references/capabilities/treatment.md、references/capabilities/delivery.md |
| 按时间戳或画面批注定点改；保留已批准内容并提升现片节奏 | references/capabilities/revision.md | references/capabilities/composition.md、references/capabilities/delivery.md |
| 检查导出 MP4、GIF 或网页源码包；QA、首尾帧和透明视频验收 | references/capabilities/delivery.md | references/capabilities/composition.md、references/capabilities/audio.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 缺实机或授权素材而用户要求明确呈现该界面时，先完成所需取材或提供仅含已验证事实的画面方案。
- 需要真实导出时先核验本机 om、Chrome、FFmpeg/ffprobe。若不可用，清楚列出可交的源工程和欠缺的验证。
- 用截图、正常速度播放与声音检查完成质量判断，实际完成范围随交付说明。
