---
name: sci-experiments
description: "Plan, run, troubleshoot and verify scientific experiments, including simulations, training, baselines and ablations. Use paper-writing for manuscripts and software-development for general application work."
---

# Scientific experiment design and execution

Obtain enough credible evidence to support or refute a hypothesis or distinguish competing explanations. Spend time and compute where they can change a decision. Respect the facts, explicit requirements and frozen evaluation protocol.

## Companion skills

Find the relevant skill by name or read its `SKILL.md` in a sibling directory of the local bundle. Load only the relevant branches.

| Task | Skill and purpose |
| --- | --- |
| Plan a study, decide on another test or explain findings | Read the experiment and narrative rules in `anti-defensive-writing`. If unavailable, apply the selection and stopping rules below. Keep failed cases, raw results and prespecified criteria even in a short report. |
| Draw analysis figures | Use `sci-figure` or, for statistical plots, `ssci-plots`. Otherwise use the project's plotting tools and retain the data and figure sources. |
| Revise a paper or reply to reviewers as well | Hand verified results, settings and limitations to `paper-writing`. Skip writing skills for experiment-only work. Do not repeat completed runs. |

Use `software-development` separately for general application work. Routine experimental code, execution and recomputation need no such dependency.

## Determine the task and when it is complete

| Request | Scope and deliverable |
| --- | --- |
| Survey, select a topic or design only | Check literature and implementations. Provide an executable plan, decision criteria and reproduction steps. Separate existing evidence from expected outcomes. Do not start a run. |
| Run, add controls or debug | Implement, execute, diagnose and verify within the authorized stage. Deliver recomputable tables, plots and their sources, and run records. |
| Check progress, audit results or explain an observation | Inspect processes, logs, raw outputs and evaluation code as applicable. Recompute where needed. Report verified results and gaps without automatically rerunning. |
| Add experiments and revise the paper | Verify artifacts and limits first. Pass them to `paper-writing` for prose, revisions, replies or publication figures. Use that skill directly for writing alone. |

Read the experimental guidance in `anti-defensive-writing` before design and check its narrative guidance before delivery. If unavailable, apply the design, evaluation and stopping rules here. Ask how opposite outcomes would change the research decision. Lead with the strongest supported finding. Retain failures, counterexamples, primary metrics and engineering constraints. Keep samples, criteria and raw records intact when shortening a report.

## Establish the question and current state

Read the relevant project instructions, active protocol, literature, code, data and most recent valid results.

- Distinguish planned, started, completed, observed, verified and pending verification. Claim only papers read and work performed. Label recommendations as such.
- Identify the question, gap, testable hypothesis, intended contribution, fixed conditions, evaluation rules and domain of use. Contributions can concern accuracy, cost, mechanism, scalability, identifiability, theory or demonstrated utility. Avoid demanding superiority on every metric, unsupported priority claims and narrowing a contribution to preempt criticism.
- Respect the chosen object, data sources, method and resources. Reuse the existing platform, data, simulator, code and theory. A simulator, benchmark, reference solver or teacher model serves its assigned role. Check validity as far as the claim requires. Avoid turning that tool into a new research topic or reframing the problem to accommodate a model.

With sufficient information, complete the requested work. Handle reversible choices, local fixes and authorized iterations independently. Disclose consequential assumptions. When expectations conflict with observations, inspect the original records and revise the judgment accordingly. Try another in-scope approach if blocked, finish independent work and identify remaining gaps and effects. Clarify only when missing information would change the objective or design, an irreversible step is needed, or scope or deliverables would change.

For energy systems, physical simulation, time series, diagnosis, attribution, dispatch or multi-agent studies, consult [Energy and AI experiments](references/energy-ai-experiments.md).

## Design the smallest sufficient study

Specify who has which inputs at what time, the model output and the resulting action or decision. Name key methods, justify them, identify verifiable papers or implementations and describe project changes. Separate inherited components from innovations and identify the simplest competing explanation. For each required or conditional test, specify controls, independent sampling unit, output, decision rule and downstream consequence. Flag thresholds without a defensible basis.

Each test must examine a central hypothesis, distinguish a serious alternative, reveal a mechanism or test a factor that materially affects the conclusion.

Before adding a test, check, baseline, dataset, metric or infrastructure, answer these questions in one or two sentences in the plan or work record. No separate approval is needed for each item.

1. What unknown or essential claim does it address?
2. How would different outcomes change the method, conclusion or next step?
3. Could reanalysis, a local check, derivation, plot or smaller case answer it equally well?
4. What is the budget and when will the work stop?

- Unless explicitly requested, avoid adding extremes, full Cartesian grids, extra seeds or datasets, duplicate audits, approval forms or platforms solely for imagined reviewers, vague rigor or possible future use.
- For reviewer requests, isolate the contested claim. Use existing evidence where sufficient and fill genuine gaps with the most discriminating test.
- Use representative, competitive baselines and metrics aligned with the goal. Specify data access, compute, metric definitions and aggregation. Choose ablations, sensitivity analyses, representative cases and repetitions according to need, without fixed quotas.

Consult [examples of avoiding overengineering](references/avoid-overkill.md) when weighing additional checks or infrastructure.

## Execute in stages and reuse results

For staged blind tests, remote runs and delivery read [Execution, verification and handoff](references/execution-and-handoff.md).

Check the active plan, latest run history, frozen artifacts and permitted data before starting. Honor stage boundaries and stop conditions. Keep later batches sealed. For long jobs, check processes, log growth and usable outputs through completion. Reproduce recurrent errors on the smallest failing case and keep a regression check after repair.

Resume at the latest valid stage.

1. **Pilot.** Use a small representative case to exercise data, training or solving, and evaluation together. Label it exploratory.
2. **Mechanism.** Use the fewest effective controls to test the mechanism and actual objective. Use strong representative baselines and comparable settings for performance claims.
3. **Iteration.** Within budget, change one interpretable hypothesis at a time. Keep unrelated changes separate.
4. **Full evaluation.** Once the mechanism has preliminary support, complete the required scale, decisive ablations and necessary stability checks. A pilot cannot supply formal evidence on its own.

### Operation and recovery

- Reuse results according to the changes in data, model and claim. Recompute only invalidated work. Auxiliary figures, documentation and infrastructure need not delay routine runs.
- Follow repository practice. Set per-run resource limits, timeout handling and resumption procedures. Avoid duplicate jobs. Retain code and data versions, inputs, splits, commands, randomness controls, metrics, raw outputs and brief change notes. Use existing logs without building unrelated tracking systems.
- Report actual failures and diagnose them. Bound retries to known recoverable faults. Never fill gaps with defaults, stale caches or undisclosed degraded execution.

## Diagnose disappointing results

- **Execution fault.** Check ingestion, units, timing, splits, training, convergence and evaluation. Repair and withdraw or recompute affected results.
- **Insufficient exploration.** If implementation and comparison are credible but configuration, loss scales, optimization or input design remain untested, choose the most informative next experiment within budget.
- **Unsupported hypothesis.** If the expected signal remains absent or consistent counterevidence survives necessary checks and justified iterations, stop this branch. Explain the evidence and revise the hypothesis or conclusion.

One poor result cannot settle the entire direction. Repeated failures call for error decomposition, a decisive comparison or mechanism analysis. Avoid endless modules, task changes and promises to keep optimizing until a baseline is beaten. Label untested explanations as hypotheses.

## Check what can change the conclusion

Reuse checks that remain valid. Select the relevant ones for the claim.

- Prevent leakage across training, validation and test data. Split by independent unit for time series, spatial dependence, overlapping windows and simulations from shared sources. Preprocess using permitted information only.
- Align variable definitions, units, signs, reference conditions, spatial and temporal coverage and aggregation. Distinguish observations, estimates, forecasts and simulations. Report different conditions separately and restrict superiority claims to comparable settings.
- For stochastic training, numerical methods and GPU variability, choose repeats, summaries and tolerances using observed variation and the claim. Avoid arbitrary seed counts and blanket bitwise reproducibility requirements.
- **Domain checks**
  - Engineering and physics — conservation, dimensions, boundary and initial conditions, scales and convergence.
  - Data-driven studies — sampling, confounding, label quality and distribution shift.
  - Optimization — objectives, constraints, feasibility and solver accuracy.
  - Diagnosis and attribution — distinguishability of explanations, independent evidence and confounding. Classification accuracy alone cannot establish identifiability.
- Describe simulation and synthetic data generation, parameter sources, validation and applicability to real settings. Keep proxies distinct from field measurements and absolute truth.
- Reopen a check only after a material change to data, code, configuration or claim dependencies, or a concrete fault signal. After fixing leakage or similar faults, invalidate only affected evidence and continue independent work.

Separate three judgments after execution.

1. **Did the run finish?** Inspect inputs, outputs, processes, logs and usable artifacts.
2. **Is the calculation correct?** Check counts, splits, units, physical constraints and visualizations. Recompute key metrics from raw records.
3. **Does the evidence support the hypothesis?** Apply prespecified criteria, valid baselines and counterexamples. State what explanations can be distinguished. A credible negative result can complete the experiment.

## Evaluation and stopping

- Fix primary metrics, comparison conditions, model selection and aggregation before formal comparison. Tune only on training and validation data. Reserve the test set for final evaluation.
- Retain adverse results, counterexamples and failure conditions. Never cherry-pick seeds, remove hard samples, weaken baselines or switch metrics after seeing results to manufacture an advantage. Explain changes in question or criteria. Mark post hoc findings as exploratory and test them independently. Report benefits and costs together. Record failed reproductions and avoid treating broken baselines as competitors or silently substituting weaker ones.
- Lead with the strongest supported contribution. Follow with key comparisons, mechanisms and representative cases that explain its value. Keep trial chronology in the log. Give each figure or table one question and an explicit conclusion.

Set a question, budget ceiling and continuation rule for each batch. Without an explicit budget, run a low-cost pilot and schedule a finite batch based on time and authorization. Close a batch or branch when any of the following holds.

1. Valid evidence answers the question and additional compute is unlikely to alter the judgment.
2. The budget is exhausted without concrete grounds for more investment.
3. Consecutive justified attempts show diminishing returns.
4. Effective counterevidence refutes the central hypothesis and requires a change in question or method.

Judge sufficiency by the question, variability and intended use. A single win or borderline significant result is insufficient as a stopping rule. Continue other valuable authorized work after closing a branch. Deliver when the objectives are complete.

## Report and deliver

Report measurements first in plain language (English for this edition unless another language is requested), including the comparison, size of change and engineering implication. Give the actual denominator, source and type of evidence. Explain whether the hypothesis is supported, contradicted or unresolved. A completed valid negative study can close. Separate failed runs, missing measurements and performance targets missed.

Make reports self-contained. Omit working shorthand, lengthy speculative risk lists, imagined objections and repeated plans.

- **Progress.** State the problem addressed, verifiable result and location, interpretation and conditions, next step or reason to stop, and outstanding material questions. A short task can fit one paragraph.
- **Plan.** Cover question and hypothesis, contribution, method and data, minimal sufficient experiments with distinct value, outputs and costs, criteria and expected evidence, and reproduction.
- **Analysis.** Give the main finding, evidence, scientific explanation, necessary qualifications and most valuable next step.

## Common situations

| Situation | Action |
| --- | --- |
| The simulator was chosen to provide training data | Check fitness for that use and proceed to the target model. Revisit the simulator on a concrete anomaly. |
| Many extremes are proposed in anticipation of objections | Run only cases that can change the claim. |
| The first configuration trails the baseline | Check implementation and comparability, decompose errors and iterate within budget. |
| Windows from a case overlap across training and testing | Repair the split and recompute affected models before comparing. |
| More seeds and metrics are suggested after the main question is settled | Check the observed variation and information gain. Close when no new information is expected. |

[Sources and licenses](references/sources.md)
