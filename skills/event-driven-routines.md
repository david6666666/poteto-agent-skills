# Skill: 事件驱动的 Routines

## 何时用

希望 bot 主动跟进，但不想被定时轮询烧额度时。

## 步骤

1. 区分两类触发：
   - **日程**：如每天早上检查 issue；
   - **事件/订阅**：如某客户邮件到达、某频道新消息。
2. 定时类：默认不要密于每小时（她的公开建议上限）。
3. 订阅类：先过滤事件，再唤醒 bot。
4. 审视现有 routine，能改成事件驱动的就改，使 bot「只在需要时醒来」。
5. 把可重复的动作下沉为脚本/skill，routine 只负责触发与编排。

## 她的原话依据

> hourly is the most frequent interval i would recommend for scheduled ones, and for a subscription you should filter the events first

> ask your bot to convert your routines to event based ones so it only wakes when it needs to!

出处：[2026-11-01](https://x.com/poteto/status/2116580481236115933)，[2026-12-02](https://x.com/poteto/status/2127826975704088770)（Asia/Shanghai）
