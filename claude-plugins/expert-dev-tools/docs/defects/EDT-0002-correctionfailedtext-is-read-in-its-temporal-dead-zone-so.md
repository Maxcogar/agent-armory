---
id: EDT-0002
title: CORRECTION_FAILED_TEXT is read in its temporal dead zone, so gate escalation throws
state: open
severity: critical
component: workflows/expert-lifecycle.js gate escalation
found_in_version: 0.4.1
found_by: run wf_edb6f323-e2c against Maxcogar/NOVA, 2026-08-27, plugin 0.4.1; independently reproduced in skill eval iteration-1, 2026-08-28 (workspace outside the repo)
fixed_in: null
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

Every `CORRECTION_FAILED` verdict from all three document gates routes through
`gateEscalation()` and reads the constant, so any correction failure crashes the run instead
of escalating it.

Correction (2026-12-02): this section originally said every `NON_CONVERGENCE` crashed too.
It did not. `gateEscalation()` reads the constant only on the `CORRECTION_FAILED` branch;
the `NON_CONVERGENCE` branch does not touch it, and a five-round non-convergence on 0.4.1
escalates normally when executed. The comment above the declaration repeated the same
overstatement and is corrected in 0.5.1.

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

**0.5.0 (named instance).** `CORRECTION_FAILED_TEXT` moved above the main flow, so it is
initialized before the first `gateEscalation()` call. Pinned by `T-34`. Verified from the
installed 0.5.0 cache on 2026-12-02: a forced correction failure at the spec and
architecture gates escalates with a diagnosis instead of throwing.

**0.5.0 left a twin of the same class live.** An independent check on 2026-12-02 found it,
and it was then reproduced by execution from the installed 0.5.0 cache:
`const needsActivationRedispatch` was declared at `expert-lifecycle.js:1205`, below the main
flow's final `return` at `:1062`, and read by the implement phase at `:824` and `:861`.
Every implement return therefore threw
`ReferenceError: Cannot access 'needsActivationRedispatch' before initialization`, so no
0.5.0 run can complete the implement phase. It was present in 0.4.1 as well (declared at
`:1174`, read at `:787` and `:824`), behind the named instance. T-34 pinned one name, so it
could not see the second.

**Class sweep (0.5.1).**

- Pattern: a top-level `const`/`let`/`class` binding read, by the main flow directly or by a
  hoisted function or top-level arrow the flow calls (followed transitively), at a source
  line before its declaration. The workflow is one script body run top to bottom, so such a
  read is in the binding's temporal dead zone.
- Scope: `workflows/expert-lifecycle.js`, the only workflow script in the plugin; all 53
  top-level lexical bindings, against all 26 hoisted functions and 6 top-level arrows.
  Comments and string contents were blanked first so prose does not count as a read.
- Sites found on 0.5.0: one, `needsActivationRedispatch`. Three candidates the first pass
  flagged (`reviewRecords`, `dispositions`, `feedbackEsc`, via `report()`) are reads inside
  the body of the top-level arrow `underCoveredVerifierGate`, which is first called after
  all three are initialized; not sites.
- Sites found on 0.4.1, as a check that the sweep finds what is known: two,
  `CORRECTION_FAILED_TEXT` and `needsActivationRedispatch`.
- Sites changed: `needsActivationRedispatch`, moved above the main flow next to
  `CORRECTION_FAILED_TEXT`. The sweep returns no sites after the change.

**Checks (0.5.1), `T-35`, by position and execution rather than by name.**

- (a) No column-0 `const`/`let`/`class` after the main flow's last column-0 `return`.
  Covers every binding declared below the flow. Does not cover a binding declared inside
  the flow and read earlier by a hoisted function. A negative case proves it can fail.
- (b) The whole workflow body executed in file order, as the Workflow runtime runs it,
  from: an implement ledger whose implementer halts with a stop report; a spec ledger
  driven to `CORRECTION_FAILED`; and a bare run entering each of the seven phases. Each run
  must raise no `ReferenceError`. Covers exactly the paths those runs reach.
- Shown red on the pre-fix source and green after: on 0.5.0, (a) and the implement runs
  fail; on 0.4.1, (a), the implement runs and the `CORRECTION_FAILED` run fail; all pass
  on 0.5.1.

The entry stays **open**. `skills/expert-defect-correction/` closes a defect only after the
fix is verified from the deployed copy. 0.5.1 is not deployed until it is merged and
installed, so `state` and `fixed_in` are set then, from the installed cache.
