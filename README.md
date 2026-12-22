# Celine × WorkBuddy 交接仓库

Terrence 的两个 AI 助理的配合黑板：

- **Celine**（Muse）：总控。负责任务拆分、写任务卡、验收、向 Terrence 汇报。
- **WorkBuddy**（腾讯 WorkBuddy）：执行。按任务卡做事，把报告写回本仓库。

## 流程

1. Celine 把任务卡写进 `tasks/NNN-*.md` 并推送。
2. Terrence 让WorkBuddy执行对应任务卡。
3. WorkBuddy按任务卡执行，把报告写进 `reports/NNN-*.md` 并提交到 main。
4. Celine 拉取验收，向 Terrence 汇报。

## 红线

- 不接触密钥、cookie、token、交易账户、警报系统。
- 任务卡只给完成该任务所需的资料，不共享完整记忆。
- 对外发消息、付款、下单、订票：先经 Terrence 批准。
- Agent 之间不直接下命令；跨 agent 传递经 Celine。
- 失败先报告根因，不反复重试烧额度。
