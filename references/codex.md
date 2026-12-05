# Codex

将完整技能目录放在 `~/.agents/skills/liuba-report-skill/`，用 `$liuba-report-skill` 调用。原有设置和记录保存在 `$CODEX_HOME/work-reports/liuba-report-skill/`（未设置 CODEX_HOME 时用 `~/.codex`）。在新机器上沿用这个位置，当前聊天和任务都需要能访问它。 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)

用户确认后，从汇报聊天使用 Codex 的 `automation_update` 建立或更新绑定当前聊天的 `heartbeat`。使用 [通用提醒提示词](automations.md#提示词与日期)，开头显式调用 `$liuba-report-skill`。时间采用工具实际支持的时区语义，核实下次运行和绑定会话。周五单独设时可用两条互斥规则。保存任务 ID 后用同一任务改时间、暂停或恢复。 [Codex 同聊定时任务](https://learn.chatgpt.com/docs/automations#schedule-a-task-inside-a-chat)

本机资料应在运行时可访问。没有可用的同聊定时任务时，在原聊天手动回复「今日进展」并照常出稿。采用测试日期演练时，无需启用定时任务。