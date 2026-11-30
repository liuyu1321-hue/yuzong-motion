# 可编辑且逐帧确定的合成

## R — 来源

[工程契约](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/contract.md)、[模板与配音 cue](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/grammars.md)、[CLI 源码](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/cli/om.js)。

## I — 方法

一个合成负责一段成片。单一主时间轴受外部播放器驱动，参数、对象和镜头都可以定位。对任意时点，先明确画面里的物体、相机、字幕、计数应该是什么状态，再编码成时间的函数。素材和字体留在工程内，工程能预览、抽帧和导出同一帧。

## A1 — 原仓库案例

复利解说把金额、图表和标签连到同一组可编辑变量，用户指出数值后通过 `om set` 修改。工程参考强调可见量共享单一来源。见 [experience 复利案例](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/experience.md#2026-10-09--data-explainer-made-cold-from-the-skill-alone)。

## A2 — 触发

- “做成可编辑的 HTML/GSAP”“动态数字跟源数据一起变”“横屏转竖屏”“跳到某帧样子不一样”。
- 画面改稿从修订卡定位，最终媒体文件验收从交付卡进入。

## E — 执行

1. 从运行资源核对同一套 Node、浏览器、FFmpeg 与 `om`。查 `om templates`。内容吻合时用 `om new <工程> --template <id>`，复杂业务连续性从 `blank` 自行合成。已含 `index.html` 的工程直接编辑或另建副本。
2. 根目录保留一个 `index.html`。合成元素声明 `data-composition-id`、宽高，注册一个暂停 GSAP timeline 到 `window.__timelines[id]`，用 `scene:<id>` 给镜头命名。文件、字体、运行库放本地。
3. 在 `data-composition-variables` 登记主要文案、关键数字、色彩和可调时长。文本用 `data-var-text`，CSS 用自定义属性，逻辑从 `OM.vars()` 取值。逐字生成的文本容器声明 `data-om-var`。给可反馈对象稳定的 `data-om-id`，画布或 WebGL 物体用 `OM.region` 或对应投射 helper。ID 随对象持续，改字时也继承。
4. 用时间轴显式设初态，关键 tween 写起止值并按需 `immediateRender:false`，避免负时间、历史状态、`overwrite:true` 和无种子的随机数。位移、缩放、旋转用 transform。相机写定姿态序列，Canvas 更新用 `OM.clock(tl, draw, duration)`。片长可跟随 closing hold；用户需要固定时长才用 `data-duration` 并核对最后一个事件。
5. 查 `om scan` 的对象、场景和参数，跑 `om check`，比较重点帧的顺放、直接跳转或逆向跳转。画幅变化用 `om fork <旧> <新> --size 1080x1920`，实际重排并重验裁剪与安全区。

## B — 边界

可渲染的合成若缺标注，会降级定点编辑。切换比例后必须重新检查阅读和布局。检测给出 `history-dependent` 时，当前播放渲染和直接跳帧可能不同，先排除元件初态、回调和叠加 tween。
