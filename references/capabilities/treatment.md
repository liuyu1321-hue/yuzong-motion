# 镜头结构与处理方案

## R — 来源

[导演处理方案](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/director.md#5-treatment-the-beat-map-and-four-stills)、[节奏](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/rhythm.md)、[产品演示连续性](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/product-demo-continuity.md)、[片型库](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/library/formats.md)。

## I — 方法

处理方案（treatment）同时写“整支片怎么起落”和“这个镜头怎样让人看懂”。连续镜头依靠视线跟着共享对象和业务事件走，快切依靠节拍和稳定识别点，混合型让观看与强调交替。镜头移动时长与落定后阅读时长分开调。最复杂的一镜先用真实素材、字体和目标尺寸走通。

## A1 — 原仓库案例

文档观察一条跨设备演示，从设备全景到输入近景，回到全景引出桌面，最后向详情聚焦并用结果通知回扣。证据来自原仓库的抽帧和时间窗复核。可以迁移用户操作和焦点交接顺序，时码和界面是案例条件。

## A2 — 触发

- “镜头怎么连”“演示步骤太碎”“开头没钩子”“先给我分镜”“beat map / treatment / continuity”。
- 素材与方向读导演卡，现片故障集中读修订卡，确定音乐网格读声音卡。

## E — 执行

1. 输入选定方向、事实证据、时长范围和画幅。有音乐时先做选曲与节拍分析，静音片用秒数列事件。
2. 在 `treatment.md` 写连续/快切/混合路线和节奏曲线：起手、加速/爆发、需要的停顿、高潮、收束。发布片默认首帧可作海报，重点约在 3 秒内出现；短剧、平静品牌和循环按 brief 处理。每个段落列事件密度、景别及阅读窗口。
3. 一行记录一个事件：秒或小节.拍、操作/信息变化、主要阅读区、对象锚点、镜头起止、落定、音符或声效、下一镜新增内容。对连续演示保留操作→反馈→结果。用内容、设备框、取景层、固定字幕分层实现。
4. 平面聚焦取景在左上变换原点、滚动已计算且父层无额外未计入变换时可用 `x=vx-bx-s*fx`，`y=vy-by-s*fy`。`f` 为局部焦点，`v` 为目标画面点，`b` 为包装层变换前的布局位置，`s` 为倍率。空间方案先规划镜头姿态与最终阅读方向，使用工程运行时提供的相机动作。
5. 先在最终尺寸做最难的接缝、信息密集镜头或产品结果；用 `om still` 产出开头、主镜、最密、片尾四种帧并记录时点。看清字和焦点后再铺全片。短素材可以合并视角，仍记关键事件。配套处理方案模板见资源清单。

## B — 边界

连续移动不会自动保证信息连续。目标小、预期新状态未出现、运动抢在用户操作前时，改取景、补状态或推迟剪切。快切按阅读量调整，停顿需要能说清其功能。资料中的秒数和速度用作参考。

## 配套资源

路径相对于本文件；脚本需先检查运行条件，不因附带而自动执行。

- [resources/treatment-template.md](../../resources/treatment-template.md)
