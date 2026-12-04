# Skill: 清理易被 Agent 复制的无用注释

## 何时用

代码库里充斥「临时 workaround」「回头再修」类注释，或发现 agent 在复制这些注释扩散技术债时。也适用于 docstring / 面向 agent 的说明文字被当成默认标准、或不确定注释是否该留的时候。

## 步骤

1. 扫描注释，区分：解释真实平台 quirk / 不变量 的注释 vs. 描述临时黑客、过期 TODO、借口的注释。
2. 对后者：删除注释，并按第一性原理修问题（重构或删除 workaround）。
3. 可用 swarm / 批量 agent 先出**高层计划**：哪些该重构、哪些可直接删，再执行。
4. 把「禁止无意义注释」固化进 lint 或审查清单，避免回潮。

## 她的原话依据

> ban and delete most if not all code comments!
>
> agents love copying what already exists. a seemingly harmless comment explaining some temporary workaround is one of the worst viruses you can have in your codebase.

出处：[2026-10-14](https://x.com/poteto/status/2110149626133438732)（Asia/Shanghai）。她指向 pstack 的 `/no-comments` 作为现成工具。

她后来确认注释算非结构化文本，并说 agents don’t need docstring/注释，再用 `/no-comments`。

> yes! pstack has a /no-comments skill you can run to get rid of the comments

出处：[2026-12-04 05:05](https://x.com/poteto/status/2128596544651927852)（确认注释算非结构化文本；问句不是她的原文）

> agents don’t need it

出处：[2026-12-04 05:08](https://x.com/poteto/status/2128597343419396354)（回答 docstring / 注释在 agent 时代是否仍是标准；问句不是她的原文）
