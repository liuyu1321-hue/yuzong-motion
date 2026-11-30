# yuzong-motion

一个用于制作和修改**可编辑代码动效**的中文 Agent 技能。适合产品发布片、UI 操作演示、动态解说、口播包装、片头循环，以及按时间戳或画面批注修改已有工程。

## 安装到 Codex

把仓库克隆到个人技能目录，再新开一个 Codex 聊天。如果目录已存在，请先检查现有版本。

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/liuyu1321-hue/yuzong-motion.git ~/.agents/skills/yuzong-motion
```

在聊天里输入 `$yuzong-motion`，附上产品素材、视频脚本或已有工程。你可以这样描述任务：

> 用我提供的实机素材设计一段 15 秒的 UI 演示，给出运动方向、镜头节奏和关键帧方案。

> 检查这个 HTML / GSAP 工程，把 2.2 秒处的标题换成我给的文字，保留已批准的镜头。

## 六项能力

| 能力 | 用途 |
| --- | --- |
| [导演方向](references/capabilities/direction.md) | 从可核查的素材确定主张、片型和运动语言 |
| [镜头方案](references/capabilities/treatment.md) | 写镜头节奏、关键帧和操作连续性 |
| [可编辑合成](references/capabilities/composition.md) | 搭建 HTML / GSAP 工程，暴露可调参数与对象 |
| [音频与字幕](references/capabilities/audio.md) | 配乐卡拍、声效、口播与词级字幕 |
| [定点改片](references/capabilities/revision.md) | 按照时间戳或画面批注修改，并保留版本差异 |
| [验收与交付](references/capabilities/delivery.md) | 检查成片，导出 MP4、GIF、透明视频或网页源码包 |

[SKILL.md](SKILL.md) 是技能入口。[运行说明](resources/runtime.md) 列出了实际预览和导出所需的上游 `om`、Node.js、浏览器和 FFmpeg。先用 `om --version` 和 `om doctor` 验证本机环境。

## 来源与许可证

本技能基于花叔的 [huashu-motion 0.6.1](https://github.com/alchaincyf/huashu-motion/tree/f4f38bfe295a3f768753857be9236cc3277c7dad) 整理为中文工作流。上游引擎和模板请从原项目获取。原始版权及授权条款见 [MIT 许可证](LICENSE)。
