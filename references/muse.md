# Muse 和 Muse Code

## Muse 个人助理

1. 在 Muse 应用或网页中打开用于汇报的聊天，粘贴[独立对话版](../chat-edition.md)全文，请 Muse 按该规则记录进展、生成草稿并请你确认。
2. 先确认周报和月报模板、指标和提醒时间，再请 Muse 创建重复提醒。可以发送下面这段话，并把时间改成你的设置。
3. 在 Muse 的 `Upcoming` 核对提醒时间。收到通知后回到汇报聊天回复，带上问询日期即可补录或识别迟回的进展。

> 请每天北京时间 20:00（含周末）提醒我提交当日工作进展。在通知里写明完整日期，请我回汇报聊天带上这个日期，回复关键成果、数据和卡点。隔天回复也沿用通知上的日期。周五和月底倒数第二天也只发这一次提醒。草稿等我在汇报聊天回复后再准备。设好后请告诉我时间和时区。

[Meta 官方聊天与提醒说明](https://www.meta.com/help/superintelligence/1331373868832401/) · [Meta 官方重复提醒说明](https://www.meta.com/en-gb/help/superintelligence/1484325780075655/)

## Muse Code

把完整仓库下载或克隆到本机，再运行以下命令。目录应包含 `SKILL.md`。

```sh
muse skills validate ./liuba-report-skill
muse skills install ./liuba-report-skill --scope user
muse skills inspect liuba-report-skill
```

在 Muse Code 的汇报会话调用 `/liuba-report-skill`。如果共享目录已启用，也可以从 `~/.agents/skills/liuba-report-skill/` 加载。

短期试用可在确认设置后通过 `/loop` 创建会话内任务，并指定定时轮只问当日进展。核对终端本地时区和任务记录。重复任务依赖该会话运行，最多可比基准时间晚 30 分钟，且会在创建 7 天后到期。长期固定时刻提醒可通过系统提醒接续，收到提醒后在原会话提交进展。

[官方技能命令](https://dev.meta.ai/docs/muse-code/extending#skills) · [官方会话定时规则](https://dev.meta.ai/docs/cookbook/loop-and-cron#understand-timing-and-lifetime)