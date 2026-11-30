# 审片、导出和工程交接

## R — 来源

[制作步骤 5、7–9](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/SKILL.md#how-a-film-gets-made)、[验证与返工](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/verification.md)、[QA 和导出 CLI](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/cli/om.js)。

## I — 方法

先校验源和采样帧，再看导出媒体的结构、时间和观感。每种工具有一层可观察证据：静帧看排版和焦点，拼图找重复与空白，逐段检查找瞬时闪动，正常速度确认信息是否跟得上。交接保留可以再编辑的工程和实际用过的媒体资产。

## A1 — 原仓库案例

跨设备制作记录里，网页埋入画面在 JS 没报错时仍为空白，抽帧比对后修复初始状态。repo 自身宣传片在 37–38 秒收到声音断点反馈。见 [experience 跨设备条目](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/experience.md#2026-10-10--cross-device-product-demo-rendered-from-the-reference-method) 与 [README 样片记录](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/README.md#样片是怎么做出来的)。

## A2 — 触发

- “帮我验收并导出”“做循环 GIF”“我要剪映透明层”“打包可编辑文件”“contact sheet / render QA”。
- 按秒修一处走修订卡，换片型/画幅先检查 composition 的重排步骤。

## E — 执行

1. `om check <工程>` 要求 0 错误，逐条审阅警告、真正的遮挡和有意重叠。用 `om still <工程> --at 0,2.5,...` 看首帧、每场落定/接缝、信息最密和结尾；按目标播放尺寸核对中文字重、边距、排版和色彩。
2. 先轻量导出，再 `om qa <工程或MP4/MOV/WebM> --sheet`。读起手和最后帧、pops、dead、cuts、motion 明细与样张；QA 的进程退出码本身不代表通过。对业务阅读停顿核对理由，其余静止/闪变找回镜头和源码改掉。用能播放的条件按正常速度复看；必要时检查音轨。缺少实际观看或试听时说明。
3. 输出用户所需比例、格式和帧率。已验证运行时支持 24/25/30/50/60 fps。快速镜头可在最终导出尝试 `--blur`。模糊中的硬切错位时，让切在 `(floor(t*fps)+0.5)/fps` 并复核，时间单位秒；动态计数按整帧求值。透明和 GIF 先用常规采样。以 `ffprobe` 核验分辨率、时长、视频编码、帧率和音轨/像素格式。
4. 循环先对视频使用 `om qa <视频> --loop --sheet`，检查边界和视觉连续，再按需要由 `om share` 产 GIF 或选指定时间段，核对 GIF 本身的头尾/帧率/大小。透明图层用声音卡的叠底测试。签名按用户/项目约定，默认运行时会在符合条件的末尾显示上游工具署名，可用 `data-om-signature="off"` 控制；品牌画面文字和上游许可证分别说明。
5. 交付可编辑 `index.html` 和本地依赖，提供确切的版本媒体、按需 SRT/GIF/本地静态页；确认 `om export html` 的源码包可解开预览。Studio 预览在本机启动，给实际 URL。只在用户要求时操作发布或上传。用户验收后可从 `om learn harvest` 提取记录，注明个人偏好、单次观察和重复验证的差别。

## B — 边界

工具检查筛出症状，无法评定风格或完整听感。不同播放器的色彩管理、转码和透明通道支持存在差异。测试使用的短片和帧率不能作为所有机器的吞吐承诺。

## 配套资源

路径相对于本文件；脚本需先检查运行条件，不因附带而自动执行。

- [resources/test-prompts.json](../../resources/test-prompts.json)
- [resources/test-results.md](../../resources/test-results.md)
