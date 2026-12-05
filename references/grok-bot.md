# Grok Bot

## 安装和调用

1. 打开要用来汇报的一对一 Bot 聊天，把[独立对话版](../chat-edition.md)全文粘贴进去。发完后请 Bot 保存为名为 `liuba-report-skill` 的私有技能。
2. 在同一个聊天说「使用 liuba-report-skill，先确认我的周报、月报和提醒设置」。如果 Bot 找不到技能，在侧栏打开 `Connect apps`，进入 `Private skills` 为该 Bot 启用。
3. 首次设置让 Bot 在它能持续读写的私有位置建立 `工作汇报台账.md`，已有就沿用。请它提供绝对路径或可再次打开的私有文件引用。设置、日期进展和两类报告的草稿及定稿都写进这一份。Bot 只能聊天时，请它给出完整 Markdown，手动保存，后续带最新台账回复。

[官方技能和定时流程说明](https://docs.grok.com/grok-bot/skills-routines-and-automations#save-a-skill)

## 设置 Routine

确认模板、指标和提醒时间后，请同一个 Bot 创建 Routine。可以把这段话发给 Bot，并把时间改成你的设置。

> 请创建一个名为「liuba report skill｜每日进展」的定时 Routine，预设每天北京时间 20:00（含周末）。运行时使用 liuba-report-skill，按设置打开同一份私有工作汇报台账，在这个聊天问当日进展并带上完整日期。同一天只问一次。台账无法打开时，只发注明日期的提醒，请我带上最新台账回复。等我在这里回复后，再用台账记录和起草报告。创建后告诉我保存的时间和时区。

若 Routine 无法读取台账，使用[仅提醒提示词](automations.md#提示词与日期)。用户在原会话带上完整日期和最新台账提交进展，便可继续确定报告周期。周五与月底倒数第二天重合时，一次回复分别生成两份草稿。

在 `Settings → Bot → Timezone` 核对时区，在 Bot 的 `Details → Routines` 核对 `When to run` 和启用状态。若有 `Test`，可用虚构进展验证问询和回复是否留在同一聊天。云端 Routine 在笔记本关闭时也可运行，计划和结果以 Bot 中显示的状态为准。

[官方 Routine 设置与测试](https://docs.grok.com/grok-bot/skills-routines-and-automations#create-a-routine)

## Grok Build

如果你使用的是 Grok Build 终端或 Agents Window，把完整目录安装到 `~/.agents/skills/liuba-report-skill/`，在本机聊天调用 `/liuba-report-skill`。首次设置时按同一方式建立台账。终端的 `/loop` 按间隔运行并会立即触发一次。需要每天固定时刻时，使用能按墙钟时间触发并将问询送回汇报聊天的提醒渠道。云端 Agent 的技能目录与本机不同，按官方同步流程安装。

[Grok Build 技能目录](https://docs.grok.com/build/agents-window/skills) · [终端后台任务](https://docs.grok.com/build/features/background-tasks)