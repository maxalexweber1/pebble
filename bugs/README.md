# Pebble bug repros

Two minimal, self-contained bugs in the Pebble compiler (`@harmoniclabs/pebble`,
verified on `0.3.2`; symptoms persist on `main` / `0.3.3`). Each file compiles in
isolation — no imports, no dependencies beyond the compiler itself.

| File | Bug | Observed |
|------|-----|----------|
| `debruijn-indexed-spend.pebble` | de Bruijn lowering | compiler **throws** `invalid deBruijn index; … deBruijn index was: -4` |
| `this-param-in-method.pebble` | scalar `this.<param>` lowering | compiles, but **evaluates to REJECT** on a true predicate |
| `this-param-control.pebble` | control | same check, hardcoded byte literal — **ACCEPTs** |
| `this-param-struct-ok.pebble` | control | struct-typed (`TxOutRef`) param via `this.` — **ACCEPTs** |

## 1. `invalid deBruijn index` — lone indexed spend + ≥2 mints

`debruijn-indexed-spend.pebble` throws during IR → UPLC lowering:

```
invalid deBruijn index; while creating 'UPLCVar' instance, deBruijn index was: -4
    at IRVar.toUPLC (.../IR/IRNodes/IRVar.js)
```

Trigger (both required): exactly **one** `spend` method doing indexed UTxO
access (`tx.inputs[i]` / `tx.outputs[j]`), **and** **two or more** `mint`
methods. Each ingredient is fine alone — verified by bisection:

| mint | spend | indexed access | result |
|------|-------|----------------|--------|
| 2 | 0 | — | OK |
| 2 | 1 | no | OK |
| 1 | 1 | yes | OK |
| **2** | **1** | **yes** | **CRASH (-4)** |
| 2 | 2 | yes | OK |

So multiple `mint` methods are supported (the AST has `mintMethods: FuncDecl[]`
and a redeemer-match path for ≥2 methods); the crash is specific to the
*combination*. Adding a second `spend`, or dropping to ≤1 `mint`, compiles. The
bad-index magnitude scales with the mint count (2 → -4, 3 → -5): a lone `spend`
is inlined without the redeemer-match wrapper the mint side gets, so the index
arithmetic subtracts a level that isn't there. A **negative de Bruijn index is
internally invalid by definition** — unambiguously a codegen defect.

This contract shape should be perfectly valid at the Plutus level: nothing in the
ledger rules or CIP-69 forbids a minting policy with several redeemer actions
alongside a spending validator that does indexed input access — it's a standard
multi-purpose script (Aiken, for instance, models it as one `mint` handler with
an N-constructor redeemer plus one `spend` handler). So Plutus should allow it;
the crash is purely a Pebble code-generation artifact.

## 2. `this.<scalar-param>` evaluates to a wrong REJECT

`this.<param>` is the intended way to read a contract parameter (the compiler
implements exactly this substitution; bare `this` is a compile error). The
trigger is the parameter's **type**:

- **scalar / builtin type** (`bytes`, `PubKeyHash`, `int`) read via `this.<name>`
  — directly, rebound to a `const`, in `==`, or inside a list predicate —
  evaluates to `REJECT: case: expected constr or constant value, got 5`
  (`5` = bytestring), even when the predicate is true.
- a **hardcoded literal** in the same position **ACCEPTs** (`this-param-control`).
- a **constr/struct-typed param** (`TxOutRef`) via `this.` **ACCEPTs**
  (`this-param-struct-ok`).

So the fault is scalar-param `this.` lowering, not the predicate, not the
method-body position, and not `this.<param>` in general.

`this-param-in-method.pebble` uses `param owner: bytes` +
`tx.requiredSigners.includes(this.owner)`. Note this is the **exact pattern an
existing compiler test expects to work** — `compiler.init.test.ts` has
`param owner: PubKeyHash` with `assert tx.requiredSigners.includes(this.owner)`
and expects zero diagnostics; but it only checks **compilation**, not
evaluation, so the runtime reject is invisible to CI.

## Reproducing

Compile each `.pebble` with the Pebble compiler (CLI or `Compiler` API). Bug 1
surfaces at **compile time** (throw). Bug 2 compiles to an artifact; evaluate it
on a Plutus-V3 `ScriptContext` whose minting-purpose `requiredSigners` contains
the 28-byte `owner` key (`0xaa × 28`, to match the control) and compare the
repro (REJECT) against the two controls (ACCEPT).
