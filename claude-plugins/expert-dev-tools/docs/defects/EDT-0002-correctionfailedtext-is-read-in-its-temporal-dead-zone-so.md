---
id: EDT-0002
title: Top-level constants are read in their temporal dead zone, so correction-failure escalation and every implement phase throw
state: open
severity: critical
component: workflows/expert-lifecycle.js top-level declaration order (gate escalation, implement phase)
found_in_version: 0.4.1
found_by: run wf_edb6f323-e2c against Maxcogar/NOVA, 2026-08-27, plugin 0.4.1; independently reproduced in skill eval iteration-1, 2026-08-28 (workspace outside the repo)
fixed_in: null
---

# EDT-0002 — Top-level constants are read in their temporal dead zone, so correction-failure escalation and every implement phase throw

## What happens

`const CORRECTION_FAILED_TEXT` is declared at `expert-lifecycle.js:1046`. The hoisted
`gateEscalation()` (`:1055`) reads it at `:1058`. The main flow calls `gateEscalation()` at
`:716` — 330 lines before the declaration is evaluated — so the read hits the temporal dead
zone and throws `ReferenceError: Cannot access 'CORRECTION_FAILED_TEXT' before initialization`.

The throw happens before the diagnostician is dispatched, so a failed run produces no root
cause at all.

## Impact

Two observed crashes, one cause:

- **Correction-failure escalation (0.4.1).** Every `CORRECTION_FAILED` verdict from all three
  document gates routes through `gateEscalation()` and reads `CORRECTION_FAILED_TEXT`, so any
  correction failure crashes the run instead of escalating it. Fixed in 0.5.0.
- **Every implement phase (0.4.1 and 0.5.0).** The implement phase reads
  `needsActivationRedispatch` on every implementer return, declared below the main flow and
  never initialized, so every run that reaches implement throws
  `ReferenceError: Cannot access 'needsActivationRedispatch' before initialization` and no
  run can complete. On 0.4.1 this sat behind the first crash; it is the live crash on 0.5.0.
  Found 2026-12-02 (see Fix status).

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
- Scope: `workflows/expert-lifecycle.js`, the only workflow script in the plugin; all 54
  top-level lexical bindings (including `export const meta`, which has no reads), against
  all 26 hoisted functions and 6 top-level arrows.
  Comments and string contents were blanked first so prose does not count as a read.
- Sites found on 0.5.0: one, `needsActivationRedispatch`. Three candidates the first pass
  flagged (`reviewRecords`, `dispositions`, `feedbackEsc`, via `report()`) are reads inside
  the body of the top-level arrow `underCoveredVerifierGate`, which is first called after
  all three are initialized; not sites.
- Sites found on 0.4.1, as a check that the sweep finds what is known: two,
  `CORRECTION_FAILED_TEXT` and `needsActivationRedispatch`.
- Sites changed: `needsActivationRedispatch`, moved above the main flow next to
  `CORRECTION_FAILED_TEXT`. The sweep returns no sites after the change.

**Checks (0.5.1), `T-35`, by initialization state and execution rather than by name or text.**

- (a) Every top-level binding is initialized when the flow reaches its final `return`. Both
  halves come from V8, not from reading the source text. Which names are top-level
  bindings: an added top-level `var X` is a redeclaration error exactly when `X` is a
  top-level `let`/`const`/`class`, and an added `let X` is one when `X` is any top-level
  binding. Whether each is initialized: the body runs, with one probe statement prepended,
  on a ledger whose phase is unknown, so the flow falls through to its final `return`
  (asserted from that return's own gate text). A `let`/`const`/`class` that still throws
  `ReferenceError` there, or a `var`/function that is still `undefined`, fails. On 0.5.1 it
  finds 80 bindings, 54 of them `let`/`const`/`class`, the same count the sweep found. It does
  not cover a binding declared above the final `return` but read earlier by a hoisted
  function; (b) covers that on the paths it runs. Nine negative cases prove it can fail:
  `const`, `let`, `class`, `var`, `export const` and an indented `const` below the return,
  plus the three forms that passed the earlier text-based predicate (a comment before the
  declaration, a declaration after a one-line function, an unbalanced `(` inside the final
  return's string).
- (b) The whole workflow body executed in file order, as the Workflow runtime runs it: an
  implement ledger whose implementer halts with an `ENVIRONMENT-BLOCKED` stop report (ends
  at the `risk_override` gate); a spec ledger driven to `CORRECTION_FAILED` (ends at
  `non_convergence` with a diagnosis); and a bare run entering each of the seven phases. Each
  run must raise no `ReferenceError`. Covers exactly the paths those runs reach. Every
  answered stub return is validated against the schema its own dispatch declares, by a
  validator that rejects schema keywords it does not know; a negative case proves it rejects
  a boolean where the schema declares a string. A dispatch the stub map does not answer gets
  `null`.
- Shown red on the pre-fix source and green after: on 0.5.0, (a) and the implement runs
  fail; on 0.4.1, (a), the implement runs and the `CORRECTION_FAILED` run fail; all pass
  on 0.5.1.

The entry stays **open**. `skills/expert-defect-correction/` closes a defect only after the
fix is verified from the deployed copy. 0.5.1 is not deployed until it is merged and
installed, so `state` and `fixed_in` are set then, from the installed cache.
