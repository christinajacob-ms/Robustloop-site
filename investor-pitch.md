# RobustLoop — Funding & Support Brief

**Timing-fault analysis for sensor-driven software**  
Christina Jacob · Solo founder · December 2026

## The problem

Sensor-driven systems depend on data arriving at the right time. A delayed or missing message does not have a fixed effect: its impact depends on when it occurs, the operating scenario, and the software processing it.

RobustLoop addresses a specific engineering problem: **when does a delayed or missing sensor message begin to change a specific program's output, and how large does that effect become?** The answer depends on the timing and placement of the fault, the operating scenario and the software processing the data.

## The product

RobustLoop is a specialised timing-fault analysis tool designed to work within robotics development and testing workflows.

It controls timing and message order, introduces defined lost or late sensor messages, runs an unchanged compiled program, and compares its outputs with a baseline. The aim is to measure the onset and severity of timing-related output changes.

Its defined focus is the relationship between sensor-message timing and software output: controlled fault injection, repeatable execution and measurement of output impact.

## Why now / workflow fit

RobustLoop is designed to complement the tools robotics teams use to generate scenarios, collect sensor data and test software. Its analysis can use controlled replay today; importing data from external simulation platforms and real robot logs is a development goal that will be validated with partners.

## Evidence to date

The current technical demonstration uses one compiled, unchanged ROS 2 `robot_localization` program with simulated IMU data and controlled timing faults.

- **55 of 60** pairs of repeated runs produced identical output values.
- **3.7°** heading error was measured in one scenario after a gap before a turn.
- **9 of 10** estimated harm thresholds matched measured onset in new scenarios.

These are early results from a limited setup. They do not establish performance across different robots, programs or real-world sensor logs.

## Initial customer hypothesis

The initial customer focus is robotics software and autonomy teams that need to quantify how delayed or missing sensor messages affect a particular software component, especially in scenarios where timing changes the system's behaviour.

The first commercial step is a scoped technical pilot using a partner's program, sensor data or simulation output. Willingness to pay and repeatability across teams remain to be validated.

## Product development plan — 18 months

1. **Months 1–6 — Generalise the analysis engine.** Add a second message-processing model, broaden program and configuration coverage, test multiple-gap scenarios, and define a portable input/output workflow.
2. **Months 7–12 — Validate with real data.** Work with at least one robotics partner, analyse real sensor logs, and test one practical workflow for bringing data or outputs from existing simulation and testing tools into RobustLoop.
3. **Months 13–18 — Validate product value.** Demonstrate a repeatable workflow with partner teams, combine measured impact with observed fault frequency where data permits, and test pilot use and willingness to pay.

The plan depends on access to partner software, sensor logs and engineering time. Partner validation and external workflow integrations are planned milestones.

## Funding plan

**Indicative target: €170,000 in grant funding and other non-dilutive support over 18 months.**

RobustLoop is seeking support from grant providers, foundations, public innovation programmes, awards and other mission-aligned funders. This is not a request for equity investment. No company shares or ownership stake are being offered.

| Planned use | Amount |
|---|---:|
| Founder costs | €60,000 |
| External technical support | €32,000 |
| Test infrastructure | €14,000 |
| Pilot integration | €12,000 |
| Legal and administration | €10,000 |
| Cloud and software | €5,000 |
| Travel and customer validation | €7,000 |
| Grant applications and administration | €3,000 |
| Contingency | €10,000 |
| Liquidity reserve | €17,000 |
| **Total** | **€170,000** |

This is a provisional funding budget, not a confirmed financing requirement or company valuation. The incorporation country is undecided; founder costs and payroll assumptions must be checked against the selected jurisdiction. The funding strategy is non-dilutive: grants and support funding, not investment in exchange for shares.

## Key milestones

- **Month 6:** Second processing model evaluated; multiple-gap scenarios tested; reproducible analysis workflow documented.
- **Month 12:** At least one partner validation completed or a clearly documented reason for delay; real sensor data analysed; external-tool data path tested.
- **Month 18:** Repeatable partner workflow demonstrated; impact and occurrence data combined where available; pilot economics and willingness to pay assessed.

## Founder

Christina Jacob is a Mathematics and Physics student at the University of Bonn and the solo founder of RobustLoop. The project has been developed independently to its current technical demonstration stage.

**Contact:** christina.jacob.ms@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/christina-jacob-71a3b2425

---
*This brief distinguishes demonstrated capabilities from development goals. It is an early-stage project summary, not an offer to sell securities or a guarantee of future performance.*
