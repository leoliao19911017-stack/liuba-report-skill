# Hermes Agent

## 安装与手动使用

将整个仓库克隆或解压为当前 Hermes profile 下的 `skills/liuba-report-skill/`，保留 `SKILL.md`、`references/` 和 `assets/`。Hermes 有独立的 profile 时，使用正在运行的 profile 路径。设置了 `HERMES_HOME` 时以实际解析出的目录为准。常见默认路径为 macOS/Linux 上的 `~/.hermes/` 和 Windows 上的 `%LOCALAPPDATA%\hermes\`。 [Hermes 技能目录](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills#skill-directory-structure)

```bash
git clone https://github.com/leoliao19911017-stack/liuba-report-skill.git ~/.hermes/skills/liuba-report-skill
hermes skills list --source local --enabled-only
```

在 Hermes 聊天里输入 `/liuba-report-skill`，也可以用 `/skill liuba-report-skill`。首次使用由主技能建立 `工作汇报台账.md`。用户可在原聊天手动问询、补记指定日期、生成并确认草稿。内置命令有同名冲突时使用 `/skill`。 [Hermes 技能命令](https://hermes-agent.nousresearch.com/docs/reference/slash-commands)

## 定时提醒

1. 在用户选定的 Gateway 私聊或话题中启动设置。等用户确认时间、时区、投递目标和模板后再启用。已有台账按实际使用的私有路径沿用。新用户可放在当前 profile 的 `work-reports/liuba-report-skill/工作汇报台账.md`，记录设置、进展、草稿和定稿。旧资料由主技能迁移。验证定时运行与交互会话均可读写同一个私有绝对文件路径，再将该路径填入[通用定时提示](automations.md)。Hermes 的 cron 在新会话运行，用户回复后从同一份台账找回日期和状态。 [Hermes 定时任务](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron#skill-backed-cron-jobs)
2. 使用本机暴露的 `cronjob_manage` 工具（文档也写作 `cronjob`）。先用 `action=list` 核对台账中同一 profile 和聊天已保存的任务 ID。有则更新，首次用 `action=create`，传 `skills=["liuba-report-skill"]`、确认的 `schedule`、`name`、`prompt`、`deliver="origin"`。支持时设 `attach_to_session=true`，当用户回复原私聊或推送所在话题时，可以接着运行。CLI 或 API 会话可能无法捕获可投递的来源，`origin` 此时可能回退到其他频道或本地文件。使用确实可投递的来源，或请用户确认一个明确的单一投递地址，再启用任务。 [Hermes 来源投递和后续回复](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron#continuable-jobs-reply-to-a-cron-delivery)
3. 每天北京时间 20:00 的表达式为 `0 20 * * *`。例如用户单独选择了周五 18:30，则用互斥的两条表达式 `0 20 * * 0-4,6` 和 `30 18 * * 5`。有 `timezone` 参数时传用户确认的 IANA 时区，例如 `Asia/Shanghai`。旧版可能沿用 profile 时区，核对实际时区和 `next_run_at`。发现不符时保持手动模式，或让用户确认可用的排程设置。 [Hermes 定时时区](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron#per-job-timezone)
4. 任务成功时核对 Gateway 正在运行、任务 ID、状态和下次运行时间，将已核验的配置、ID 和状态写回台账，保留已有记录。定时运行输出最终提醒后直接结束，用户回复进入下一轮。重复运行或无需投递时，按平台协议输出 `[SILENT]`。 [Hermes 静默输出](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron#silent-suppression)

定时会话不能核验同一台账，但投递目标已经确认时，只发送带日期的提醒，请用户回原聊天登记。提醒轮无需读取或更新台账、整理报告。工具或投递目标也无法核验时，在台账记录提醒未启用，继续支持同聊手动问询、录入和出稿。
