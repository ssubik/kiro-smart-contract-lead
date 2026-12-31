# Week 1: Security foundations

Focus: EVM calls, storage and authorization

Primary resource: https://updraft.devcyfrin.com/



## Session 1 — Threat modeling

**Practice:** Map assets, roles, trust boundaries and attacker capabilities for a toy vault.

**Done when:** A threat model with at least 8 threats and mitigations.

**Evidence path:** `work/week-01/session-01/`



## Session 2 — EVM calls and reentrancy

**Practice:** Study call/delegatecall and checks-effects-interactions; reproduce a toy local reentrancy bug and fix it.

**Done when:** Regression test and documented assumptions.

**Evidence path:** `work/week-01/session-02/`



## Session 3 — Authorization

**Practice:** Review role administration, initialization and privileged calls in a toy contract.

**Done when:** Permission matrix and unauthorized-call tests.

**Evidence path:** `work/week-01/session-03/`



## Session 4 — Signatures

**Practice:** Implement a toy signed authorization with nonce, expiry and domain separation.

**Done when:** Replay and wrong-domain rejection tests.

**Evidence path:** `work/week-01/session-04/`



## Session 5 — Storage and upgrades

**Practice:** Compare storage layouts and test initializer and upgrade permissions on a toy proxy.

**Done when:** Upgrade checklist and storage-preservation tests.

**Evidence path:** `work/week-01/session-05/`



## Session 6 — Review

**Practice:** Review your own week-one contracts without looking at notes first.

**Done when:** Five findings or justified negative results; updated checklist.

**Evidence path:** `work/week-01/session-06/`



## Weekly review

- What assumptions failed?

- Which properties did you actually verify?

- What would you change in your next protocol?

- What remains uncertain?
