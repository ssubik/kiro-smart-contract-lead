# Security review checklist
- [ ] Scope and commit pinned; assumptions and dependencies recorded.
- [ ] Assets, balances, share/debt accounting and rounding policies documented.
- [ ] Roles, initialization, admin changes and upgrade permissions reviewed.
- [ ] External calls, callbacks, token behavior and reentrancy reviewed.
- [ ] Oracles, freshness, decimals, liquidation and bad-debt handling reviewed.
- [ ] Zero, maximum, tiny amounts and unexpected call sequences tested.
- [ ] Invariants exercised with multiple actors and non-vacuous actions.
- [ ] Static findings triaged; confirmed issues have regression tests.
- [ ] Residual risk, operational monitoring and independent review documented.
