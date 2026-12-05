# liuba report skill

![liuba report skill 周报与月报流程海报](media/liuba-report-poster.png)

一个收集每日工作进展、在周五和月底前一天整理汇报草稿的 Agent Skill。预设每天 20:00 提醒（北京时间，含周末），收到当日进展后再出稿。设置、进展和报告集中在一份私有 Markdown 台账。

## 选择你的 agent

| 环境 | 安装与调用 | 提醒方式 |
| --- | --- | --- |
| Codex | 放入 `~/.agents/skills/liuba-report-skill/`，输入 `$liuba-report-skill` | 当前聊天的定时任务。[接入指南](references/codex.md) |
| OpenClaw | 使用共享目录或自己的技能目录，输入 `/liuba-report-skill` | Gateway cron，投递到已确认的汇报会话。[接入指南](references/openclaw.md) |
| Hermes Agent | 放入当前 profile 的 `skills/liuba-report-skill/`，输入 `/liuba-report-skill` | Gateway cron，支持的版本可保留回复会话。[接入指南](references/hermes.md) |
| Grok Bot / Grok Build | Bot 保存为私有技能；Build 加载完整目录 | Bot 使用 Routine；Build 可使用外部提醒。[接入指南](references/grok-bot.md) |
| Muse / Muse Code | Muse 粘贴对话版；Muse Code 可安装完整目录 | Muse 使用重复提醒；Muse Code 的会话定时适合短期试用。[接入指南](references/muse.md) |
| 其他 agent | 将完整目录放入宿主的技能目录，或粘贴[对话版](chat-edition.md) | 按宿主能力使用同聊提醒或手动提交进展。 |

支持 Agent Skills 的宿主请安装包含 `SKILL.md`、`references/` 和 `assets/` 的完整目录。只有普通聊天功能时，直接复制[对话版](chat-edition.md)，无需下载其他文件。 [Agent Skills 规范](https://agentskills.io/specification)

## 首次设置和日常使用

1. **首次使用**　在汇报聊天里调用技能。它会创建或沿用 `工作汇报台账.md`，再和你确认周报与月报模板、要跟踪的指标和提醒时间。可以回复「按默认启用」，也可以指定要改的内容。
2. **提交进展**　在原聊天回复关键成果、数据和卡点。当天没有新增时可以回复「无新增」。补录时带上日期，例如「补记 12 月 4 日的进展」。
3. **调整提醒**　在同一聊天说「把每日提醒改到 21:00」。如果周五需要单独设时，说「周五改到下班后的 18:30」。可用时间和投递方式见上方的接入指南。

台账中保留每一天的进展，以及周报、月报的当期待确认稿与定稿。已使用旧版的记录可迁入同一份台账。只有聊天功能时，可以保存技能输出的完整 Markdown，下次接着用。 [台账规则](references/ledger.md)

## 在测试聊天试跑

先用虚构日期模拟：「不启用提醒，也不写入正式记录。假设今天是北京时间 2026 年 10 月 30 日 20:00，先模拟一次每日问询。」应只看到一条带日期的问询。用原聊天模拟次日补录，回复「补记 10 月 30 日。新增线索 4 条，无新增成交。交付未达目标，供应商推迟两天，计划 10 月 31 日跟进。」应收到周报和月报各一份，均标明统计到 10 月 30 日。再回复「确认周报，月报目标还要调整」，检验两份草稿能否分别处理。

## 从每日进展到定稿

```mermaid
flowchart TD
    ledger["首次创建或沿用工作汇报台账.md"] --> setup["确认模板、指标和提醒时间"]
    setup --> ask["每天 20:00 问今日进展，时间可改"]
    ask --> wait["等待当日回复，包括无新增"]
    wait --> record["按日期记录进展"]
    record --> date{"问询对应哪一天？"}
    date -->|普通日期| daily["确认已记录"]
    date -->|周五| weekly["汇总本周进展，起草周报"]
    date -->|月底前一天| monthly["按周汇总当月进展，起草月报"]
    date -->|两个日期重合| both["同一天只问一次，回复后起草两份"]
    weekly --> review["在原聊天发草稿，询问需要调整的地方"]
    monthly --> review
    both --> review
    review -->|提出修改| revise["根据反馈改稿"]
    revise --> review
    review -->|确认| final["在台账保存已确认的定稿"]
```

周报首稿统计至周五，月报首稿统计至当月倒数第二个自然日。之后补录的周末进展或当月最后一天进展会归入对应周期。

## 预设模板

- **周报**　用三项以内的重点交代目标达成和成果，未达目标写清原因和下一步方案。下周目标写成可验收的结果。
- **月报**　包括当月回顾、核心数据、下月目标、风险与支持。每项下月目标写清衡量标准、关键动作、协同人和所需资源，默认 3–5 项。

[查看周报和月报模板](assets/report-templates.md)
