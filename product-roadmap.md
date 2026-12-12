# RobustLoop — Product and Validation Roadmap

**Staged development plan · December 2026**  
**Product focus:** Investigate whether the effects of delayed and missing sensor messages on a specific robotics program can be measured reliably, and establish the limits of that method before expanding its use.

## The central question

> Can RobustLoop reliably determine when a timing fault begins to change a program's output, how the effect develops, and under which conditions that measurement is valid?

This is the central technical claim to test. It is not yet established across programs or real-world systems.

## Current baseline — December 2026

### Implemented in one test setup

- One compiled, unchanged ROS 2 `robot_localization` program.
- Simulated IMU data.
- Controlled clock and message order.
- Lost and late messages, including single gaps across turns, ramps and slaloms.
- Baseline comparison and calculation of output differences.
- Exploratory harm-threshold estimation.

### Preliminary observations

- 55 of 60 repeated-run pairs produced identical output values; five pairs differed and require investigation.
- A 3.7° heading error was observed in one simulated scenario.
- Threshold estimates have been explored on a limited set of scenarios, but their acceptance criteria, tolerance and independent validity have not yet been established.

### Not yet demonstrated

- A validated, general method for defining harmful output changes.
- Reliable threshold estimation on held-out scenarios under pre-defined acceptance criteria.
- Explained repeatability across the full test matrix.
- Transfer across different programs, processing models and robot types.
- Analysis of real-log occurrence frequency.
- Combined severity and occurrence risk ranking.
- Validated integrations with external simulation or testing platforms.
- Practical value or willingness to pay established with partner teams.

## Phase 1 — Validate the measurement method

**Objective:** Establish whether the central measurements are valid and repeatable in the initial program.

Work:
- Define output metrics, baseline conditions and harm criteria before running the validation set.
- Investigate the five differing repeated-run pairs.
- Record program hash, configuration, input data, injected fault, clock and message order for each run.
- Separate scenarios used to develop the method from held-out scenarios used to test it.
- Compare estimated harm thresholds with measured onset using a pre-defined tolerance.
- Measure false detections, missed detections, estimation error and coverage where applicable.
- Include negative and ambiguous cases; document where the method fails.
- Obtain independent technical review of the protocol and results.

Exit evidence:
- A written protocol with operational definitions and acceptance criteria.
- A complete, traceable test matrix.
- Explained repeatability differences or a quantified residual variability range.
- Held-out threshold results reported with the agreed tolerance.
- A limitations report and an independent review.

**Gate:** Do not present threshold estimation as validated unless the pre-defined criteria are met. If they are not met, revise the method and repeat the validation rather than expanding claims.

## Phase 2 — Test robustness and transfer

**Objective:** Determine whether the validated approach works beyond the initial processing model and narrow scenario set.

Work:
- Add an arrival-driven message-processing mode, such as a filter that processes messages as they arrive.
- Evaluate another program or processing model.
- Expand program settings, input conditions and scenario coverage.
- Test multiple-gap patterns.
- Strengthen deterministic replay and execution provenance.
- Define a portable input/output format only against a demonstrated workflow need.

Exit evidence:
- Results across the expanded test matrix.
- Repeatability and threshold performance reported separately for each model and scenario class.
- Known unsupported execution models and limitations documented.
- A clear account of which parts transfer and which remain program-specific.

**Gate:** Do not claim generalisation from a second model alone. State the tested scope and remaining limits.

## Phase 3 — Establish real-world relevance

**Objective:** Determine whether the validated measurement method addresses a real engineering need.

Work:
- Consult robotics engineers about current timing-fault investigation and testing workflows.
- Agree a scoped use case before requesting sensitive or extensive data.
- Where appropriate, obtain permission to analyse real sensor logs and associated program outputs.
- Compare observed timing patterns with controlled fault-injection scenarios.
- Evaluate whether the results change a test, debugging or engineering decision.
- Assess integration effort and pilot use.
- Test willingness to pay only after a concrete workflow has been demonstrated.

Exit evidence:
- A documented use case and partner feedback.
- Real-data findings with data coverage and limitations stated.
- A repeatable workflow demonstrated in the agreed scope.
- Evidence of practical value, or a clear decision to change the use case.

Real logs and partner participation are not substitutes for validating the method. They are later stages that test external relevance and practical fit.

## Architecture and evidence principles

1. **Measure before predicting.** Keep measured output differences separate from estimated thresholds.
2. **Define harm before testing.** Avoid selecting thresholds after inspecting the validation results.
3. **Separate development and validation data.** Use held-out scenarios for performance claims.
4. **Preserve provenance.** Record program version, configuration, input, injected fault, baseline and output comparison.
5. **Report uncertainty.** Include run variability, coverage, errors and failure cases.
6. **Keep scope explicit.** A result for one ROS 2 package is not evidence for every robotics program.
7. **Validate before integrating.** Do not treat real logs, partner data or external-platform integration as proof of the central method.

## Main risks and responses

| Risk | Response |
|---|---|
| The threshold definition does not correspond to meaningful harm | Define output metrics and acceptance criteria with independent technical review before validation. |
| Run-to-run differences undermine comparisons | Investigate the five differing pairs, strengthen provenance and quantify residual variation. |
| Threshold estimates fail on held-out scenarios | Report the failure, revise the method and retest; do not make predictive claims prematurely. |
| Results do not transfer to another program | State program-specific limits and identify which assumptions depend on the processing model. |
| Real sensor logs are difficult to obtain | Treat partner access as a later dependency; do not use lack of logs to imply real-world validation. |
| Teams already cover adjacent evaluation needs | Test the exact workflow gap with engineers before investing in integrations or commercial claims. |

## Funding alignment

The current funding strategy is to seek grants and other non-dilutive support for the staged validation programme. Detailed budget assumptions and milestone costs are maintained in the private funding brief and tailored to individual programmes.

The incorporation country is undecided. Founder-cost and payroll assumptions require jurisdiction-specific review. No company shares are being offered under the current funding strategy.

---
*This roadmap is a proposed sequence of tests and decision gates. Milestones are targets, not claims that the method will necessarily pass validation.*
