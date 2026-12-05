# Codex

将完整技能目录放在 `~/.agents/skills/liuba-report-skill/`，用 `$liuba-report-skill` 调用。首次开始持续管理时沿用实际台账路径，或在 `$CODEX_HOME/work-reports/liuba-report-skill/工作汇报台账.md` 新建（未设置 CODEX_HOME 时用 `~/.codex`）。现有用户按 [台账规则](ledger.md) 迁入旧资料。 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)

用户确认后，从汇报聊天使用 Codex 的 `automation_update` 建立或更新绑定当前聊天的 `heartbeat`。使用 [通用提醒提示词](automations.md#提示词与日期)，开头显式调用 `$liuba-report-skill`，并传同一份台账的绝对路径。时间采用工具实际支持的时区语义，核实下次运行和绑定会话。周五单独设时可用两条互斥规则。在台账保存任务 ID，改时间、暂停或恢复时使用同一任务。 [Codex 同聊定时任务](https://learn.chatgpt.com/docs/automations#schedule-a-task-inside-a-chat)

定时运行和原会话应能可靠更新同一份台账；只有原会话能写入时，定时只发带日期的提醒。没有可用的同聊定时任务时，在原聊天手动回复「今日进展」并照常出稿。采用测试日期演练时，无需启用定时任务。