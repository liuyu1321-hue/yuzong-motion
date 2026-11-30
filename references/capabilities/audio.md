# 配乐、声音与口播包装

## R — 来源

[声音与配乐拟合](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/sound.md)、[音乐来源](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/music-sources.md)、[口播包装](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/talking-head.md)。

## I — 方法

配乐的情绪与段落决定镜头节奏，节拍决定事件落点。口播提供语义时钟，由关键词驱动包装出现。界面动效强调变化，声音在变化落地时帮观众感知。最终打包时按同一帧率、时间轴及既定音轨生成。

## A1 — 原仓库案例

Sofatap 原录有长停顿，制作者对比原视频字幕和波形找出自动词时间的偏差，再用已确认字幕边界组织镜头。见 [experience 音频及素材案例](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/experience.md#2026-10-17--narration-timing-from-om-voice---audio-on-halting-speech)。

## A2 — 触发

- “配乐卡点”“这句配动态字幕”“给实拍做花字包装”“透明 MOV”“voice cues / beat map”。
- 整片节奏交给镜头卡，最终音视频容器和版本交给交付卡。

## E — 执行

1. 明确输入是原录音、现成旁白、需新合成、仅音乐、静音还是透明层。默认合成沿用当前用户偏好，本机优先 VoiceStudio「刘雨的原声」或实际可用的内置能力，用户指定音色优先。服务不可用且必须合成，先说明并请用户提供可用录音或选择方式。
2. 音乐优先使用用户有权使用的音源、获授权的本地/已接入工具、`om music` 或可核验的开放授权曲目。记录来源、授权和必要署名。缺合适实曲而需要配乐时，可用源码内置方向或 ABC 原创谱做回退；清理 `warning score:`，交付时注明音源。
3. `om beats <track> --plot` 查置信度、波形、拍、抬升和尾段。明确脉冲时用 `OM.beat(n)`、`OM.downbeat(n)`、`OM.drop(i)`。低于 0.3 时按段落/时间剪，逐帧核对落点。超过最近节拍 80 ms 是运行时的检查提示；不替代耳朵。用 `OM.sfx(name,t)` 跟动作着落对齐，实曲参考每切最多一处声效。
4. 用 `om voice <工程> --audio <保存的录音或视频> --text <逐字稿>` 取得可用词时和 SRT；没有本机 ASR 时，可用 `--asr off` 按停顿近似对齐，报告这个精度并手查落点。实际文字按听到的表达核对。命中率低于约 50% 时先排查录音/文本，重复词和长停顿人工复查。同步用 `OM.cue('词',序号,'start'|'end')` 或核实的秒数，截取 3–6 个真正值得展示的时点。固定字幕位置，给脸、手和在讲的界面留空间。
5. 有素材的视频先探测 HDR，按原片和交付色彩空间验证，HDR→SDR 后检查画面。运行 `om check` 时若动态设置的 video 源被判为 `video-src`，给源码补入已核实的本地文件地址，并重新检查。全片跑 `om sound <工程> --music <曲目>`，核对音轨、合成长度、峰值和底噪/人声遮盖；改节奏后重算。透明交付用 `om render <工程> --transparent`，ProRes 4444 默认，WebM 视编辑端支持。清理所有背景及底层实拍，查 alpha 并叠到原素材验证。
6. 交付按需给合成与音轨、SRT、透明层，注明哪些词回退到秒、音乐来源、试听或语音对齐的实际核验范围。

## B — 边界

轨道跳拍、强拍识别多解、噪声和口音会影响工具。真实混音听感需要能实际试听的验收。Alpha 层正常是静音，由下方原片提供录音。静音成片请检查最终流列表；`--silent` 只控制缺音轨提示。
