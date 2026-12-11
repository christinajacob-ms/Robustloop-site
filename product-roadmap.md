# RobustLoop — Product Roadmap

**18-month development plan · December 2026**  
**Product focus:** Measure how delayed and missing sensor messages affect the outputs of a specific robotics program, and make the timing-dependent impact measurable.

## Product boundary

RobustLoop is built around one defined engineering question:

> At what point does a delayed or missing sensor message begin to change the output of this specific program, and how does the effect develop?

Existing simulators, data-generation tools, CI systems and robot logs provide the scenarios and data for analysis. A portable connection to these workflows is a planned product capability and will be validated with robotics partners.

## Current baseline — December 2026

Demonstrated:
- One compiled, unchanged ROS 2 `robot_localization` program.
- Simulated IMU data.
- Controlled clock and message order.
- Lost and late messages, including single gaps across turns, ramps and slaloms.
- Output comparison against a baseline and harm-threshold estimation.
- 55/60 repeated-run pairs with identical output values.
- 9/10 estimated harm thresholds matching measured onset in new scenarios.

Not yet demonstrated:
- Real-log occurrence-frequency analysis.
- Combined severity × occurrence risk ranking.
- Validated integrations with Zeromatter or other external platforms.
- Broad validation across programs, robot types and real operating data.
- Multiple-gap patterns at product scale.

## Phase 1 — Generalise the engine (Months 1–6)

**Objective:** Prove that the method is not tied to one processing model or one narrow scenario.

Work:
- Add a second message-processing mode, such as a filter that processes messages as they arrive.
- Expand supported program and configuration coverage.
- Test multiple gaps and broader timing-fault patterns.
- Strengthen deterministic replay, baseline comparison and run provenance.
- Define a portable input/output format for running timing-fault analysis within existing robotics workflows.

Exit evidence:
- A second program or processing model evaluated.
- Repeatability documented across the expanded test matrix.
- Multiple-gap behaviour measured and limitations recorded.
- Input/output contract documented and exercised on a representative dataset.

## Phase 2 — Validate with real data (Months 7–12)

**Objective:** Establish whether the analysis is useful on real sensor streams and fits an existing engineering workflow.

Work:
- Secure access to at least one robotics team's program and real sensor logs.
- Analyse observed timing faults and their occurrence frequency.
- Compare controlled fault-injection results with patterns found in the logs.
- Validate one practical path for importing data or outputs from an existing simulation or test environment.
- Record data handling, reproducibility and integration requirements.

Exit evidence:
- At least one partner dataset analysed, subject to permissions.
- Findings reviewed with the partner's engineers.
- A repeatable import-and-analysis workflow demonstrated.
- Gaps between simulated and observed timing behaviour documented.

Dependency: partner access to software, data and engineering feedback. No partner commitment is currently confirmed.

## Phase 3 — Validate product value (Months 13–18)

**Objective:** Determine whether teams will use and pay for this as a repeatable analysis step.

Work:
- Combine measured output impact with observed fault frequency where data quality permits.
- Produce transparent rankings that show severity, occurrence evidence and confidence separately.
- Refine workflow integration based on partner feedback.
- Run a scoped pilot and test willingness to pay.
- Refine the product scope around the timing-fault analysis workflow that partner teams demonstrate they need.

Exit evidence:
- Repeatable analysis with partner teams.
- A documented prioritisation method with explicit uncertainty.
- At least one completed pilot or a clear evidence-based decision to change the customer segment or workflow.
- Initial commercial model and next-stage financing needs assessed.

## Architecture principles

1. **Complement, don't replace.** Reuse existing simulators, sensor logs and CI systems where possible.
2. **Analyse the program, not just the scenario.** Fault impact is measured against the actual software output.
3. **Keep the evidence traceable.** Record program version, configuration, input data, injected fault, baseline and output comparison.
4. **Separate measurement from estimation.** Label measured results and predicted thresholds distinctly.
5. **Do not hide uncertainty.** Report confidence, coverage and known limitations.
6. **Build integrations only against validated demand.** Avoid building a platform connector before a partner workflow requires it.

## Main risks and responses

| Risk | Response |
|---|---|
| Results do not generalise beyond the first ROS 2 package | Add a second processing model early; make cross-program validation a gate. |
| Real sensor logs are difficult to obtain | Start partner conversations early; use synthetic and public datasets only as interim engineering inputs, not as proof of real-world occurrence. |
| External simulation tools already cover adjacent evaluation needs | Keep the product boundary narrow and test whether timing-impact measurement adds distinct value. |
| Deterministic replay does not represent every live message-processing system | Add an arrival-driven processing mode and document which execution models are supported. |
| Frequency estimates are biased by limited logs | Report data coverage and uncertainty; do not present severity-only results as complete risk rankings. |

## Funding alignment

The roadmap is aligned with an indicative €170,000 target in grant funding and other non-dilutive support over 18 months. The funding plan is intended for grant providers, foundations, public innovation programmes and other supporters; it does not involve offering company shares. The budget is provisional and depends on incorporation jurisdiction, partner access and the actual cost of external engineering support. It is not a commitment that all milestones can be completed irrespective of those dependencies.
