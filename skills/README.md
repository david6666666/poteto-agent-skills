# Skills

这里是从她的公开帖蒸馏出的**通用** skill 风格说明：写成可交给任意 coding agent 的操作草案。它们**不是** pstack 源码拷贝，也不包含任何助手内部实现。

每条 skill 都要求：正文里能指出至少一条她的公开出处；证据不足的只记名、不展开。

| Skill 文件 | 对应她强调的点 | 主要出处 |
| --- | --- | --- |
| `align-intent.md` | 用自己的话复述目标 | [2110047236369547621](https://x.com/poteto/status/2110047236369547621), [2116576229319233596](https://x.com/poteto/status/2116576229319233596) |
| `verification-first-loop.md` | 先有自验证再谈自主 | [2109436202554372476](https://x.com/poteto/status/2109436202554372476) |
| `codebase-as-memory.md` | 把重复错误固化成约束 | [2109699980248408574](https://x.com/poteto/status/2109699980248408574), [2106542593656111276](https://x.com/poteto/status/2106542593656111276) |
| `automate-goal-process.md` | 目标→过程→自动化 | [2123159537016533493](https://x.com/poteto/status/2123159537016533493) 长文 |
| `event-driven-routines.md` | 主动但省唤醒 | [2116580481236115933](https://x.com/poteto/status/2116580481236115933), [2127826975704088770](https://x.com/poteto/status/2127826975704088770) |
| `prune-comment-viruses.md` | 清理易被复制的无用注释 | [2110149626133438732](https://x.com/poteto/status/2110149626133438732) |
| `ablate-agent-facing-text.md` | 用消融 eval 证明面向 agent 的文字配得上上下文 | [2128593148456898836](https://x.com/poteto/status/2128593148456898836), [2128595523787431957](https://x.com/poteto/status/2128595523787431957) |
| `layered-verification.md` | 约束 + 经验 + 形式化分层 | [2118416074601545968](https://x.com/poteto/status/2118416074601545968) |
| `feedback-to-merge-loop.md` | 反馈→工单→复现→修复→合并 | [2107510472601985336](https://x.com/poteto/status/2107510472601985336) |
| `opt-in-short-skills.md` | 技能要短、选择加入，并用 eval 证明 | Latent Space 深访口播（见 [talk-grok-bot-1-0-deep-dive.md](../experience/talk-grok-bot-1-0-deep-dive.md)）及她的转发帖 [2128726142148628828](https://x.com/poteto/status/2128726142148628828) |

未单独成文、但她命名过的 pstack 技能（`/statechart`、`/reframe`、`/poteto-mode` 等）见 [../experience/tools-and-stack.md](../experience/tools-and-stack.md)，避免在证据不足时编造步骤。

2026-12-06 的 samwise（定期例行；让代码库更确定、可验证、对 agent 更省 token；拔掉的杂草写成规则；底层 pstack）不另开文件。原则已在 `codebase-as-memory.md`，可验证见 `verification-first-loop.md`，定期例行见 [automation-engineering.md](../experience/automation-engineering.md)。长注记在 [tools-and-stack.md](../experience/tools-and-stack.md) 第 7 节。

2026-12-07 的工厂争论、确定性护栏、ADR eval、pstack 会消失、KTLO agent，也不另开 skill。分别记在 [pitfalls-and-failures.md](../experience/pitfalls-and-failures.md) 第 6 节、[evals-and-quality.md](../experience/evals-and-quality.md) 第 8、10、11 节、[tools-and-stack.md](../experience/tools-and-stack.md) 第 2 节、[automation-engineering.md](../experience/automation-engineering.md) 第 7 节。ADR 的步骤仍用 `ablate-agent-facing-text.md`。
