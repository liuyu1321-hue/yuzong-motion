# 定点修订与整体重剪

## R — 来源

[评论循环](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/contract.md#the-comment-loop)、[重剪方法](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/punch-up.md)、[CLI look/inbox](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/cli/om.js)。

## I — 方法

先把请求分到可定位的一处修改或全片节奏改造。局部改动沿着时间、对象和源码找到最小操作。整体改造先从判断不成立的镜头读出问题，再调整景别、观看动作和声音。两端都保留能并排核验的旧版。

## A1 — 原仓库案例

Grok Bot 粉丝样片第四版的反馈点在首帧，修改方向是把注意力集中到打字；README 记录第六版得到肯定。Today 样片保留原配色与词句，换成特写、追赶、爆发快切和停顿。见 [样片记录](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/README.md#样片是怎么做出来的) 与 [rhythm §8](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/skills/huashu-motion/references/rhythm.md#8-a-case-the-same-film-boring-and-not)。

## A2 — 触发

- “2.2 秒改这个字”“这个画面停久一点”“把已有影片剪得有节奏”“punch up / point-to-edit”。
- 新片的局部方向选择走导演卡，状态历史故障走合成卡。

## E — 执行

1. 定点反馈：持有 Studio 时用 `om inbox <工程> --wait --timeout <秒>` 获取时间、目标和变量，`om look <评论ID> <工程>` 查看整帧和局部。有指定秒但无评论时用 `om look <工程> --at <秒>`。源文件备份放 `tools/` 或项目历史。
2. 变量覆盖就用 `om set key=value <工程>`，否则局部修改 `index.html`。保持对象 ID 稳定。时长变更时重新对齐后续事件、旁白和配乐。检查源 diff、同一帧及邻接帧；有评论时用 `om done <id> <工程> --note "<修改>"`。
3. 整体改造：取片段时点、QA 动作图、样张与现有音轨。保留已确认的事实、文字、品牌、核心对象和旧版，列出重复版式、景别和失衡节奏。给同版式段替换有目的的全幅、细节特写、空间镜头或并列释放，再以节拍/事件重排。
4. 比较同一时间窗的前后帧、版式清晰度、底层事实与检查输出。用户指定的格式同样重新导出，说明变更位置、内容和仍需观看/试听确认的内容。局部冲突用项目版本恢复。

## B — 边界

没有时间或目标且选择会带来明显差异时，先用相邻镜头证据缩小范围。改核心风格、产品宣传主张或配音策略需要对应的明确指示。运动量指标仅定位审片区间。
