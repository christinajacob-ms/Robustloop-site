# RobustLoop — Product and Validation Roadmap

**Staged development plan · December 2026**

## Product focus

RobustLoop investigates how defined faults in sensor streams are measured and recognised by robotics software. It connects three separate things:

1. **Injection:** the fault configured for a test.
2. **Measurement:** the resulting characteristics of the sensor stream.
3. **Consumer classification:** whether a specific software consumer sets its corresponding fault-type flag.

The current reference consumer is the ROS 2 implementation `RobustImuIntegrator`. Its classifications are specific to its implemented criteria. They are not universal measures of robot danger, damage or safety.

## Current baseline

### Implemented

- Controlled injection of defined faults into synthetic sensor streams.
- Measurement of stream parameters, including interval spread, packet loss, latency excursions, timestamp jumps, clock drift and outlier behaviour.
- Parameter-specific absolute floors and a 25% relative tolerance for confirming stream parameters.
- Clean-stream null uncertainty estimates and a repeated-copy gate based on K=20 copies.
- A reference consumer with explicit criteria for six fault types: `jitter`, `packet_loss`, `latency_excursion`, `stale_timestamp`, `clock_drift` and `outlier_burst`.
- Phase-shifted repeats to distinguish Deterministic outcomes from Timing outcomes.
- An eight-case synthetic held-out split protected from prompt probing, arm-menu probing and replay.

### Exact held-out coverage

The eight cases include:
- `freeze` (Arm)
- `none` (Arm)
- `ambiguous` (Arm; `present_faults` empty)
- `packet_loss` (sqlite3; rate 0.05, burst 4, transport jitter 0)
- `outlier_burst` (csv; 4 samples, 30 σ, transport jitter 0)
- `none` (Strom; csv)
- `ambiguous` (Strom; csv; `present_faults` empty)
- `jitter` (mcap; 2.0 ms, transport jitter 0.5 ms)

Only three of the six consumer fault types appear in the held-out set: `packet_loss`, `outlier_burst` and `jitter`. The set does not include `latency_excursion`, `stale_timestamp`, `clock_drift` or `overload`. **latency_excursion is absent from the held-out set today.**

The held-out set is a limited independent check. It does not validate all six fault types or establish transfer to other consumers, real robot data or safety outcomes.

### Important interpretation rules

- The reference consumer requires at least eight messages.
- Its `Harm` flag is an operational flag emitted by the reference consumer. A stream fault is recorded only when the consumer sets the corresponding flag on the freshly generated clean stream.
- If the consumer does not set the flag, the result means only that the reference consumer did not flag that fault type under its own criteria.
- Orientation angle is measured alongside the stream analysis. The stored regression bound is `max(measured error × 3, 10⁻⁴ rad)`; orientation error does not trigger recording.
- No general onset time is stored as a detector parameter. An injection `onset_fraction` is a placement setting, not a measured onset. Timestamp jumps are measured by jump height. Latency-excursion run logic is used internally, but onset, period and channel are not reported detector parameters.
- The 25% relative tolerance applies to stream parameter confirmation. It is not a general prediction-accuracy claim. The consumer's fault criteria and the orientation regression bound are separate thresholds.

## Phase 1 — Validate stream measurement and consumer classification

**Objective:** establish how consistently configured injection parameters correspond to measured stream parameters, and how the reference consumer classifies independent cases.

Work:
- Expand held-out cases to cover `latency_excursion`, `stale_timestamp` and `clock_drift`.
- Keep overload separate unless and until an explicit consumer criterion and test definition are implemented.
- Report configured-to-measured agreement separately for each parameter, including the relevant absolute floor, relative tolerance and uncertainty.
- Report reference-consumer flags separately from stream-parameter agreement.
- Examine phase-shifted repeats and distinguish deterministic outcomes from timing-dependent outcomes.
- Include ambiguous and negative cases, and document unexpected flags and absent flags.
- Preserve input, configuration, seed, injection parameters, send/receive ordering and consumer version for each test.
- Obtain independent technical review.

**Exit evidence:**
- A traceable test matrix and documented measurement protocol.
- Per-parameter measurement results.
- Per-fault consumer classification results on expanded held-out cases.
- Repeatability and phase-sensitivity results.
- A limitations report and independent technical review.

**Gate:** do not claim that a fault type is validated unless it has been tested on appropriate independent cases and its results are reported separately.

## Phase 2 — Test transfer across consumers and processing models

**Objective:** determine which parts of the method remain consistent across different robotics software.

Work:
- Add another robotics software consumer and processing model.
- Separate stream-level measurement behaviour from consumer-specific detection logic.
- Test additional sensor sources and formats where they answer a defined validation question.
- Document assumptions that depend on message ordering, timestamps, consumer implementation or processing model.

**Exit evidence:**
- Results for each tested consumer and model.
- A clear account of what transfers and what remains consumer-specific.
- Known unsupported cases and execution models.

**Gate:** do not generalise from one additional consumer to robotics software as a whole.

## Phase 3 — Establish practical relevance

**Objective:** determine whether the validated analysis addresses a concrete engineering workflow.

Work:
- Consult robotics engineers about timing-fault investigation, testing and debugging.
- Agree a scoped use case before requesting real sensor logs or extensive data access.
- Compare controlled cases with real sensor streams where appropriate.
- Evaluate whether the analysis changes a test, debugging or engineering decision.
- Assess integration effort and pilot use only after the workflow is understood.

**Exit evidence:**
- A documented use case and feedback from relevant engineers.
- Real-data findings with coverage and limitations stated.
- Evidence of practical value, or a decision to revise the use case.

## Architecture and evidence principles

1. **Keep the three layers separate.** Injection settings, measured stream parameters and consumer flags are different evidence.
2. **Keep classifications consumer-specific.** A missing flag is not proof that a fault is harmless to a robot or another program.
3. **Use parameter-specific tolerances.** The 25% relative tolerance and absolute floors apply to stream parameter confirmation, not general predictive accuracy.
4. **Report the actual held-out scope.** The current set has eight synthetic cases and only three of the six consumer fault types.
5. **Do not infer onset from injection placement.** An injector placement parameter is not a measured detector output.
6. **Preserve provenance.** Record the input, configuration, seed, fault settings, message ordering and consumer version.
7. **Validate before transferring.** Results from one reference consumer do not establish generalisation to other programs or real robots.

## Main risks and responses

| Risk | Response |
|---|---|
| Configured and measured stream parameters disagree | Report per-parameter error, uncertainty and tolerance failures; investigate rather than hiding them. |
| Held-out coverage is too narrow | Add independent cases for fault types absent from the current split. |
| Consumer flags are mistaken for universal harm | Describe them as flags from the named reference consumer under its implemented criteria. |
| Results vary with phase or repeat | Report Deterministic and Timing outcomes separately and test the phase sensitivity. |
| Results do not transfer to another consumer | State the tested scope and identify consumer-specific assumptions. |
| Practical relevance remains unproven | Define a concrete workflow with robotics engineers before claiming value or requesting extensive real data. |

## Funding alignment

The current funding strategy is to seek grants and other non-dilutive support for the staged validation programme. Detailed budget assumptions and milestone costs are maintained in the private funding brief and tailored to individual programmes.

The incorporation country is undecided. Founder-cost and payroll assumptions require jurisdiction-specific review. No company shares are being offered under the current funding strategy.

---
*This roadmap describes implemented components, current evidence limits and proposed validation gates. Milestones are targets, not claims that the method has passed them.*
