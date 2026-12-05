# OpenClaw

## 安装与调用

在目标 OpenClaw agent 的主机运行 `openclaw skills install git:leoliao19911017-stack/liuba-report-skill@main`。也可以把完整技能目录放到 `<workspace>/skills/liuba-report-skill/`。默认本机实例也能读取 `~/.agents/skills/liuba-report-skill/`，同一位置已有安装时可直接复用。用 `openclaw skills info liuba-report-skill` 检查是否 Ready 且可调用，再在要接收提醒的聊天中用 `/liuba-report-skill`。远程 Gateway 以其主机和目标 agent 的技能清单为准。 [OpenClaw 技能安装](https://docs.openclaw.ai/cli/skills)

## 在原聊天安排提醒

完成首次确认后，在目标聊天内使用 OpenClaw 提供的 `automations` 或 `cron` 工具，按实际工具名调用。先按已记录任务 ID 或本聊天中的任务查找现有排程。用以下参数创建北京时间每天 20:00 的任务，将示例中的指令占位文本换成 [通用提醒设置](automations.md) 的触发指令，并带上已确认的绝对数据目录。 [OpenClaw 任务执行方式](https://docs.openclaw.ai/automation/cron-jobs/payloads) · [排程与时区](https://docs.openclaw.ai/automation/cron-jobs/schedules)

```json
{
  "action": "add",
  "job": {
    "name": "liuba report skill｜每日进展",
    "schedule": { "kind": "cron", "expr": "0 20 * * *", "tz": "Asia/Shanghai", "staggerMs": 0 },
    "sessionTarget": "current",
    "payload": { "kind": "agentTurn", "message": "<已填好数据目录的触发指令>" },
    "delivery": { "mode": "announce" }
  }
}
```

- 优先用创建聊天绑定的投递路由。当前会话的定时运行有自己的子会话，普通回复仍回到原聊天，汇报记录依赖共享数据目录。不能从普通 CLI 调用推断 `current`。使用 CLI 时，只有从运行时确认原聊天的会话键和投递坐标后才设置 `--session "session:<key>" --announce`，并按渠道需要填写 `--channel`、`--to`、`--thread-id` 及 `--account`。CLI 对应用 `--cron`、`--tz` 和 `--exact`；避免用未核实的最近聊天或从内部会话键猜外部 ID。 [OpenClaw CLI 会话规则](https://docs.openclaw.ai/cli/cron#sessions) · [投递路由](https://docs.openclaw.ai/automation/cron-jobs/delivery)
- 周五时间不同时，用两条互斥规则。例：其他日期 20:00 是 `0 20 * * 0-4,6`，周五 18:30 是 `30 18 * * 5`。两条都采用同一时区、数据目录和原聊天投递方式。同一天重复运行且无需发问时，OpenClaw 支持用 `NO_REPLY` 静默完成。 [OpenClaw 投递与静默](https://docs.openclaw.ai/automation/cron-jobs/delivery)
- 推荐数据目录为实际 OpenClaw 状态目录下的 `work-reports/liuba-report-skill`。先解析 `OPENCLAW_STATE_DIR` 或运行 profile 的真实状态目录，默认 profile 通常是 `~/.openclaw`。确认原聊天和定时子会话在 Gateway 上都能访问同一个绝对路径；若只能访问工作区，在双方可读写且不随技能发布的私有位置保存。
- 创建或改时后，用 `openclaw cron get <id>` 或对应工具的 `get` 核对启用状态、下一次运行和投递配置，按 [通用提醒设置](automations.md) 保存实际状态。排查用 `openclaw cron list --all` 和 `openclaw cron runs <id>`。任务存在或执行成功与问询已经送达是两个状态，必要时核对 run 的投递状态。 [OpenClaw 自动化 CLI](https://docs.openclaw.ai/cli/cron)

Gateway、原聊天路由或共享目录无法使用时，按通用流程手动运行。在同一聊天发「开始今日进展问询」、按日期补录，或请技能生成指定周报和月报；设置中记录提醒还未启用。