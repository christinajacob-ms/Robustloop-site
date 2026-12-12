# RobustLoop — Funding & Support Brief

**Controlled sensor-stream fault analysis for robotics software**  
Christina Jacob · Solo founder · December 2026

## The engineering question

A fault in a sensor stream and a software consumer's response to that fault are two different things. The stream can be measured in terms of timing and data characteristics; a particular program then applies its own processing and detection rules.

RobustLoop investigates the relationship between:

1. a defined fault introduced into a sensor stream;
2. the resulting stream parameters measured by the analysis;
3. the fault-type flag, if any, set by a specific robotics software consumer.

The current reference consumer is a ROS 2 implementation called `RobustImuIntegrator`. Its flags are consumer-specific classifications, not universal measures of danger, damage or robot safety.

## What is implemented

The current architecture includes:

- Controlled fault injection into synthetic sensor streams.
- Measurement of stream characteristics such as interval spread, missing sequence numbers, latency excursions, timestamp jumps, clock drift and outlier behaviour.
- Parameter-specific confirmation tolerances, combining absolute floors with a relative tolerance of 25%.
- Clean-stream uncertainty estimates; a repeated-copy check also accounts for spread across K=20 copies.
- A ROS 2 reference consumer with explicit criteria for six fault types: `jitter`, `packet_loss`, `latency_excursion`, `stale_timestamp`, `clock_drift` and `outlier_burst`.
- Phase-shifted repeated injections. If the same evidence produces the same result across repeats, the outcome is classified as Deterministic; if outcomes differ, it is classified as Timing.
- An eight-case synthetic held-out split protected from the prompt probe, arm-menu probe and replay workflow.

The reference consumer requires at least eight messages. Its `Harm` flag is an internal operational label: a fault is recorded only when the consumer sets the corresponding fault-type flag on the freshly generated clean stream. If it does not, the reason is recorded as the consumer not flagging that type. This means only that the reference consumer did not flag it under its implemented criteria.

Orientation angle is measured alongside the stream analysis and stored as a regression bound of `max(measured error × 3, 10⁻⁴ rad)`. Orientation error does not trigger fault recording.

## What the held-out set currently establishes — and what it does not

The protected held-out split contains eight synthetic cases:

- One freeze case.
- One none case.
- One ambiguous Arm case with no present fault.
- One packet-loss case.
- One outlier-burst case.
- One none case for the Strom source.
- One ambiguous Strom case with no present fault.
- One jitter case.

Among the six consumer fault types, the held-out set currently includes only `packet_loss`, `outlier_burst` and `jitter`. It does not include `latency_excursion`, `stale_timestamp` or `clock_drift`. It also does not include overload. **latency_excursion is absent from the held-out set today.**

The set is a limited independent check of selected cases. It is not evidence that all six fault types have been validated, that the classifications transfer to other consumers, or that the results predict real-world robot safety or damage.

## Measurement rules and interpretation

Stream parameters are confirmed when the absolute difference is within the parameter-specific floor or the relative error is within 25%. If the measured value is zero, relative error is zero when the claimed value is also zero and one otherwise. The floors differ by parameter; they are not one universal error threshold.

A symptom is present when its rounded magnitude exceeds the larger of its floor and three times the applicable uncertainty. For clock drift, uncertainty is the standard error of the OLS slope. For other parameters, uncertainty is derived from clean-stream null measurements; the repeated-copy gate uses the larger of the prior uncertainty and observed copy spread.

Other thresholds in the implementation have separate meanings. For example, the reference consumer's 150 ppm drift criterion and latency-excursion criteria are consumer detection rules, not the general 25% parameter tolerance. The factor of three used for the orientation regression bound is separate again.

No general fault-onset time is stored as a detector parameter. An injection placement such as `onset_fraction` determines where a fault is introduced; it is not a measured onset result. Timestamp jumps are measured by jump height. Latency-excursion logic identifies runs for its own analysis, but the detector does not store onset, period or channel as reported parameters.

## The central technical work ahead

The next stage should test the relationship between configured injection parameters, measured stream characteristics and reference-consumer classifications.

1. Expand held-out coverage to include fault types absent from the current set.
2. Report configured-to-measured parameter agreement separately by parameter and case.
3. Examine repeatability and phase sensitivity, including the distinction between Deterministic and Timing outcomes.
4. Preserve provenance for the stream, injection configuration, seed, ordering, consumer version and output.
5. Evaluate the current criteria with additional consumers and processing models.
6. Obtain independent technical review of the protocol and results.

A result that fails a stated tolerance or produces an unexpected consumer flag should be reported as a limitation or failure case, not reframed as a successful prediction.

## Development stages

### Stage 1 — Validate the current measurement and classification chain

- Expand the held-out set, especially for `latency_excursion`, `stale_timestamp` and `clock_drift`.
- Compare configured and measured stream parameters using the existing parameter-specific floors and relative tolerance.
- Report consumer flags and absent flags as consumer-specific outcomes.
- Test repeatability across phase-shifted runs and explain differences.
- Document uncertainty, false flags, missed flags and ambiguous cases where the evaluation design supports those measures.

**Exit evidence:** a traceable test matrix, per-fault results, explicit limitations and independent technical review.

### Stage 2 — Test transfer to other consumers

- Add additional robotics software consumers and processing models.
- Separate stream measurements that remain consistent from classifications that depend on consumer-specific rules.
- Expand source formats and scenarios only where the validation question is clear.

**Exit evidence:** results reported separately for each consumer and tested scope, including failures and unsupported cases.

### Stage 3 — Establish practical relevance

- Consult robotics engineers about a concrete testing or debugging workflow.
- Agree a scoped use case before requesting real logs or extensive data access.
- Compare controlled test cases with real sensor streams where appropriate.
- Determine whether the analysis informs a real engineering decision.

**Exit evidence:** a documented use case, evidence from the agreed workflow and a clear assessment of practical value.

## Why external input matters

The most useful contribution at this stage is technical scrutiny: reviewing the stream metrics, the reference consumer's detection criteria, the held-out test design and the limits of the conclusions. Robotics-team data may become useful later, after the specific validation question and data requirements have been agreed.

No robotics partner commitment is currently confirmed.

## Funding approach

RobustLoop is seeking grant funding and other non-dilutive support for a staged technical validation programme. Detailed budget assumptions and milestone costs are shared directly with relevant funding organisations and tailored to programme eligibility.

No equity investment or company shares are being offered under the current funding strategy. The incorporation country remains undecided, so founder-cost and payroll assumptions require jurisdiction-specific review.

## Founder

Christina Jacob is a Mathematics and Physics student at the University of Bonn and the solo founder of RobustLoop.

**Contact:** christina.jacob.ms@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/christina-jacob-71a3b2425

---
*This brief distinguishes implemented logic, the limited current held-out evidence and proposed validation work. It does not claim general risk ranking, real-world harm prediction or validation across all fault types and robotics programs.*
