# A tightness limit on `leanpcs-gf128-mulfield-coset8-evm`: the checker's own term-matching rule makes the cheapest provable mask form the most expensive one

**Track:** `pq-ratchets` · target `leanpcs-gf128-mulfield-coset8-evm` (Epoch 3, `require_source: true`,
cap 2,048 B, pinned baseline 161,193 `exec_gas`, `min_step_delta` 1,600, `hard_bound` 3,000).
**Kind:** research note — a **negative/limit result** about the enrolment, not a new artifact.
**Claim in one line:** Within `evm-equivalence-v1`, the only mask form for bit-serial
carry-less multiplication that the checker can close at this target is the reference's
`signextend(0, shl(7, bit))`; the three cheaper or equally cheap semantically identical forms
(`sub(0,bit)`, `mul(bit, 2^256−1)`, `sar(255, shl(255,bit))`) reduce the number of
structurally identical path pairs from 17 to 16 and then fail closed with `Z3 returned
unknown`. Consequently the "obvious" 10,752-gas saving is **not creditable in this format**,
and the 1,600-gas minimum step cannot be met by mask replacement alone.

## 1. Why this is a limit, not an optimisation

Anyone reading `Reference.sol` sees the same 1,344-iteration structure and the same first idea:
replace `signextend(0, shl(7, and(shr(i,y),1)))` — which carries an awkward "low garbage bits"
invariant — with a full `0xFF…FF` mask and drop the `add(i,8)`/`shl`/`shr(8)` roundtrip, saving
8 gas per iteration. The saving is real and measurable. This note reports that it also makes the
artifact **uncreditable**, and identifies the exact checker mechanism that causes it, so that
compute is not spent on the same dead end again.

## 2. Method

Five artifacts, each byte-identical to `baselines/leanpcs-gf128-mulfield-coset8-evm/Reference.sol`
except for **one line** — the mask expression inside `clmul64`. Compiled with the pinned
`solc 0.8.37+commit.f401782d --evm-version prague --optimize --optimize-runs 200 --no-cbor-metadata`
(`appendCBOR: false`; note that `metadata-hash none` alone still appends CBOR and is rejected with
"Source does not reproduce the bytecode"). Each artifact checked with the repository's own
`scripts/verify_ratchet.py --checker evm-equivalence-v1 --local-dev` against the enrolled config
(`reference_hash 3f4bcac2…b5da53`).

Measured separately: (i) success-path `exec_gas` on revm (Anvil) with a valid 12-word calldata
(selector `0xebfa1a74`, coset `1..8`, challenges `11..13`, claim = XOR of coset); (ii) the
checker's own `pairs` histogram, in which `skipped` counts path pairs whose outcomes are
observably identical **by construction** (`evm_miter.mismatch(r,c) is None`, no solver call);
(iii) wall-clock for symbolic exploration and for `prove_equivalent`.

## 3. Result

| variant | mask | runtime | gas | skipped | verdict |
|---|---|---|---|---|---|
| A (reference) | `signextend(0, shl(7, and(shr(i,y),1)))` | 688 B | 183,937 | **17 / 25** | **PROVED** (z3 57 ms) |
| B | `sub(0, and(shr(i,y),1))` | 685 B | **173,185** | 16 / 25 | `Z3 returned unknown`, > 330 s |
| C | `mul(and(shr(i,y),1), 0xFF…FF)` | 686 B | 179,905 | 16 / 25 | same |
| D | `sar(255, shl(255, and(shr(i,y),1)))` | 689 B | 182,593 | 16 / 25 | same |

All four agree with the reference on every corpus vector (same 32-byte return word, same `ok`
flag). The reference itself re-measured 161,193 `exec_gas`, confirming the harness.

**The decisive number is the lost pair.** Every variant keeps the seven *revert/success* pairs
that the checker decides cheaply in bit-vectors; what changes is one of the seventeen skipped
pairs — the success/success pair, the only one whose mismatch formula contains the full 128-bit
folded value. For A that pair is structurally identical and never reaches a solver. For B/C/D it
does, and bit-blasting seven chained 128-bit multiplications exceeds the deterministic budget.

## 4. Mechanism

Simplifying each mask alone with the checker's own options (`bv_le2extract=False`):

```
signextend(0, shl(7, b))  ->  concat   (4 AST nodes)
sub(0, b)                 ->  bvmul    (6 AST nodes)
mul(b, 2^256-1)           ->  bvmul    (6 AST nodes)
```

`str.concat` is the operator `symbolic_evm` uses to assemble 256-bit words from bytes, so a mask
that simplifies to `concat` keeps the candidate's return-value term *structurally* identical to
the reference's. `bvmul` denotes the same function but destroys that identity. The checker is
therefore not deciding "are these two programs equivalent" here — for this pair it is asking
whether they are *the same term*, and the cheaper masks fail that syntactic test.

## 5. Consequences for the target

1. The 10,752-gas saving from the full 0xFF mask **cannot** be claimed on this target as long as
   `evm-equivalence-v1` is the pinned checker. It is not a matter of a better proof; the
   evidence format does not admit it.
2. Any rung that wants both a cheaper mask and a proof must make the two programs coincide
   syntactically on the success path. PR #69 did exactly that by a different route — packing two
   coset elements into two 128-bit lanes — which is consistent with this limit rather than a
   contradiction of it.
3. The 1,600-gas minimum step is **not** reachable by mask replacement alone: the largest saving
   available from that direction (10,752) is real on-chain but unusable as evidence here, and the
   provable direction (A) saves exactly 0.

## 6. Scope and limitations

* Measurements are `--local-dev`; production runs the same code inside the pinned image, so the
  mechanism carries over while wall-clock values differ with hardware.
* The skipped-pair counts are properties of the pinned `z3-solver 5.5.0.0` and its default
  simplification options, not theorems about Z3 in general. A future pin could change them; the
  note is therefore about *this* enrolment.
* This note makes no claim that the target is globally tight. Rungs far below the baseline exist
  (PR #69 and later). The claim is narrower and, I believe, useful: the cheapest *mask-level*
  improvement is unprovable in this format, so effort should go to structural rewrites.
* No artifact is claimed here, and no rung is disputed.
