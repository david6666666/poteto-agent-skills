# Skill: 技能保持短、默认选择加入

## 何时用

在编写、整理或安装 agent skill / 插件包时：技能数量变多、描述开始挤占默认上下文，或准备把一次成功会话收成可复用技能。

## 步骤

1. 先问：这条技能是「我会明确调用的宏」，还是要默认出现在每次对话里？默认应是前者。能关掉自动注入（例如 front matter 里的 `disable-model-invocation`，或所用 harness 的等价字段）的，就关掉，只在调用时展开。
2. 把正文写短。长材料放到 assets / references，不要把上万词的说明书塞进 skill 正文。
3. 名称和描述会进入默认上下文：写得含糊或互相抢戏，会误导 agent，也可能和别的技能互相干扰。
4. 不要把「这次遇到的具体 bug」逐条记成禁令清单，那是过拟合。先记下事故，再抽成更稳定的工程原则。
5. 模型换代后回看并删除已经变成默认能力的技能，保护上下文。
6. 对会反复、默认用到的技能，用 eval / 消融判断它是否真的改善结果；必要时用不同模型家族的评委交叉比较，因为同一家族的模型可能更偏向自家输出。只是个人偏好的短 prompt，不必做很深的评测。

## 她的原话依据

> all of the skills actually have this front matter field called disable model invocation. … it tells the harness, “Do not auto-inject that description into the agent's context window,” … it's more opt-in … because I'm … very aware of this problem of … too much context pollution

> a skill that is easy to read for a human doesn't necessarily translate to better performance for an agent.

把具体 bug 写成技能会得到「一份 bug 清单」，她认为那是糟糕的技能，也是过拟合；更应蒸馏成如 attack the premise 这样的原则。

出处：Latent Space《Deep Dive on Grok Bot 1.0》口播，约 22:44、25:23、28:25（官方 VTT；整理说明见 [talk-grok-bot-1-0-deep-dive.md](../experience/talk-grok-bot-1-0-deep-dive.md)）。她转发该访谈的帖：[2026-12-04 13:40](https://x.com/poteto/status/2128726142148628828)（Asia/Shanghai）。
