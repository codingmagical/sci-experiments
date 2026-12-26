# sci-experiments

[English](README.md) · **简体中文**

面向能源系统和人工智能研究的 Codex 技能。把一个假设变成可执行的对照实验，从原始结果复算指标，并判断证据是否足以回答问题。

## 试一试

```text
$sci-experiments 只设计实验。我要判断多智能体协作能否提高管网故障定位率。
比较强单体与协作系统，匹配可见信息和工具调用预算。说明如何计入拒判，不启动计算。
```

你会得到一份方案，列出独立工况如何划分、哪些对照能区分协作与额外调用的收益、各项指标的分母，以及何时停止。如果误报下降却有更多样本被拒判，先检查全体样本上的有效定位数，再解释已接收样本的定位率。

## 安装

[中文技能](zh-CN/sci-experiments/SKILL.md) · [English skill](en/sci-experiments/SKILL.md) · [Codex 技能说明](https://learn.chatgpt.com/docs/build-skills)

两版使用相同的调用名，选择一版即可。要安装中文版，可在 Codex 中发送下面的请求。

```text
$skill-installer 请从 https://github.com/codingmagical/sci-experiments/tree/main/zh-CN/sci-experiments 安装这个技能。
```

手动安装时，下载仓库，将完整的 `zh-CN/sci-experiments/` 或 `en/sci-experiments/` 目录复制到 ``/.agents/skills/`。仅供单个项目使用时放入项目的 `.agents/skills/`。确认目标文件是 ``/.agents/skills/sci-experiments/SKILL.md`。更新时先备份已有同名目录，避免在多个技能根目录重复安装。

## 按研究阶段使用

| 想做的事 | 示例请求 | 应得到什么 |
| --- | --- | --- |
| 核查进度 | 读取当前运行日志，只查进度。 | 已完成、失败、缺失和待验证项，附记录位置，不重跑 |
| 执行对照 | 按现有方案跑开发集消融，保持盲测集封存。 | 配置、原始输出、可复算的结果表和停止依据 |
| 解释负结果 | 从逐时记录复算质量平衡残差，解释峰值误差。 | 单位、时间窗、库存变化、异常工况及解释边界 |

程序运行完成、计算正确、假设得到支持是三个独立判断。可信的负结果也能完成实验。技能不会提供数据、求解器、模型账号或计算资源，执行时需要项目已有的环境与权限。

## 按需协作

- `anti-defensive-writing` 用于判断是否值得加测。缺少时沿用本技能的取舍和停止条件。
- 分析图可选 `sci-figure`、`ssci-plots` 或项目已有绘图工具。
- 写作与返修交给 [paper-writing](https://github.com/codingmagical/paper-writing)。两个技能可独立安装。

## 深入阅读

[能源与 AI 实验对照](zh-CN/sci-experiments/references/energy-ai-experiments.md) · [分阶段运行与交接](zh-CN/sci-experiments/references/execution-and-handoff.md) · [来源说明](zh-CN/sci-experiments/references/sources.md)

随附的 [Avoid Overkill](zh-CN/sci-experiments/references/avoid-overkill.md) 保留其[原始许可](zh-CN/sci-experiments/references/avoid-overkill-LICENSE.txt)。外部技能需另行获取。
