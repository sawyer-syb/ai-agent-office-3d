# AI 办公室 3D · AI Agent Office 3D

一间住在浏览器里的 3D 小办公室：你当董事长，给 8 位 AI 员工派活、审活、记绩效；他们会在办公室里打字、思考、摸鱼，还会轮流离席去白板前讲两句、到饮水机接水、去窗边放空，或者凑到同事工位旁聊两句。办公室里还有一只叫初一的蓝陨石边牧在巡逻，累了就回窝里睡觉。

纯单文件静态版：一个 `index.html` 就是全部，不需要后端、不需要构建，数据存在浏览器本地。

![AI 办公室 3D 预览](preview.png)

## 怎么打开

直接双击 `index.html` 用浏览器打开即可。

> 唯一的小要求：页面会从 CDN 加载 Three.js（3D 引擎），所以第一次打开需要联网。离线时 3D 场景出不来，页面会给出友好提示，下面的看板、派活、绩效功能不受影响。

## 玩法

- **董事长派活**：在派活表单里写任务、选负责人（也可以先不指定），任务会进「待派活」列。
- **任务看板**：三列——待派活 / 干活中 / 待董事长审核，卡片可以前后移列，也可以删除。
- **审核与绩效**：任务走到「待董事长审核」后点「通过 ✓」，负责人绩效 +1，还有庆祝动画和满屏纸屑。
- **员工卡**：点 3D 场景里的小人，或点场景下方的员工小卡，可以看员工的职责、改他的状态（预设或自定义）、切换心情——小人的表情和动作会跟着心情变（认真工作 / 开心 / 思考 / 摸鱼 / 生气）。
- **空间列表**：总裁办公室 / 短剧工作台 / 内容工作台 / 设计工作台 / 办公工作台，是分类入口；不管选哪个，全员都还是在同一间大办公室里。
- **逛办公室**：拖动旋转视角，滚轮或双指缩放；墙上的挂钟走的是真实时间。

## 员工名单

| 员工 | 岗位 | 说明 |
| --- | --- | --- |
| Muse | 总管 | 制作、审查、调度，全办公室的活从它这儿过 |
| 即梦 | 生成师 | 出图出片 |
| ChatGPT | 文案 | 标题文案、翻译、收尾杂活 |
| 豆包 | 参谋 | 出主意、查资料、当第二意见 |
| DeepSeek | 参谋 | 深度推理、算账核对、难题攻坚 |
| Claude | 编程专员 | 写代码、改 bug；和总管 Muse 是两个员工 |
| Grok | 资讯参谋 | 盯热点、追快讯 |
| Gemini | 多模态参谋 | 查资料、看图读文档 |

Claude、Grok、Gemini 状态是「待接通」：工位和人都在，等你把对应家的 API 接进来就能真派活——接不接、怎么接，是你的事。

## 数据存在哪

所有数据（任务、绩效、员工状态和心情）都存在浏览器 `localStorage` 里，刷新不丢；换浏览器或清缓存就会回到初始演示数据（8 位员工绩效全 0 + 5 条通用示例任务）。

## 部署到 Muse

Muse 没有「从 GitHub 一键导入」的按钮，但把这个办公室搬进你自己的 Muse 很简单：

1. 下载本仓库的 `index.html`（或 clone 整个仓库）。
2. 在你的 Muse 聊天里把 `index.html` 作为附件发给它，说一句：「照这个文件，给我建一个一模一样的 AI 办公室空间。」
3. 你的 Muse 会照着文件把空间建出来，之后你就能像原版一样派活、审核，还能继续让它按你的想法改。

不想用 Muse 也完全可以：`index.html` 双击就能玩，或者开 GitHub Pages 在线打开——这个版本本来就是单文件、不依赖任何平台的。

## English

**AI Agent Office 3D** is a tiny 3D office that lives in your browser. You play the chairman: dispatch tasks to 8 AI employees, review their work and track performance on the whiteboard. Employees type, think, slack off, and take turns leaving their desks — presenting at the whiteboard, refilling water at the cooler, zoning out by the window, or chatting at a colleague's desk. A blue-merle border collie named Chuyi patrols the floor and naps in her bed.

- **Single file, zero backend**: everything is in `index.html`. Just open it in a browser (internet needed once, to load Three.js from CDN). All data is stored in `localStorage`.
- **Dispatch & review**: create tasks, move cards across To-do / Doing / Review, approve them to give the owner +1 performance — with a celebration.
- **Employee cards**: click any character to change their status and mood; faces and animations react.
- Claude, Grok and Gemini are "not connected yet" — their desks are ready for you to wire up their APIs, if you feel like it.
- **Use it in Muse**: there is no one-click GitHub import — just attach `index.html` to a chat with your own Muse and ask it to build you a Space from the file. Or skip Muse entirely: the file runs anywhere.

## License

MIT © 2026 sawyer-syb
