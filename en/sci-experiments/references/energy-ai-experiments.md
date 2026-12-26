# Designing and validating energy and AI experiments

Select checks for the claim. When a physical model, simulator or language model is a supporting tool, verify the properties needed for this conclusion. Reuse valid evidence.

## 1. Choose controls from the question

Specify inputs available at decision time, outputs, physical requirements and the unit of evaluation. Identify the publications and implementations behind each design or control. Check differences between papers and code that could change the result. Record full model names, verifiable sources or implementation locations, changes, data provenance and decision rules. Separate fixed choices from selections on development data.

| Question | Discriminating comparison | Evidence against the explanation |
| --- | --- | --- |
| Does new information improve forecasts? | Hold origin, model and history fixed. Vary only accessible information. Include an appropriate naive or engineering baseline. | The gain disappears when revisions are removed or release delays are replayed. |
| Does the physical mechanism help? | Toggle the mechanism with comparable data, training budget and evaluation. Independently recompute error and constraint residuals. | Only the training loss improves. Independent constraints and target quantities do not. |
| Does cooperation help? | Use a strong single agent, reasonable rule or communication-free variant with matched evidence, models, tools and total budget. | Equal information and calls erase the difference. |
| Does optimization deliver net benefit? | Compare feasibility and cost under the same initial state, external inputs, constraints and pricing. | Gains rely on retrospective repairs, unequal supply, depleted inventory or omitted penalties. |
| Are causes identifiable? | Pair cases with similar observations but different causes. Check which new evidence changes the decision. | Anomalies are detectable, but swapping causes leaves location, time or contribution indistinguishable. |
| Can a fast model replace a computation? | Match task, tolerance, hardware and batch. Time critical steps and the entire process for both methods. | Gains require free precomputation, a reference solution unavailable at inference or unequal accuracy criteria. |

Simultaneous changes establish only a joint effect. To attribute a gain to one mechanism, eliminate the leading alternative with existing outputs or a targeted ablation. Retraining after removal measures what a replacement can learn. Masking at inference measures reliance by the current model.

## 2. Case and physical checks

Verify connectivity, component direction, dimensions, initial state, boundaries and controls. Check that the case activates the mechanism. For a storage takeover, inspect actual output and inventory by device before and after withdrawal. If a constraint never approaches its limit, leave the ability to handle it unresolved.

Reconcile absolute and gauge pressure, standard and operating volumes, mass and energy, heating value basis, power and accumulated energy, sampling interval and settlement-day boundary. State conversion efficiency, losses and timestep alignment across energy carriers. Follow project sign conventions and record conversions.

For example, with a common mass basis, positive inflow and outflow magnitudes, known venting and own use, and disjoint outflow categories, independently compute the interval residual.

$$
r = M_{\mathrm{in}}-M_{\mathrm{out}}-M_{\mathrm{use}}-M_{\mathrm{vent}}-[S(t_1)-S(t_0)] .
$$

All terms are mass or mass changes within the same control volume. Integrate rates over actual intervals. Inspect hourly and regional residuals as well as cumulative closure to expose cancellation. Unknown withdrawals, measurement errors and inventory estimation errors prevent unique attribution from the residual alone.

Check numerical implementation with a hand calculation, undisturbed small case or known solution. Select independent physical replay, another solver or a timestep sensitivity check according to the claim. After algebraic convergence, assess actual pressure, inventory, energy and actions. Recompute independently from raw trajectories where possible, avoiding the scoring function under test. Base tolerances on dimensions, scale, solver accuracy and use. Retain nonconvergent runs.

## 3. Information access and fair comparisons

- **Forecasting.** Distinguish event, acquisition and availability times. Reconstruct information at each forecast origin. Check lags, windows, interpolation, backfills, observed future weather and label generation. Match origins and horizons, using rolling backtests where appropriate. Fit normalization, imputation and parameter selection on permitted training or development data.
- **Shared origins.** Choose the independent unit for the intended generalization, such as device, operating day, parent trajectory, scenario family or network. Group before windowing. Check perturbed copies, neighboring windows and preprocessing caches. Distinguish a new period on the same network from new conditions, equipment or topology. Report target-domain information used for calibration, labels or retraining separately.
- **Agents and tools.** Define visible observations, messages, timing and decision rights per role. Verify actual calls. Inspect filenames, prompts, shared state, evaluators and return fields for answer leakage. Distinguish evidence supplied by physical tools, rule-based corrections and model inference. Replay identical evidence when needed and compare call counts, latency, context and compute. Mock calls test workflow only.
- **Dispatch and control.** Match environments, action ranges, constraint tolerances and initial and terminal requirements. Separate feasibility and cost at first decision, after safeguards and after retrospective repair. Document the information available to a full-information bound, centralized reference and executable local policy. An upper bound with privileged information is not a deployable peer.
- **Diagnosis and uncertainty.** Give denominators separately for false alarms on normal cases, misses on abnormal cases, abstentions and localization among accepted cases. Consider both coverage and width of prediction intervals. Account for shared calibration and common simulation errors.

## 4. Statistics and decisions

Retain paired differences for each case and their aggregation rule. Estimate uncertainty at the independent sampling level. Where needed, resample matched scenario families or time blocks. For windows nested in days nested in trajectories, choose the level according to dependence and the generalization target. Random seeds describe algorithmic variability and do not increase the independent engineering sample count by themselves.

Evaluate effect size, interval and smallest worthwhile engineering gain together. If the interval for a difference crosses zero, the direction remains uncertain. Equivalence or noninferiority requires a prespecified margin and suitable analysis. Report absolute costs, violations and critical local failures alongside aggregate gains. Mark post hoc subgroups as exploratory and avoid promoting the best of many slices to the primary result.
