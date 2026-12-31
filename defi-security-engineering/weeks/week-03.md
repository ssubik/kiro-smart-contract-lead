# Week 3: Security verification

Focus: Foundry, Slither and property testing

Primary resource: https://getfoundry.sh/



## Session 1 — Property design

**Practice:** Turn week-two assumptions into explicit pre/postconditions and invariants.

**Done when:** At least ten candidate properties with scope.

**Evidence path:** `work/week-03/session-01/`



## Session 2 — Fuzzing

**Practice:** Fuzz rounding, amounts, timestamps and invalid inputs.

**Done when:** Boundary cases and regression tests.

**Evidence path:** `work/week-03/session-02/`



## Session 3 — Stateful handlers

**Practice:** Create handlers with multiple actors and bounded actions.

**Done when:** Stateful invariant harness with action counters.

**Evidence path:** `work/week-03/session-03/`



## Session 4 — Ghost accounting

**Practice:** Track independent expected balances and debt; compare model and implementation.

**Done when:** Accounting invariant and evidence of non-vacuous execution.

**Evidence path:** `work/week-03/session-04/`



## Session 5 — Static analysis

**Practice:** Run Slither on toy contracts; triage findings and explain false positives.

**Done when:** Triage report with tool versions.

**Evidence path:** `work/week-03/session-05/`



## Session 6 — Differential testing

**Practice:** Compare implementation against a simpler reference model and introduce a deliberate mutation.

**Done when:** Differential tests that detect the mutation.

**Evidence path:** `work/week-03/session-06/`



## Weekly review

- What assumptions failed?

- Which properties did you actually verify?

- What would you change in your next protocol?

- What remains uncertain?
