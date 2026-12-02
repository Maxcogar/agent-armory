---
id: EDT-0002
title: CORRECTION_FAILED_TEXT is read in its temporal dead zone, so gate escalation throws
state: corrected
severity: critical
component: workflows/expert-lifecycle.js gate escalation
found_in_version: 0.4.1
found_by: run wf_edb6f323-e2c against Maxcogar/NOVA, 2026-08-27, plugin 0.4.1; independently reproduced in skill eval iteration-1, 2026-08-28 (workspace outside the repo)
fixed_in: 0.5.0
---

# EDT-0002 — CORRECTION_FAILED_TEXT is read in its temporal dead zone, so gate escalation throws

## What happens

`const CORRECTION_FAILED_TEXT` is declared at `expert-lifecycle.js:1046`. The hoisted
`gateEscalation()` (`:1055`) reads it at `:1058`. The main flow calls `gateEscalation()` at
`:716` — 330 lines before the declaration is evaluated — so the read hits the temporal dead
zone and throws `ReferenceError: Cannot access 'CORRECTION_FAILED_TEXT' before initialization`.

The throw happens before the diagnostician is dispatched, so a failed run produces no root
cause at all.

## Impact

Every `CORRECTION_FAILED` verdict and every `NON_CONVERGENCE` from all three document gates
routes through `gateEscalation()`. The lifecycle therefore completes only when an artifact
passes review cleanly; any correction failure crashes the run instead of escalating it.

## Evidence

- `workflows/expert-lifecycle.js:1046` — declaration site
- `workflows/expert-lifecycle.js:1055-1058` — hoisted function, guarded by `gate.verdict === 'CORRECTION_FAILED'`
- `workflows/expert-lifecycle.js:716` — `await gateEscalation(gate, 'Spec', 'spec', specPath, ledger)` in the main flow
- Mechanism reproduced by execution: a hoisted function reading a later top-level `const` throws `ReferenceError` under Node

## Found twice, independently

Diagnosed by the plugin's own diagnostician during a live NOVA run, and rediscovered from a
different angle by a baseline eval agent a day later. The diagnostic machinery found this
correctly in the field.

## Fix status

Fix: `CORRECTION_FAILED_TEXT` moved above the main flow, so it is initialized before the first `gateEscalation()` call rather than read in its temporal dead zone.

It is implemented on branch `claude/edt-usage-skill-0.5.0` and pinned by `T-34`, whose
checks were verified to FAIL against the pre-fix source (5 red, no crash) and pass against
the fixed one. The entry stayed open until the fix was verified against the deployed copy, as
`skills/expert-defect-correction/` requires, because two defects in this plugin previously
looked fixed under a full review loop and were not.

## Verification against the deployed copy

2026-12-02: 0.5.0 installed from the `claude-armory` marketplace (`claude plugin install
expert-dev-tools@claude-armory`, cache `~/.claude/plugins/cache/claude-armory/expert-dev-tools/0.5.0/`,
commit 1e1d0fe; `scripts/preflight-deployment.mjs` verdict CURRENT). The installed
`workflows/expert-lifecycle.js` was executed whole under Node with the Workflow runtime
primitives (`args`, `agent`, `phase`, `parallel`, `budget`) stubbed and every dispatch recorded.
A forced `CORRECTION_FAILED` at the spec gate (round 1, `sweep_underreported`) and at the architecture gate (round 2, `fix_site_regression`) returns a `non_convergence` owner gate carrying the diagnostician's diagnosis. The same run against the 0.4.1 file throws `ReferenceError: Cannot access 'CORRECTION_FAILED_TEXT' before initialization` before the diagnostician is dispatched.

Scope of this verification: the orchestration code is the installed file; the dispatched agents
were stubs, and the run was on Linux, not through `/expert` with real subagents.
