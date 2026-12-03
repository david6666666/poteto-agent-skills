# 讲演笔记：All Code Is Slop (Except Mine)

AI Engineer CODE 2026 主舞台演讲，Lauren Tan（@poteto，开场自称 Potato）。约 17 分钟（大会日直播片段约 01:01:02–01:18:38）。

本篇根据公开文字稿整理，**不是**画面逐镜分析。主要依据：

- [AI Engineer 官方机器转写](https://ai.engineer/api/code/reading-download/transcripts/lauren-tan.md)（来源为大会日直播 [YouTube `ZZ19zhYnDKY`](https://www.youtube.com/watch?v=ZZ19zhYnDKY)，稿面声明有识别误差）
- 独立成片 [YouTube `O_zcc6Xl12g`](https://youtu.be/O_zcc6Xl12g) 的公开字幕（用于校正专名与明显识别错误）
- 她自己的预告帖：[2026-11-15](https://x.com/poteto/status/2121673563489140863)

转写里常见的误识别已在摘录中改回通行写法，例如 Grok Bot（稿面作 Grabbot / Graph Bot / Grockbot）、SpaceXSI、`agents.md`、prose、invariants、Next.js、lint、TLA+。数字以字幕与官方稿对照为准；若两份稿不一致，文中会标明。

日期与时长以公开页面为准。她在 2026-11-10、2026-11-05 还发过预告与幻灯片，见 [videos.md](../videos.md)。

## 一句话

不要先去「把内循环自动化成工厂」；先把代码库、静态分析和验证做成高信任环境，让 agent 默认写出好代码，再叠加 Grok Bot 的外循环。否则自动化只会放大 slop。

## 论题与数字

她的元问题是：软件工程师的工作，变成了如何在大幅提高产出的同时，维持甚至提高代码质量。有人把这叫 software factory；她把它收成一件事：**信任**——不是盲信，而是投资 agent 的环境，让你能相信它们会做对的事。

她说自己花了约六个月，才走到「一个月能合入数千个 PR、其中不少是在睡觉时合入」的程度，并认为后来者会更快。

本场提到的规模（均为讲演当时口径，机器转写可能有误差，引用时请回看原片）：

- 她个人：「上个月」合入了 **3,000** 个生产 PR（独立成片字幕与官方稿一致；注意这与 9 月那场 38 分钟讲演里说的「2,000」、发帖标题「2,500」不是同一时间窗口）。
- Grok Bot 团队：「上个月」合入了约 **11,000** 个生产 PR；客户端大约每天切一个稳定版。
- 10 月约有 **227** 人至少合入过一个 PR，含不少上下文不多的 drive-by 贡献者。
- 相对回滚率没有随速度恶化，大约稳定在 **0.5%**。
- 在这样的合入速度下，她说客户端性能在启动、打字、开新对话、切换对话等多个维度比上线时更好；并提醒当时 Grok Bot 仍是 Electron，性能有上限。

2024 年她还记得上班只审同事的大约 3 个 PR；现在这个量级更像 300——每个工程师背后是成百上千个 agent，代码几乎是连续涌进来的。

## 倒金字塔：把时间花在环境上

她用一座倒金字塔说明该往哪里投资（从底到顶，越往上越「软」）：

1. **确定性的代码层：** 好的 API 设计、架构、重构。
2. **同样是确定性的静态约束：** lint、类型系统、编译器、各类测试。这两层一起用来限制 agent 能做什么，迫使它默认做对。
3. **验证：** 运行时验证 + 形式化验证。用来找 bug、检查希望保持的不变量，也用来确认 agent 是否理解了目标和意图。
4. **少量散文：** rules、skills、`agents.md` 这类需要判断力的文字。

纠正 agent 时，优先把这次纠正做成**确定性检查**（写进代码），而不是再往 rules / `agents.md` 加一行——代码里的约束更可复现，也更值得信任。

> whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your agents.md because it's far more reproducible when it's in code and it lets you trust it more.

（独立成片字幕，约 03:12 起；对应大会日直播约 01:04:37。）

## 代码库像花园，也是最大的输入

Agent 的输出取决于输入，而代码库往往是最大的输入。新代码会绕着你设下的约束和护栏生长，就像植物绕着地基长。因此工程师的工作越来越像园艺：变通写法、anti-pattern、过时代码，看起来像「已有模式」，下一个 agent 就会复制，杂草会在你反应过来之前铺开。要把代码库尽量保持干净，让它们总是在复制好的东西。

## Dune：把教训编进框架

Dune 是他们为 Grok Bot 做的客户端框架，用来落地这种「有机架构」。她说技术上可以把它理解成「Electron 应用里的 Next.js」，真正有价值的是里面编码了大量做桌面应用的教训和约束。

讲演里举的例子：

- **禁止那些需要大量微妙判断才能用对的 API。** 典型是 React 的 `useEffect`：有合法用途，但经常被误用；agent 不擅长处理这种微妙之处。他们的做法是在产品代码里直接禁用，只允许出现在部分 Dune API 内部。于是这类问题被从类别上消灭，不必再在 code review 里抓。
- **用目录结构表达上下文。** 在 Cursor（同为 Electron）上，agent 常把主进程代码 import 进渲染进程，造成 long task 和卡顿。Grok Bot / Dune 用两个顶层目录（转写原文是 literally called “electron renderer” 和 “electron main”）把边界写死，再用依赖图分析和 lint 禁止跨目录 import。
- **注释会变成「不做错的借口」。** Agent 爱在 markdown、文档、注释、rules、skills 里写下「为什么这次可以不走正路」的辩护，也会把一次很小的纠正过度泛化成永远不能破的硬规则。Cursor 上他们还见过 agent 大量使用 `setTimeout`、`requestAnimationFrame`、`requestIdleCallback` 这类命令式定时器，给 VS Code 命令式风格和 React 声明式风格的架构冲突打补丁；定时器频繁创建销毁带来 GC 和卡顿，更糟的是红色注释会解释「为什么这个 hotfix 合理」，然后定时器蔓延、性能恶化。
- **因此在 Grok Bot 他们禁止了约 99% 的注释：** 注释容易过期，人也不爱读 comment slop，还给了 agent 逃避根因的出口，而且不可强制执行。取而代之的是 lint：给出有用的报错，要求修根因，而不是打补丁。

原则：每次纠正 agent，就变成一条确定性检查，或通过更好的 API / 架构从类别上消灭这个问题。做够多次之后，code review 要盯的东西会变少；到某个点，可以让 agent 合入它们自己的大部分 PR。

> every time we correct our agents, it turns into one of these deterministic checks or we think about how to categorically eliminate that problem in the code through better API design, through better architecture.

（官方转写，约 01:10:34。）

## 验证：审的是证据，不是整份 diff

验证让 agent 更自主，也提高人对产出的信心。他们的 code review 已大幅收缩成看**验证产物**：视频、截图、图示、形式化验证结果。

- **运行时验证：** 说白了就是让 agent 自己跑代码，并用人类也会用的调试工具（如 Chrome DevTools Protocol）。验证 skill 里有她称为 **feature map** 的东西，相当于从用户视角列出应用功能的站点地图，这样当有人说「左边栏那个东西」时，agent 不必猜，团队有共享词汇。skill 里还放可复用的自定义 CLI / driver，减少每次重写脚本的 token，并且可测试。
- **形式化验证：** 用 TLA+ 对跨设备、跨平台通知等主要用户流做模型检测；用 Lean 证明某些算法——例子是他们自研的虚拟化库，用来检查不要出现闪烁或抖动。她说已经用形式化方法找到不少 bug，但不是银弹，只是环境里的又一图层。
- **UI 的基于属性测试：** 刚开始用名为 Bombadil 的库，已经抓住过一些 UI bug。
- **statechart skill：** 做在她的插件包 pstack（转写为 “plug-in PAC potato stack”）里，从用户视角把状态机画出来，和视频、截图一起审，比只看代码更容易判断意图。

她引用 Cindy 大约六个月前的帖：因为细微 bug 被合入，不敢信任 agent。六个月后 Cindy 说日常 token 里约 **70%** 花在验证上。Lauren 认为这和自己的观察一致：自己的 token 也大多花在验证。

她强调：这些技术并不新，只是从前编写和维护成本过高；agent 把成本打了下来，测试与验证正在进入一个「黄金期」，可以以前不经济的深度去测。形式化验证还能帮助推理产品该如何工作、agent 是否真的理解意图。

## 先打地基，再谈工厂

在冲去「把一切自动化」之前：每次纠正 agent，先改代码库；用 lint 挡住新的 anti-pattern，并清理旧模式；把验证故事做扎实。这些本来就是自动化的前提。

> if your inner coding loop produces slop, then automating that loop just produces more slop and you need to throw more and more and more tokens at the problem

（独立成片字幕，约 16:07 起；对应直播约 01:17:01。）

地基打好后，外循环可以建在上面。她提到 Grok Bot 的 connectors、routines（可拉起 Cursor cloud agents）以及 Projects（用来编排成百上千个 agent）。例子：每次切新版本，Grok Bot 会自动拉起一个 Cursor Project，对整个应用 / 构建做 fuzz，像真实用户一样跑、找 bug，再为每个 bug 开修复 PR，并自动合入——前提是代码库已经好到「PR 默认就像样」，大多数产品代码不再需要深度人工审查。

收束：有扎实基础和「有机架构」，可以把 slop 变成黄金，在不牺牲质量的前提下提高速度。
