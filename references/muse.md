# Muse 和 Muse Code

## Muse 个人助理

1. 在 Muse 应用或网页中打开用于汇报的聊天，粘贴[独立对话版](../chat-edition.md)全文，请 Muse 按该规则记录进展、生成草稿并请你确认。
2. 首次设置请 Muse 建立一份私有 `工作汇报台账.md`，已有就沿用。若它能持续读写这份文件，请它给出可再次打开的私有文件引用。若当前只有聊天可用，请它输出完整 Markdown 供保存，之后发最新台账继续处理。
3. 先确认模板、指标和提醒时间，再请 Muse 创建重复提醒，在 `Upcoming` 核对时间。收到通知后回汇报聊天，带上问询日期。若 Muse 无法打开已经保存的台账，同时附上最新版本。

> 请每天北京时间 20:00（含周末）提醒我提交当日工作进展。在通知里写明完整日期，请我回汇报聊天带上这个日期，回复关键成果、数据和卡点。若不能读取工作汇报台账，请我在回复时一并提供最新台账。隔天回复也沿用通知上的日期。周五和月底倒数第二天也只发这一次提醒。草稿等我在汇报聊天回复后再准备。设好后请告诉我时间和时区。

[Meta 官方聊天与提醒说明](https://www.meta.com/help/superintelligence/1331373868832401/) · [Meta 官方重复提醒说明](https://www.meta.com/en-gb/help/superintelligence/1484325780075655/)

## Muse Code

把完整仓库下载或克隆到本机，再运行以下命令。目录应包含 `SKILL.md`。

```sh
muse skills validate ./liuba-report-skill
muse skills install ./liuba-report-skill --scope user
muse skills inspect liuba-report-skill
```

在 Muse Code 的汇报会话调用 `/liuba-report-skill`，首次设置按技能指引建立私有台账，后续沿用其绝对路径。如果共享目录已启用，也可以从 `~/.agents/skills/liuba-report-skill/` 加载。

短期试用可在确认设置后通过 `/loop` 创建会话内任务，并指定定时轮只问当日进展。核对终端本地时区和任务记录。重复任务依赖该会话运行，最多可比基准时间晚 30 分钟，且会在创建 7 天后到期。长期固定时刻提醒可通过系统提醒接续，收到提醒后在原会话提交进展。

[官方技能命令](https://dev.meta.ai/docs/muse-code/extending#skills) · [官方会话定时规则](https://dev.meta.ai/docs/cookbook/loop-and-cron#understand-timing-and-lifetime)