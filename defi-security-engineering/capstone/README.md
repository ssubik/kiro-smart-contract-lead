# Mini lending protocol — build during week 4
Use a local Foundry project (`forge init` in a separate working folder or within this directory after moving this README). Implement a deliberately small, single-market collateralized lending prototype. No mainnet deployment.

## Required scope
Deposit/withdraw liquidity; supply/withdraw collateral; borrow/repay; liquidation; explicit bad-debt handling. Use mock tokens and a mock oracle. Specify rounding, interest policy (zero interest is acceptable if explicitly scoped), liquidity restrictions and privileged roles.

## Candidate properties
- Cash plus recoverable receivables reconciles with the specified accounting model, with losses explicitly recognized.
- Borrow and collateral withdrawal cannot violate configured collateral requirements at execution under valid oracle assumptions.
- Repayment cannot reduce debt below zero or misallocate funds.
- Liquidation respects collateral bounds and its documented bonus/rounding policy.
- Unprivileged actors cannot modify risk parameters.
- A price shock can legitimately create undercollateralization: do not assert universal solvency.

## Completion evidence
Specification, threat model, code, unit/fuzz/stateful tests, action coverage, mutation check, static-analysis triage, known limitations, and an independent-review plan. Formal verification of one limited property is a stretch goal. No implementation is supplied: building it is part of the curriculum.
