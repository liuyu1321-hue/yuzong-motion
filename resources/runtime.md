# 本地引擎与命令

本技能的制作方法源自 huashu-motion，基准为 0.6.1。技能内是操作方法、工程契约和处理方案模板。运行仍需上游 `om`、Node.js ≥22、本机 Chrome/Chromium/Edge、FFmpeg 与 ffprobe。

## 选择运行命令

优先复用已有本机安装，先跑 `om --version` 和 `om doctor`。PATH 上的 `om` 有时指向另一套旧版。可直接运行已检出的上游 CLI：

```sh
node /实际路径/huashu-motion/cli/om.js --version
node /实际路径/huashu-motion/cli/om.js doctor
```

需要从 npm 临时调用兼容版本时：

```sh
npx --yes huashu-motion@0.6.1 --version
npx --yes huashu-motion@0.6.1 doctor
```

下文的 `om` 代表上面已经核验的同一个入口。浏览器不在常规位置时，可设置 `OM_CHROME` 为已安装浏览器可执行文件的绝对路径。已有工程优先新建分支/目录副本验证，保留旧媒体。

## 从简报到交付

1. 调用 `om learn launch rhythm sound`（可选的本机偏好）、`om grab <目录或网址> <工程>`，人工核验素材。写方向及处理方案。需要播放预览时再启动本地 Studio。
2. `om templates`、`om new <工程> --template <id>`、`om scan <工程>`。常用起点：`blank` 自由合成，`keynote-ui` 截图与高亮，`kinetic-type` 动态文字，`ui-space` 界面空间层，`object-3d` 三维对象，`math-3b1b` / `whiteboard` 讲过程，`finance-chart` 图表，`talking-head` 口播包装。请使用自有/授权内容。仓内 Bean 角色形象有单独限制。
3. `om still <工程> --at 0,2.5,5`、`om beats <音源> --plot`、`om sound <工程> --music <曲目>`、`om check <工程>`。
4. `om studio <工程> --no-open` 在本机提供 URL；`om inbox <工程> --wait --timeout 30` 可限时取评语。收到后用 `om look`、`om set`、`om done` 处理。
5. `om render <工程> --format mp4`、`om qa <工程> --sheet`，按需要用 `om share <工程>` 或 `om export html <工程> --out <目录>`。视频分享和原稿打包均可留本地。

路径含空格时加引号。命令通常把项目、文件等位置参数放在 flag 前。在本地语音偏好可用时先导出录音，通过 `om voice --audio` 接入词时。原工具的 ASR 和素材库可能需要另备模型或首次下载，按当前任务权限和可用性处理。

## 归属

本派生技能名为 yuzong-motion，上游命令、项目运行库和许可证继续使用 huashu-motion 名称。来自 [花叔的 huashu-motion 源仓库](https://github.com/alchaincyf/huashu-motion/tree/f4f38bfe295a3f768753857be9236cc3277c7dad)。上游 MIT 授权随本技能署名文件交付；第三方字体、音乐、角色和素材按其授权。参见 [第三方说明](https://github.com/alchaincyf/huashu-motion/blob/f4f38bfe295a3f768753857be9236cc3277c7dad/THIRD_PARTY.md)。
