# RobustLoop — Funding & Support Brief

**Timing-fault measurement for robotics software**  
Christina Jacob · Solo founder · December 2026

## The engineering question

A delayed or missing sensor message can have different effects depending on when it occurs, what the robot is doing and how the software processes the data.

RobustLoop is investigating whether these effects can be measured systematically for a specific robotics program:

**Can we reliably determine when a timing fault begins to change a program's output, how that effect develops, and under which conditions the result can be trusted?**

This is a technical question, not yet a validated product claim.

## What has been implemented

The current setup provides an initial technical foundation:

- One compiled, unchanged ROS 2 `robot_localization` program.
- Simulated IMU data.
- Controlled clock and message order.
- Lost and late message scenarios, including single gaps across turns, ramps and slaloms.
- Baseline comparison and calculation of output differences.
- Exploratory methods for estimating harm thresholds.

This demonstrates that controlled timing faults can be introduced and program outputs compared in the selected setup. It does not yet establish that the method's harm thresholds are valid, accurate or transferable to other programs and real operating data.

## Preliminary observations and open questions

- **55 of 60** pairs of repeated runs produced identical output values. Five pairs differed. The causes of those differences have not yet been fully established; repeatability remains an open validation question.
- **3.7°** heading error was observed in one simulated IMU scenario. This is a result from one program and one controlled setup, not a general performance figure.
- Exploratory threshold estimates have been compared with measured onset in a small set of scenarios. The acceptance criteria, tolerance and independent validation protocol need to be defined before any predictive-performance claim is justified. The previous 9/10 observation is therefore not presented as a validated accuracy result.

## The central technical risk

The key uncertainty is whether RobustLoop can distinguish meaningful output changes from ordinary run-to-run variation and define a harm threshold that is operationally meaningful rather than selected after seeing the results.

The next stage must address this directly:

1. Define output metrics and harm criteria before running validation tests.
2. Investigate the five differing repeated-run pairs and establish the sources of variation.
3. Separate calibration scenarios from held-out test scenarios.
4. Compare estimated thresholds with measured results using a pre-defined tolerance.
5. Repeat tests across relevant input conditions and document failure cases.
6. Obtain independent technical review of the protocol and results.

A negative or mixed result is also informative: it will show which assumptions need to change and where the method cannot yet be used reliably.

## Development stages

### Stage 1 — Establish measurement validity

- Define output metrics, baseline conditions and harm thresholds in advance.
- Investigate run-to-run differences and strengthen execution provenance.
- Evaluate threshold estimation against held-out scenarios.
- Report error, coverage, false detections and uncertainty where applicable.
- Document limitations and obtain independent technical review.

**Exit evidence:** a documented validation protocol, complete test results, explained repeatability limitations and a clear statement of which claims are supported.

### Stage 2 — Test robustness and transfer

- Evaluate the method with another processing model, including an arrival-driven message-processing mode.
- Expand scenarios, program settings and fault patterns.
- Test multiple-gap cases.
- Determine which parts of the method transfer and which require program-specific assumptions.

**Exit evidence:** measured results across the expanded test matrix, with failures and limitations reported rather than hidden.

### Stage 3 — Establish real-world relevance

Only after the central measurement method passes defined validation checks:

- Work with robotics engineers to select a relevant use case.
- Assess access to real sensor data and program outputs.
- Compare controlled test patterns with observed timing behaviour.
- Determine whether the measurements improve an actual engineering decision.
- Evaluate pilot workflow and willingness to pay.

Real sensor logs are not treated as proof that the method works. They are a later validation environment and a way to test practical relevance.

## Why external input matters

At this stage, the most useful external contribution is technical scrutiny: challenging the definition of harm, reviewing the repeatability protocol, checking the threshold evaluation and identifying relevant failure cases. Access to partner data may follow once the measurement method and data requirements are sufficiently defined.

No robotics partner commitment is currently confirmed. The project is seeking conversations with engineers and potential validation partners, not presenting partner validation as already secured.

## Funding approach

RobustLoop is seeking grant funding and other non-dilutive support for a staged technical validation programme. The detailed budget, assumptions and proposed milestones are shared directly with relevant funding organisations.

The funding is intended to establish the validity and limits of the core measurement method before broader product development and commercial claims. The amount and scope will be matched to the funding programme, eligible costs and evidence required at each milestone.

No equity investment or company shares are being offered under the current funding strategy. The incorporation country remains undecided, so founder-cost and payroll assumptions require jurisdiction-specific review.

## Founder

Christina Jacob is a Mathematics and Physics student at the University of Bonn and the solo founder of RobustLoop. The project has been developed independently to its current initial technical implementation stage.

**Contact:** christina.jacob.ms@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/christina-jacob-71a3b2425

---
*This brief distinguishes implemented components, preliminary observations, open technical questions and proposed work. It does not claim that RobustLoop is already a validated measurement or risk-prioritisation product.*
