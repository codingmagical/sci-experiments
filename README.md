# sci-experiments

**English** · [简体中文](README.zh-CN.md)

A Codex skill for designing, running and verifying experiments in energy systems and AI. Turn a hypothesis into a controlled comparison, recompute metrics from raw records and decide what the evidence supports.

## Try it

```text
$sci-experiments Design only. Does agent cooperation improve fault localization
in a gas network? Match evidence and tool-call budgets against a strong single
agent. Explain how abstentions enter the denominators. Do not start a run.
```

Expect a plan that defines independent cases, separates the benefit of cooperation from extra calls, specifies denominators and states when to stop. If false alarms fall while abstentions rise, check correct localizations across all cases before interpreting accuracy among answered cases.

## Install

[English skill](en/sci-experiments/SKILL.md) · [中文技能](zh-CN/sci-experiments/SKILL.md) · [Codex skills guide](https://learn.chatgpt.com/docs/build-skills)

Both editions use the same invocation name. Choose one. To install the English edition, send this request to Codex.

```text
$skill-installer Install the skill at https://github.com/codingmagical/sci-experiments/tree/main/en/sci-experiments
```

For a manual install, copy the entire `en/sci-experiments/` or `zh-CN/sci-experiments/` folder into `~/.agents/skills/` for your account or `.agents/skills/` in a project. The user-level entry point should be `~/.agents/skills/sci-experiments/SKILL.md`. Back up an existing copy before updating and avoid duplicates in other skill roots.

## Choose a stage

| Goal | Example request | Expected result |
| --- | --- | --- |
| Check progress | Read the latest logs and report status only. | Completed, failed, missing and unverified items with record locations, without a rerun |
| Run a control | Run the planned development ablation. Keep the blind set sealed. | Configuration, raw outputs, a recomputable table and a stopping decision |
| Explain a negative result | Recompute mass balance from hourly records and investigate peak errors. | Units, time windows, inventory changes, failure cases and limits on interpretation |

A completed run, a correct calculation and a supported hypothesis are separate judgments. A credible negative result can complete the study. Bring the project's data, solver, model access and compute environment for actual runs.

## Companion skills

- `anti-defensive-writing` helps decide when further testing matters. The skill includes selection and stopping rules for use on its own.
- Use `sci-figure`, `ssci-plots` or the project's plotting tools for analysis figures.
- Hand verified results to [paper-writing](https://github.com/codingmagical/paper-writing) for manuscripts and reviewer responses. Either skill can be installed independently.

## Further reading

[Energy and AI comparisons](en/sci-experiments/references/energy-ai-experiments.md) · [Staged execution and handoff](en/sci-experiments/references/execution-and-handoff.md) · [Sources](en/sci-experiments/references/sources.md)

The bundled [Avoid Overkill](en/sci-experiments/references/avoid-overkill.md) retains its [original license](en/sci-experiments/references/avoid-overkill-LICENSE.txt). External skills are distributed separately.
