# Week 4: Capstone: secure lending

Focus: Specification-first protocol engineering

Primary resource: https://secure-contracts.com/



## Session 1 — Specification

**Practice:** Freeze scope for a single-asset collateralized lending prototype; exclude governance and upgradeability unless justified.

**Done when:** Architecture, assumptions, state transitions and invariants.

**Evidence path:** `work/week-04/session-01/`



## Session 2 — Implementation I

**Practice:** Implement deposit and withdrawal with explicit accounting and authorization.

**Done when:** Unit tests and documented rounding policy.

**Evidence path:** `work/week-04/session-02/`



## Session 3 — Implementation II

**Practice:** Implement collateral, borrow and repay; test debt and cash accounting.

**Done when:** Unit and boundary tests.

**Evidence path:** `work/week-04/session-03/`



## Session 4 — Implementation III

**Practice:** Implement liquidation and explicit bad-debt handling.

**Done when:** Scenario tests for price shocks and illiquidity.

**Evidence path:** `work/week-04/session-04/`



## Session 5 — Verification

**Practice:** Run fuzz and stateful tests, static analysis and a limited symbolic/formal exercise if time allows.

**Done when:** Reproducible commands, results and limitations.

**Evidence path:** `work/week-04/session-05/`



## Session 6 — Release review

**Practice:** Review the protocol against specification, document known risks and produce a release checklist.

**Done when:** Month-one portfolio report; not a production readiness claim.

**Evidence path:** `work/week-04/session-06/`



## Weekly review

- What assumptions failed?

- Which properties did you actually verify?

- What would you change in your next protocol?

- What remains uncertain?
