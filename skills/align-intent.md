# Skill: 对齐意图（用自己的话复述）

## 何时用

开新任务、长会话中途换目标、或语音倾倒大量背景之后，在让 agent 动手前。

## 步骤

1. 用自然语言（可语音转写）说明目标和约束，先不要急着给实现细节。
2. 要求 agent：**用自己的话重述**——它认为你的目标是什么、要解决的问题是什么。
3. 对照复述，纠正误解，再批准执行。
4. 若同一类误解反复出现，把澄清写进项目说明或专用 skill，而不是每次口头补丁。

## 她的原话依据

> restate in your own words what you think my goals are and what the problem i'm trying to solve is

> extremely useful to ensure that you and your agent are aligned on the goal

> … use voice mode … Then, at the end, tell your bot to “restate this in your own words”

出处：[2026-10-14](https://x.com/poteto/status/2110047236369547621)，[2026-11-01](https://x.com/poteto/status/2116576229319233596)（Asia/Shanghai）

她在 2026-12-04 这场对谈里再次把 `/in-your-own-words` 说成约一句话的技能，并强调意图才是瓶颈。详见 [talk-grok-bot-1-0-deep-dive.md](../experience/talk-grok-bot-1-0-deep-dive.md)。
