![DecBench 250 full leaderboard (December 31, 2026)](assets/decbench-250-full-leaderboard.webp)
![DecBench 250 non-AI decompiler ranking (Centrifuge result is provisional)](assets/decbench-250-non-ai-leaderboard.png)

# Centrifuge — static binary analysis and decompilation toolkit (C++17)

Centrifuge analyzes executable files and recovers readable, recompilable C++
projects from them. It is written from scratch in C++17 with no external
dependencies. The pipeline is:

loaders (ELF32/64, PE32/PE32+) → spec-driven disassembly (SLEIGH-lite,
with hand-written x86/RISC-V decoders as reference backends) → own p-code IR
(varnodes, 35+ ops, interpreter) → CFG, SSA, types, ABI signatures →
decompilation and structured project recovery. A bounded symbolic-execution
layer (p-code evaluator, concolic exploration, interval constraint solving,
and verified concrete replay) feeds indirect-target and opaque-control-flow
recovery.

Core engine: ~53k lines of C++17 (84 translation units); with tests, suite,
specs and tools the tree is ~109k lines.


## Repository screenshot


[View centrifuge on GitHub](https://github.com/Guacantaloupe/centrifuge)

## Status

| Layer            | Comparable to          | Status |
|------------------|------------------------|--------|
| Loaders          | Ghidra `LoaderService`, angr `cle` | Done: ELF32/64, PE32/PE32+ |
| Disassembler     | Sleigh, Capstone       | Done: hand-written x86/RISC-V + SLEIGH-lite spec engine (RISC-V full, x86-64 partial, AArch64 spec verified against llvm-objdump) |
| IR               | p-code / VEX           | Done: own p-code (35+ ops) + interpreter |
| CFG + dominators | `BasicBlockModel`, CFGFast | Done: `cfg.cpp` |
| Decompiler       | `DecompInterface`      | Done: stack frames, calls, loops; round-trip verified |
| Symbolic execution | angr                 | Implemented: bounded p-code symbolic execution, concolic path search, interval constraints, and concrete replay |
| GUI              | —                      | Not started (planned: ImGui/Qt) |

## Multicore scalability

Both heavy phases of `recover-project` run in parallel and are
deterministic: multi-threaded execution produces byte-identical output
trees to the serial path. Verified on a 1100-function PE sample
(powrprof.dll) for the single-round configuration and for the default
4-round IR feedback loop; pipelined reruns are also self-deterministic;
21/21 CTest pass.

- **Analysis loop (pipelined).** Function discovery, CFG construction and
  IR analysis run on a worker pool sized to
  `std::thread::hardware_concurrency()`. A dispatcher keeps
  `workers × CENTRIFUGE_CFG_PREFETCH_FACTOR` (default 1) CFG builds in
  flight as analysis warmup. A retire thread replays completed jobs in
  positional selection order (a virtual walk over the selected list), with
  prefetch-frontier emulation so dynamically discovered functions land at
  the same insertion point as in serial mode. Total wall-clock is
  comparable to serial; set `CENTRIFUGE_NO_PIPELINED_ANALYSIS=1` to force
  the serial path.
- **Cache-hit fast lane.** On cache-warm runs nearly every function is a
  cache hit; a window of hits is processed on workers and committed
  serially in selection order. Disable with
  `CENTRIFUGE_NO_PARALLEL_CACHE_HITS=1`.
- **Project emission (dependency waves).** Function bodies render on a
  worker pool, grouped into dependency waves. Strict (backward,
  callee-before-caller) and non-strict (forward, caller wave ≤ callee
  wave) constraints are relaxed to a least fixed point, so each body only
  references signatures the serial order would have produced. On a large
  tree, emission time dropped from 15+ minutes to about 3 minutes. Disable
  with `CENTRIFUGE_NO_PARALLEL_EMIT=1`.
- **Thread tuning.** `CENTRIFUGE_ANALYSIS_THREADS`, `CENTRIFUGE_CFG_THREADS`,
  `CENTRIFUGE_EMIT_THREADS`, `CENTRIFUGE_CPP_THREADS` (each defaults to
  hardware concurrency), and `CENTRIFUGE_CFG_PREFETCH_FACTOR` (1–64).
- Measured on a 16-thread Windows host (powrprof.dll, 1100 functions):
  analysis sustains ~11.3 of 16 hardware threads (serial: ~3), end-to-end
  throughput ~790–1230 functions/minute. Progress and per-stage CPU times
  print as `[pipe-profile]` lines on stderr.

## Building

Requires CMake ≥ 3.16 and a C++17 compiler. Nothing else.

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Run the unit and decompiler round-trip tests with CTest:

```sh
ctest --test-dir build --output-on-failure
```

For a GCC or Clang toolchain that provides the sanitizer runtimes, create a
separate ASan/UBSan build:

```sh
cmake -S . -B build-sanitize -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCENTRIFUGE_ENABLE_SANITIZERS=ON
cmake --build build-sanitize
ctest --test-dir build-sanitize --output-on-failure
```

With Clang, the in-memory loader can also be exercised through libFuzzer:

```sh
cmake -S . -B build-fuzz -G Ninja -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_BUILD_TYPE=Debug -DCENTRIFUGE_ENABLE_SANITIZERS=ON \
  -DCENTRIFUGE_BUILD_FUZZERS=ON
cmake --build build-fuzz --target fuzz_loader
build-fuzz/fuzz_loader -max_total_time=60 samples
```

## Usage

```
centrifuge <file> info               # format, arch, entry, sections, symbols
centrifuge <file> funcs              # discovered functions
centrifuge <file> disasm <addr> [n]  # disassemble n instructions
centrifuge <file> dump <addr> <size> # hexdump
centrifuge spec <spec.slaspec> <file> analyze-all [abi]
centrifuge spec <spec.slaspec> <file> midir <addr> [end] [abi]
centrifuge spec <spec.slaspec> <file> highir <addr> [end]
centrifuge spec <spec.slaspec> <file> cpp-types
centrifuge spec <spec.slaspec> <file> type-constraints [abi] [--json path] [max-functions]
centrifuge spec <spec.slaspec> <file> semantic-coverage
centrifuge spec <spec.slaspec> <file> decompile-typed <addr> [abi]
centrifuge spec <spec.slaspec> <file> knowledge-graph [output.json] [abi]
centrifuge spec <spec.slaspec> <file> recover-project <output-dir> [abi] [max-functions]
centrifuge spec <spec.slaspec> <file> semantic-coverage [--json report.json] [--max-instructions n]
centrifuge spec <spec.slaspec> <file> vm-audit <addr> [end] [--json report.json]
    [--input-domain name=min:max]
    [--stable-memory-base reg]
centrifuge spec <spec.slaspec> <file> function-audit [--json report.json] [--max-functions n]
centrifuge spec <spec.slaspec> <file> abi-audit [abi] [--max-functions n]
centrifuge raw <spec.slaspec> <blob> <arch> <base> <entry> [--writable] <command> ...
centrifuge spec <spec.slaspec> <file> disasm|funcs|pcode|cfg|analyze|decompile
```

`semantic-coverage --json` writes a machine-readable audit containing executable
byte coverage, decode failures, empty/unimplemented semantics, and constructor
proof counts.  This is intended for CI gates and regression tracking; a high
decode rate alone does not prove semantic equivalence.

The `raw` front-end maps a custom bytecode or virtual-machine blob using the
caller-supplied address space and applies the same SLEIGH-lite disassembly,
p-code, CFG, symbolic exploration, and decompilation pipeline. It never guesses
the VM ABI or entry point. Use `--writable` for a self-modifying bytecode image.

`vm-audit` reports evidence for indirect dispatchers, flattened-control-flow
candidates, local, block-SSA, straight-line cross-block, path-independent
must-SSA-join, loop-invariant, and loop-carried SSA opaque-predicate proofs,
proven Bogus-CF edges, MBA-shaped p-code,
instruction-local side-effect-free junk computations, register computations
whose complete byte range is overwritten before any read, and junk
computations inside basic blocks proven unreachable after a dead Bogus-CF edge,
handler cycles,
and virtual-register traffic. For handlers matching the strict virtual-ISA
patterns already used by the decompiler it also emits a bounded chain and an
opcode summary such as `VADD`, `VSHL`, `VDIV`, `VNEG`, `VMOV`, `VJcc`, or
`VRET` in the text/JSON
report. Dispatcher reports additionally include direct constant state
transitions recovered from handler writes, which is useful for recognizing
flattened control flow. When a static table is recovered, the report keeps
the original slot order and clusters aliased slots onto one handler, giving a
machine-readable virtual-opcode map. Handler reports also preserve bounded
symbolic state transitions such as `vm_state + 1` or `vm_state ^ key`; fixed-width
modular-affine proofs also retain full-width wraparound relations such as
`(vm_state + 0x200000) mod 2^32`; each
transition keeps its source p-code address. The handler and `vm_ir` records
also expose a structured operation sequence (`vreg-read`, `vreg-write`,
`memory-read`, `memory-write`, `arithmetic`, `compare`, `dataflow`,
`branch`, `call`, `dispatch`, `side-effect`, `state-transition`, `return`)
with destinations, inputs, expressions, and proof tiers (`pcode-trace`,
`pattern`, `bounded-ssa`, `constant-proof`, or `none`). If the strict
virtual-ISA recognizer only partially matches a handler, the report falls
back to generic p-code lifting for virtual-register loads/stores, memory,
arithmetic, comparisons, data movement, control transfers, side effects,
and returns instead of hiding the trace behind an `unknown` record. Generic
records remain p-code evidence rather than guessed VM-ISA semantics. Within a
single CFG-aware must-SSA chain, exact architectural-register expressions are
carried through COPY/extension and ALU p-code, so a pattern such as
`vreg[i] -> eax -> eax << 1 -> vreg[i]` is emitted as a proven
`vreg[i] = (vreg[i] << 0x1)` `pcode-trace` assignment. Definitions are reset
at ambiguous joins and loop backedges; a linearized sibling arm is never
treated as a dominating definition. These expressions are p-code/SSA evidence
and are not treated as proven loop invariants. Candidate counts and summaries
are diagnostic evidence, not automatic VM-ISA semantic recovery.

Loop-carried opaque proofs use a bounded one-iteration SSA replay: a unique
preheader seeds the state, every non-backedge predecessor must meet, modified
register dependencies must be rewritten on every path, and loops containing
loads, stores, calls, or opaque control transfers remain candidates. This
recovers relations rebuilt by each iteration (for example `r1 = r0` followed
by `r1 - r0 == 0`) without treating one observed loop arm as a global proof.

The VM audit/lifter also preserves the extended ALU family (width-aware
logical/arithmetic shifts,
fixed-width signed/unsigned division and remainder, negate, bitwise-not, and the exact
fixed-width `INT_CARRY`, `INT_SCARRY`, and `INT_SBORROW` flag operations).
When a virtual-register store carries an ordinary ALU result, the source
emitter can still emit bounded `VSHL`/`VSDIV`/`VNEG`-style summaries instead of
degrading the handler to a virtual move. The flag operations are lifted into
the shared semantic arena as unsigned
carry, signed-add-overflow, and signed-subtract-overflow predicates, so local
opaque-predicate proofs, block summaries, VM state transitions, and
cross-instruction expression tracking use the same modulo-width semantics.
When those flags feed a proven virtual-register write, the source lift retains
them as width-parameterized `vm_carry<N>`, `vm_scarry<N>`, or `vm_sborrow<N>`
primitives; the compilable `RecoveredVmContext` exposes matching executable
methods instead of emitting an `INT_*(?)` placeholder.
Strict virtual-ISA summaries also borrow the independently recovered
`pcode-trace` width when it agrees across the handler, so compilable output can
keep the byte-level modulo width.  If that witness is missing or conflicts,
the summary remains width-less and is not promoted to a fixed-width write.

The same path now preserves width-aware VM parity, population-count,
leading/trailing-zero, byte-swap, and unsigned/signed multiply-overflow
primitives, plus bit deposit/extract (`vm_pdep<N>`/`vm_pext<N>`) and CRC32C
with its recovered byte count, for custom bytecode handlers.

When a dispatcher has a proven finite state domain and loop invariant,
`renderVmSourceCfg` emits its control-flow skeleton as a source-level
`while`/`switch`; bounded path enumeration now also recovers handlers that
branch before writing different next-state values, preserving the path
predicate and rendering a proven two-arm transition as source-level
`if`/`else`. Handler operations without an independent proof remain explicit
candidate comments, while proven `VADD`/`VMOV`-style virtual-register stores
become real source assignments. Proven, width-consistent cross-handler value
flows are also substituted into the consumer expression; conflicting
predecessors remain explicit virtual-register reads. Every recovered state
edge also retains the complete ordered handler path-condition chain. When all
proven destinations form a complete bounded binary tree, the source emitter
recursively renders nested `if`/`else` regions; incomplete or mismatched
predicate coverage remains an unresolved multi-destination edge. The handler
summary now separately records complete path enumeration and the stronger
“all paths return to dispatcher” proof; a single observed dispatcher arm is
not sufficient to promote the VM loop or emit compilable source.
Encoded dispatcher states are modeled as well: when the recovered table
address uses an affine index such as `state - 0x100`, the VM IR records the
actual state literal for each table slot, replays symbolic transitions over
those literals, and renders `case 0x100`/`case 0x101` with tagged next-state
assignments. The finite-state proof is not granted if the affine mapping is
overflowing or incomplete.
Stable p-code memory reads/writes with a canonical address and known width
are likewise rendered as `vm_mem_read<N>`/`vm_mem_write<N>` statements. This
is machine-operation provenance only: it does not promote a dynamic address
to a cross-handler alias proof, and incomplete/dynamic accesses remain
candidate comments. A proven direct p-code `CALL` whose target is a constant
is also retained as `vm_call(address)`. A completed symbolic `CALLIND` target
domain supplied to the VM audit is rendered as a target-value `switch` of
`vm_call(address)` arms, including typed virtual-register writeback when the
p-code exposes a result. A complete externally-proven `BRANCHIND` domain is
rendered as a target-value switch of `vm_branch(address)` arms. Unresolved,
partial, or conflicting domains remain candidate comments and are never
guessed into a callee or branch target.
Proof-gated opaque/Bogus-CF edges are also applied to the handler CFG before
VM state harvesting, so an impossible handler arm cannot manufacture a false
next-state transition; exceptional successors remain live.

Project recovery can opt into the same VM source artifact with
`--vm-source` or `CENTRIFUGE_EMIT_VM_SOURCE=1`. For each recovered function, a
dispatcher is appended as an active compilable function only when its finite
state domain and loop invariant are proven. The generated
`RecoveredVmContext` keeps virtual-register and stable-memory names as
symbolic keys, masks reads/writes to the recovered byte width, and exposes a
call hook for direct VM targets, including an optional return-value hook when
the p-code exposes a direct-call result; such results can be written back to
typed virtual-register slots. This provides an executable ABI-neutral
state-machine reconstruction without guessing the original VM object layout;
a caller can bind the context to a concrete VM ABI later. The count is recorded
in `recovery_report.json` as `vm_source_cfg_functions`. Unproven or dynamic
dispatchers are not rendered by this path.
The `recover-project` command also accepts `--input-domain name=min:max`,
`--complete-input-domain name=min:max`, `--stable-memory-base reg`, and
`--vm-max-input-assignments n`; these options feed the same bounded VM solver
used by `vm-audit`, so data-dependent dispatchers can be replayed at project
scope without treating an incomplete domain as a proof.
Every project recovery also writes `vm_ir.json`; when no VM audit is requested
it contains `enabled=false`.  An enabled artifact contains per-function proof
counters, opaque/Bogus-CF/MBA/junk evidence, VM
opcode operations, state edges, path predicates, and cross-handler value or
memory flows.  This remains machine-operation evidence and does not claim a
complete VM ABI when fields are unresolved.

Project-level symbolic exploration can also supply a complete synthetic
dispatcher table to the VM audit. These dynamic/hidden tables are accepted
only with a completion certificate; `opcode_table_complete` then allows the
finite-domain and loop-invariant proof to proceed. Partial target sets remain
candidate-only and cannot manufacture VM handlers or source transitions.

The `highir` view keeps source-CFG restructuring proof-oriented: canonical
single-entry loops with one back edge and one exit are labelled as proven
pre-test/post-test regions.  A strict two-backedge loop with one body guard
whose one arm returns directly to the header is also emitted as a structured
`continue`; a single-backedge loop whose tail exits through one converged
post-loop block can likewise become a proven `break`. Both forms require the
remaining work chain to cover every loop block and reject unknown branch
targets. A straight-line multi-block loop is structured
only when its body walk begins at the header's actual in-loop successor and
covers every non-header member; otherwise the emitter preserves the explicit
CFG.  The same proof gate now emits complete post-test multi-block bodies as
`do { ... } while (...)`, with the back-edge polarity taken from the verified
tail successor.  Strict chains of same-selector equality tests
with a verified common join are recovered as `switch`/`case`/`default` nodes.
The direct `decompile` and `decompile-native` emitters consume those same
strict compare-chain nodes, so a real machine lowering such as
  `CMP`/subtraction → `ZF` → `JE` is emitted as a C `switch` only after the
  HighIR proof gates pass.  Strict single-entry linear case chains may span
  multiple machine blocks and are emitted as one case body, stopping before
  the verified multi-predecessor join.  For a proven shared join, each
  non-returning case also receives an explicit `break`, preserving the
  machine jump instead of introducing C switch fall-through; ambiguous chains
  remain ordinary branches.
Multi-entry, multi-exit, and ambiguous loops or compare chains remain explicit
CFG candidates with their edges intact.
Recovered jump-table switches use the same proof boundary: HighIR-owned case
prefixes that form a complete linear path ending in `return` are emitted
inline inside the `switch`; prefixes whose non-returning exits all converge on
one verified ordinary join are emitted with `break` and the join is emitted
once afterward.  Shared, falling-through, looped, or unowned cases retain
explicit labels and gotos.  This keeps indirect-dispatch output recompilable
while making both common leaf-case and shared-tail forms readable.
The same proof gate now consumes strict multi-block if/else diamonds: each arm
must be single-entry, linear, free of exception edges, and terminate at one
explicit post-dominating join.  The HighIR node exposes that join as
`regionJoinTarget`, and direct source recovery emits both complete arms as
`if/else` bodies while emitting the join exactly once.  Nested, multi-entry,
looping, or ambiguous regions remain explicit CFG edges.
The one-sided form is covered by the same gate: a multi-block arm that joins
the fall-through or taken edge is emitted as one source `if` body, with every
linear member block preserved and the join emitted once.  Nested arms,
exception edges, loops, and non-unique joins remain conservative.
Strict pre-test loops also admit a linear inner if/else or one-sided if when
all inner arms stay inside the natural loop and their join has exactly the
expected branch predecessors.  The loop body then contains a real nested
source conditional; nested loops, back-edge joins, and ambiguous paths retain
the labelled CFG form.
HighIR-proven nested if/else regions on an outer arm are recursively emitted
as nested source conditionals as well; their inner joins remain owned by the
enclosing arm and are not duplicated.
When a caller supplies a complete symbolic multi-target ledger through the
public `decompile` API, the API itself materializes the finite dispatch as a
proven jump table; callers do not need to reproduce the CLI/project adapter.
Exception landing pads now expose decoded action numbers, RTTI/type-info
addresses, catch-object offsets, parent-frame offsets, and cleanup evidence as
structured HighIR fields as well as display text. Source reconstruction can
therefore consume PE/DWARF exception metadata without parsing labels or
guessing a C++ catch type. The direct source emitter also preserves each
verified protected-block/landing-pad relationship as an auditable comment;
unknown catch types are not rewritten into a potentially incorrect
`catch(...)`. Each landing pad additionally receives a public evidence class:
`typed-catch` requires exactly one RTTI/type-info reference and no cleanup
evidence, while `cleanup`, `action-table`, `mixed`, and `unknown` preserve
weaker or conflicting cases. The same classification is available through
`HighExceptionRegion::handlerKinds`, `HighNode::exceptionHandlerKind`, and
`classifyHighExceptionHandler`, and is emitted as `kind=...` in direct source
provenance and `handler_kind=...` in the HighIR dump.
When opt-in typed-catch structuring is proven safe, the source provenance also
retains the ABI catch-object and parent-frame adjustments alongside RTTI. A
complete region with multiple independently typed, returning landing pads can
now emit ordered `catch (...)` arms; cleanup, mixed, unknown, shared-tail, or
partially emitted handlers remain labelled CFG evidence.

For a proven constant predicate, `bogus_control_flow` records the branch
address together with the kept and dead CFG successors. This makes dead-arm
removal auditable instead of relying on a text-only “taken/fallthrough” note.

The public `decompile`/`decompileTyped` APIs also accept the audit's
`JunkInstructionEvidence`. When supplied, the source emitter omits only the
exact proven `(instruction address, p-code operation, operation ordinal)`;
legacy evidence without an ordinal remains an explicit address/operation
wildcard. It leaves a `proven junk omitted` provenance comment; unproven operations, memory effects,
calls, and exceptional paths remain in the reconstruction. Register-result
proofs additionally require no intervening partial overlap, ABI-observable
call, store, or control transfer. The `decompile`
and `decompile-native` CLI paths pass this evidence automatically. Batch
project recovery can opt into the same per-function proof pass with
`CENTRIFUGE_APPLY_OBFUSCATION_PROOFS=1`; that mode bypasses stale body-cache
entries so the generated source reflects the current proof set.

The JSON report also contains `vm_ir`: one record per recovered opcode-table
slot (including aliases), its handler operation, state transition, dispatch
index metadata, explicit dispatcher state edges, and conservative
finite-domain/loop-invariant proof flags. Constant next-state writes become
`state_edges` with a concrete target opcode; bounded symbolic writes remain
targetless edges with their SSA expression and proof tier unless bounded
replay over the finite domain resolves the expression for the incoming slot.
Out-of-domain replay results remain explicit and prevent loop-invariant proof.
When explicit input domains are supplied, the resulting candidate edges use
the `bounded-input-replay` proof tier and may branch to multiple next opcodes.
Transitions that also depend on live-in VM/register or memory values expose
those names in `free_variables`; they remain `bounded-ssa`/candidate evidence
until an input-domain solver supplies those values.
Fixed-width affine and restricted bitwise updates additionally expose
`relational_facts`, such as `next_state = vm_state+1`, a scaled input relation,
or `next_state = reg_0x8 & 1`. Conditional state updates whose selector is a
one-bit semantic expression and whose two arms are exact modular-affine forms
are emitted as `piecewise-affine-bit-vector` facts; the proof preserves the
selector and does not collapse the update into one unconditional target.
Other conditional and unsupported nonlinear updates remain ordinary symbolic
candidates.
The symbolic executor also performs a sound interval feasibility pass after
forks. It removes only paths whose accumulated constraints are provably
contradictory, including repeated-expression complements such as `x != 0`
followed by `x == 0`; nonlinear or wraparound cases remain queued for the
target-time solver.
Constant non-zero unsigned and signed division/remainder operations are
retained as fixed-width symbolic expressions, allowing VM opcode
normalization and MBA selectors built from `/`, `%`, and their signed forms
to stay path-sensitive. Signed quotient/remainder intervals remain
conservative because their encoded result may be negative; exact concrete
replay and semantic proofs still use the target width, including the
`INT_MIN / -1` wrap case. When the input interval is sign-stable, the
feasibility pass also derives a sound quotient/remainder range and can prune
impossible opaque-predicate arms before byte enumeration.
The constraint solver also keeps exact known-bit masks for each symbolic
input byte. Mask/XOR/OR/NOT constraints are pushed through PIECE and register
width conversions, so wide VM-register predicates such as
`(r0 & 0xff00) == 0x0100` can produce a replay model without attempting a
`256^8` enumeration; unsupported shapes remain interval/candidate evidence.
For the next layer of VM relations, the solver also has an exact, zero-dependency
fixed-width affine witness path. It reconstructs additions/subtractions, constant
scales, shifts, PIECE composition, and byte-wise accumulator equations modulo the
machine width, then verifies the complete constraint set by concrete replay. A
relation such as `byte0 + byte1 + byte2 == 44` therefore remains solvable even
when unrelated symbolic object bytes make the global Cartesian product too large;
the same path can find concretely verified witnesses for affine `<`, `<=`, `>`,
`>=`, and `!=` relations by testing bounded boundary values (and exhaustively
checking at most two affine inputs). This is deliberately a model-finding path,
not a universal proof: non-affine, ambiguous, or unsatisfied relations still
fall back to the conservative bounded solver and are never promoted from an
unverified model.
When a path contains several independent affine predicates, a bounded repair
pass composes their local witnesses before global enumeration and again
replays every path constraint; conflicting or coupled systems remain
conservative.
The symbolic API now exposes an explicit three-valued solver contract through
`SymbolicSolveStatus`: `SAT` means a concrete witness was found and replay
verified, `UNSAT` means the modeled state graph/constraints were exhausted
without a target, and `UNKNOWN` means a budget or capability boundary blocked
proof. `ReachOptions::solverBackend` selects `auto`, the current
`builtin-bounded` backend, or the optional `z3` adapter; requesting `z3` in a
build without that adapter returns `UNKNOWN` instead of silently treating the
bounded model finder as a complete SMT solver. The `reach` and
`explore-indirect` commands print the selected backend and status, and accept
`--solver-backend auto|builtin|z3`. CMake enables the adapter when it finds a
Z3 package; installations without a package file can provide
`Z3_INCLUDE_DIRS` and `Z3_LIBRARIES` explicitly.
For small non-affine or MBA-shaped predicates, a dependency-scoped concrete
replay enumerates only the input bytes that occur in the constraints, applies
interval infeasibility pruning to partial assignments, and then verifies the
complete model. This can recover a nonlinear VM selector despite unrelated
symbolic object/table bytes, while large or ambiguous slices remain bounded
evidence.
When an indirect branch or call target is still symbolic but depends on seeded
input, including a symbolic register range supplied through
`ReachOptions::symbolicRegisters` or CLI `--sym-reg off:n`, the same executor
enumerates a bounded set of executable instruction
boundaries (plus known symbols/entry points), adds an exact target-equality
constraint, and keeps only feasible edges. Indirect calls additionally materialize the return address and pending
call frame, so their continuations and cross-function summaries remain available
to ABI/type recovery. A returning call summary now carries both the observed
return value/range and the concrete byte addresses written by the callee and
nested callees. Multi-target indirect calls keep one summary per
`(callAddr,target)`, so unrelated vtable arms are never conflated; the source
emitter exposes each footprint as an annotation on complete explorations.
These edges and write sets are bounded exploration
evidence, not a claim that every executable byte is a valid function entry.
Only a completed replay may add a multi-target indirect branch to the CFG as
a synthetic jump table; budget-limited observations stay attached to the
indirect site as evidence and cannot manufacture successors.
When whole-program analysis enables `CENTRIFUGE_SYMBOLIC_CFG`, completed
harvests are also exposed through `ProgramAnalysis::symbolicCallEffects()`.
Each record is keyed by caller, call-site address, and concrete target, and
retains the return range, constant-return status, concrete transitive writes,
and unknown-write flag. This keeps per-target VM/vtable effects available to
cross-function consumers instead of collapsing them into one callee-wide fact.
The companion `ProgramAnalysis::symbolicIndirectTargets()` ledger retains the
complete/incomplete target set for every caller-side indirect call or jump,
including non-returning calls and jumps that have no call-return summary. The
project source emitter consumes this ledger: complete unique targets receive
direct-call evidence, while complete multi-target jumps can become synthetic
switch tables; incomplete sets remain annotated candidates.
The `knowledge-graph` command materializes the same complete records as
target-specific `call-site` nodes with `resolves-to` edges and bounded
`writes` edges, while ordinary indirect candidates remain separate evidence.
This lets graph consumers distinguish a proven replay target from a merely
enumerated target without upgrading incomplete exploration.
For callee-focused or mid-function replay, `ReachOptions::initialRegisters`
and CLI `--reg off=value[:n]` seed concrete ABI/VM register state before the
first instruction; `ReachOptions::initialMemory` and CLI
`--mem addr=value[:n]` provide the matching concrete vtable/object/VM-table
memory context. Register names such as `rax` and custom-spec names such as
`r0` are accepted by the CLI.
SELECT/CMOV values remain as fixed-width ITE expressions through this path:
constant-arm targets are checked exactly, and interval narrowing constrains the
selector when only one arm can reach a candidate target. This covers a common
virtualized-dispatcher shape without treating an unresolved selector as a
concrete branch.
The bounded executor also merges equivalent machine states with a bounded DNF
of path predicates (including registers, memory overlays, loop-budget state,
and call frames). Each disjunct remains a separate conjunctive clause for
feasibility and target solving; if the configured alternative cap is reached,
the paths stay separate. Set `ReachOptions::maxStateMergeAlternatives` to zero
to disable DNF merging and retain exact-state interning behavior.
Symbolic LOAD/STORE addresses are handled under an explicit finite-memory
contract: declare ranges with `ReachOptions::symbolicMemory` or CLI
`--sym-mem base:length`.  For auditable object/vtable/VM pre-state, use
`ReachOptions::symbolicMemoryRegions` or CLI
`--sym-mem-region base:length:label`; the label is carried into canonical
symbolic address expressions and replay metadata.  A bounded expression such as
`base + (index & 7)` is expanded into guarded byte reads/writes when its
complete interval is covered by a declared range.  Ordered write logs preserve
read-after-write behavior and can conservatively mark a call summary as having
unknown writes; `ReachOptions::maxSymbolicMemoryWrites` and CLI
`--max-symbolic-writes` cap expression growth.  Addresses whose range or alias
set cannot be proved remain pruned instead of being guessed.
Completed callee summaries also retain concrete byte reads and writes, plus
canonical `address:size` expressions for input-dependent reads/writes. Nested
callee effects are folded into the caller's summary, so vtable/object-field
and VM-table aliases remain auditable in `symbolic_call_effects.json`, source
provenance comments, and the knowledge graph without being misreported as
concrete addresses.
Library callers can supply `ObfuscationAuditOptions::inputDomains`, or the CLI
can use `--input-domain reg_0x8=0:1`, for a finite domain such as
`reg_0x8 = [0, 1]`. The report then emits
`bounded_input_targets` and `bounded-input-replay` state edges. These edges are
always candidates, and never upgrade loop-invariant proof merely because a
caller supplied a domain; `maxInputAssignments` caps the Cartesian product.
Use `--complete-input-domain reg_0x8=0:255` only when the interval is known to
cover the complete recovered bit width. If exhaustive replay fits the cap,
edges become `finite-input-domain` evidence and may participate in the
loop-invariant proof.
If the Cartesian product exceeds `maxInputAssignments`, the audit falls back
first to a sound bit-pattern transfer. It emits `bounded_input_bit_patterns`
and `abstract-input-bitset` candidate edges, preserving known zero/one bits
through bitwise operators, add/sub carry propagation, shifts, extensions, and
power-of-two division/remainder. If no bit-pattern result is available, it
falls back to conservative `bounded_input_ranges` and
`abstract-input-range` candidate edges; both abstractions are over-approximate
and never claim completeness.
For concrete recovered state edges, `value_flows` connects a source handler's
`vreg-write` to the destination handler's matching `vreg-read`. A flow is
marked `finite-domain-dataflow` only when the edge and both operations are
proven and their access widths match. Width conflicts are labelled
`candidate-dataflow-width-mismatch`; missing widths are labelled
`candidate-dataflow-width-unknown` instead of being silently treated as an
exact alias. Each flow also records `source_address` and `consumer_address`,
the exact p-code witness pair used by the proof, so a source-level
substitution or review tool can jump back from an opcode edge to the two
machine operations that produced it.
The same VM IR exposes `memory_flows` for stable direct addresses, computed
single-base-plus-constant locations (for example `rsp+0x20`), restricted
frame-base-plus-scaled-index locations (for example `rbp+rbx*4+0x20`), and
bounded multi-register affine locations (for example `rax+rcx*4`) recovered as
`memory-write`/`memory-read` operations. Every operation also carries its
canonical `memory_location` in JSON. Memory flows also carry an alias kind,
source/consumer byte offsets, and a `computed_address` flag; computed-address
flows are explicitly labelled `candidate-memory-flow-computed-address` and are
never promoted to whole-value proofs by default. An audit caller may opt into a
strict, explicit invariant with `ObfuscationAuditOptions::stableMemoryBases` or
`vm-audit --stable-memory-base rax`; this only promotes a computed flow when
both endpoints have the identical canonical address expression, the byte range
is exact, the state edge is proven, and both memory accesses are fully
recognized with widths and expressions. A
single runtime base with a displacement
(for example `rax+0x20`) is classified the same way; only absolute memory and
recognized frame-pointer forms avoid the dynamic-address flag. Bare dynamic
addresses and unsupported
address arithmetic remain unresolved and are not merged; generic p-code
accesses remain `candidate-memory-flow` unless a later proof establishes both
the edge and the memory operations.
The loop flag is set only when the table index is recovered, every handler
returns to the dispatcher, and every constant next-state stays inside the
recovered table domain.

MBA-shaped expressions are separated into candidates and ANF-proven identities.
The audit recognizes the common `(a ^ b) + 2 * (a & b)` family, the boolean
families `(a | b) + (a & b)`, `(a ^ b) + (a & b)`, and
`(a | b) - (a & b)`, including the shift-by-one spelling, and records the
normalized expression plus proof status in the text/JSON report. The semantic
engine also folds these fixed-width identities before opaque-predicate and
source-expression recovery. The same identities are now proven when their
XOR/AND/OR terms are split across instructions or strict acyclic CFG blocks;
the exact-width register summaries carry the source-operation witnesses into
the MBA certificate instead of treating the expression as a local shape
candidate. Opaque predicates also support a conservative loop-invariant tier:
with one normal preheader, values initialized there and untouched throughout
the natural loop may be carried into loop-header proofs; loop-written,
exceptional, multi-preheader, or otherwise ambiguous values remain unresolved.
Promoted opaque-predicate, Bogus-CF, and MBA records also carry a proof
certificate in the JSON report: proof method, normalized expression, the
instruction/CFG witness addresses used by the proof, and structured
`provenance` steps. Each step records its address, role (`ssa-cfg-witness`,
`predicate`, or `mba-root`), and the normalized expression, so a consumer can
replay which SSA/CFG evidence led to the promotion without reverse-engineering
the legacy address array. Project recovery preserves the same certificate in
`vm_ir.json`.
When the direct source emitter folds a statically proven opaque branch, its
annotation also carries the proof method and normalized expression (for
example `proof=constant-proof` or the ANF bit-vector proof label). A shorter
MBA rendering without a truth proof remains an ordinary expression rewrite and
is not labelled as a proven branch.

The public `decompile`/`decompileTyped` APIs and the `decompile` and
`decompile-native` CLI paths accept the validated `ProvenDeadEdge` set. Only
normal-flow edges named by those proofs are removed; exceptional successors
remain intact, so proven Bogus-CF cleanup reaches source reconstruction without
turning an unproven branch into a guess. Certificate method, normalized
expression, and witness addresses now travel with the edge into `CfgBuilder`
and `HighNode`, so a source-CFG consumer can explain why an arm disappeared
even after the branch has been canonicalized to one successor.
After that edge proof, the CFG can run a second explicit canonicalization pass
that removes only blocks unreachable from the entry through both normal and
exceptional successors. This prevents dead Bogus-CF layout from polluting SCC,
join, and loop recovery, while landing pads remain live even when their only
incoming edge is exceptional. Audit consumers can inspect junk evidence before
requesting this destructive-in-memory cleanup.

The source decompiler also performs bounded, semantics-backed optimization
undo.  The canonical simplifier recognizes the fixed-width branchless signed
absolute-value lowering `(x ^ (x >> (bits - 1))) - (x >> (bits - 1))` and the
comparison-mask select lowerings `other ^ ((selected ^ other) & -cond)` and
`(selected & -cond) | (other & ~(-cond))`, then
renders them as source-level conditional expressions.  These rewrites are
accepted only for the exact structural forms and keep machine-width
wraparound semantics; unrelated arithmetic remains unchanged.
The same pass recognizes the fixed-width sign-mask idiom
`base +/- (delta & (delta >> (bits - 1)))` as the exact conditional
`delta < 0 ? base +/- delta : base`, without making an unsafe mathematical
`min`/`max` claim when `delta` is an overflowed difference.
It also inverts the fixed-width non-zero test
`(x | -x) >> (bits - 1)` into a zero-extended `x != 0`, unwraps its usual
`== 0`/`!= 0` comparison, and preserves exact boolean-comparison inversion.
Exact single-bit predicates such as `((x >> k) & 1) ==/!= 0/1` are likewise
recovered as fixed-width mask tests when `k` is a constant in range.
Masked selects also accept the exact low-bit form `-(x & 1)`, recovering its
zero/all-ones selector as `(x & 1) != 0` before building the conditional.

HighIR also recovers strict compare-chain switches from machine-lowered
conditional branches. Besides direct equality p-code, it follows the exact
`CMP` subtraction → `ZF != 0` → `JE` shape across adjacent instructions,
retaining the same-selector and common-join/all-returning-arm safety gates;
`TEST`, complex Jcc conditions, and opaque predicates remain ordinary CFG
branches.

`function-audit` checks the discovered function map for overlapping bodies,
entries reached in the interior of another function, direct calls/tail jumps,
and normalized instruction-shape clusters that may indicate merged or split
clones. It also emits conservative `split-clone` and `merged-entry` partition
candidates; when semantic enrichment is enabled, each candidate records
whether completed members have compatible ABI/type signatures. Compatibility
rejects physical parameter relocation and incompatible ABI-visible
categories before semantic merge evidence is advertised; ambiguous ABI
hypotheses remain evidence only, while generated alias wrappers still apply
hard ambiguity and exact full-signature gates. Completed
members also receive two independently seeded address-independent optimized-SSA
fingerprints: equal dual fingerprints are stronger semantic-clone evidence,
while constant-, register-,
or control-flow-different bodies remain candidates only. This is evidence, not
a formal equivalence proof, and it never rewrites boundaries by itself. For
the narrower pure-fragment case (no memory/calls, supported fixed-width
integer p-code, and either one straight-line block or a finite acyclic CFG),
the audit additionally emits `formal_semantic_checked` and
`formal_semantic_equivalent`: these compare the complete canonical bit-vector
expression, not a hash. The acyclic witness executes each reachable path,
selects phi inputs by predecessor, and joins returns as `Ite`; dead machine
flag helpers are ignored only when the backward slice proves they cannot feed a
return or branch. Boolean selector polarity is canonicalized, so equivalent
JE/JNE diamonds with swapped arms receive the same witness. Loops, memory,
calls, exceptions, unsupported live operations, and path explosion remain
ordinary evidence. Use the JSON form as input to a later resolver or review
tool.

The whole-program knowledge graph now promotes complete, ABI/type-compatible
fingerprint matches to `semantically-equivalent` evidence edges. These edges
allow source/project recovery to select a canonical implementation while
retaining every original binary entry point; they do not silently merge or
delete functions.

The same graph preserves C++ lifecycle calls as first-class semantic call
sites: constructor delegation, base construction/destruction, factory
construction, and deleting deallocation retain caller/callee classes and
resolved function edges. ABI evidence is also exposed for member-function
pointers, `vbptr` initialization, and slot-level virtual overrides, so graph
consumers do not need to rediscover those facts from raw method metadata.

Semantic function audit also emits a `merge_resolutions` alias plan when all
members have complete matching optimized SSA, compatible signatures, and no
conflicting type constraints. Its restricted formal witness includes every
ABI return component observed at each exit, so a pair-return function cannot
be merged from only its first register. It is suitable for source
deduplication, but
keeps the original addresses as wrappers/aliases rather than rewriting calls.
For generated projects, set `CENTRIFUGE_APPLY_SEMANTIC_ALIASES=1` to consume
those proof-gated merge resolutions: one canonical body is emitted and each
other address gets a compilable forwarding wrapper only when its complete
calling convention, non-variadic ABI, and generated source signature match
the representative exactly. The default keeps one recovered body per address.

Set `CENTRIFUGE_APPLY_BOUNDARY_RESOLUTIONS=1` to let whole-program analysis
consume only the materializable split plans from that audit. The plan is
applied only for a complete decode at an exact instruction boundary preceded
by a terminator and not crossed by exception metadata; clone, inline, and
ambiguous candidates remain evidence rather than automatic rewrites.

The same audit now reports `inlined-body` candidates when a larger function
contains a smaller discovered function's normalized body with its terminal
return removed, and `outlined-helper` candidates for small direct-call helpers.
These are inline/anti-inline evidence with the match address and instruction
count, not automatic function merging or cloning.

Generated projects can preserve the same evidence in source provenance comments
with `CENTRIFUGE_EMIT_INLINE_EVIDENCE=1`. This performs no ABI-changing body
rewrite: `inlined-body` marks a decoded body match inside its caller, while
`outlined-helper` marks a small direct helper and its call site.

`type-constraints` exposes the cross-function fixed-point ledger used by
signature recovery. Each call argument or return-consumption record keeps the
caller, callee, call address, observed/expected/resolved types, provenance,
confidence, and an explicit conflict explanation. When an argument is copied
through an intermediate function from another call result, `related_function`
records that producer and the knowledge graph links all three functions. The
ledger therefore preserves transitive return-to-argument constraints instead
of reducing the value to an anonymous ABI integer. `--json` writes the same
constraint evidence for source reconstruction or review tooling. The report
also contains deterministic replay solutions grouped by callee parameter or
return slot, including supporting call sites, category conflicts, the final
signature type, and whether replay agrees with that signature.
Return-to-argument provenance also survives same-producer SSA PHI joins;
mixed-producer joins remain unknown instead of being conflated.
For bounded indirect or virtual calls, `dispatch_domains` adds a stronger
call-site proof: candidate targets and their aligned argument/return types are
kept together, and `consistent` is true only when every target is analyzed,
non-ambiguous, uses the same canonical calling convention, and is
ABI-category compatible. Mixed pointer/scalar targets, Win64/SysV target
sets, and incomplete domains remain `not-promoted`, even if individual target
constraints have a conservative merged type. The same domain is represented
as a first-class type-constraint node in the knowledge graph. Proven outgoing
stack writes are also replayed against each candidate's callee-entry stack
offset, including the x86 call return-address bias, so shadow-space and SysV
stack arguments participate in the same proof instead of being ABI-only facts.
Those observations are also emitted as ordinary `constraints` with
`stack_argument`, caller-RSP, and callee-entry offsets; solver replay keeps
different stack slots separate.
The C++ object pass now closes the ABI loop for member functions: when a
method has a proven `this` register plus vtable, RTTI, field, or constructor
vptr evidence, its first object parameter is promoted to a layout-bearing
`struct recovered_cpp_Class *` type. The recovered fields and padding then
reach source emission and the same cross-function constraint ledger; a
demangled class name without object/layout evidence is deliberately not
enough to trigger this promotion.
That layout-bearing type also propagates through an explicit forwarded
parameter into a wrapper or ABI thunk when the target is unique; multi-target
dispatches stay in the separate domain solver and are never resolved by
last-candidate order.
For multi-target C++ dispatches, pointer category agreement is no longer
treated as sufficient: recovered class identities must match or have a
known inheritance relationship. Unrelated recovered layouts set
`type_identity_conflict` in `type_constraints.json` and remain unpromoted;
the knowledge graph preserves the same conflict reason for audit tooling.
When the caller's concrete class is unavailable, a virtual slot with several
recovered targets now keeps the complete candidate set instead of dropping the
call. It remains indirect, so the ABI/type-domain solver and source emitter
can preserve polymorphic dispatch without inventing a devirtualized target.
The same report now carries `semantic_calls`: restricted pure callee witnesses
are attached to each analyzed call edge with the canonical bit-vector
expression, target ABI-register mapping, forwarded-parameter mapping, and a
direct/proven or indirect/candidate edge status. It also records
`argument_bindings`, `composed_expression`, and `composition_complete`: only
proven constants and forwarded caller parameters instantiate formal register
variables; missing or conflicting values remain parameterized instead of being
silently promoted. This exposes cross-function semantic recovery without
silently inlining an unresolved indirect target.

The signature fixed point feeds strong ABI categories back into internal
callee declarations: a floating-point, vector, function-pointer, or
struct/union/array argument observed at a complete call site can refine a
callee's integer placeholder, while weaker integer observations never erase a
stronger category. Return-use feedback also recognizes compiler-generated x86
`TEST` flag expansion, including parity/zero/sign shifts and masks, so a
result consumed only by a conditional can converge to `bool` instead of being
misclassified as arithmetic. These upgrades remain visible in the constraint
ledger.

`recover-project` always writes this ledger and its replay solutions to
`type_constraints.json`, and copies it into the built project. Its
`recovery_report.json` counters expose total evidence, conflicts, solution
count, final-signature disagreements, and bounded dispatch-domain count. Set
`CENTRIFUGE_EMIT_TYPE_EVIDENCE=1` to additionally prepend the call-site
provenance to the corresponding recovered function bodies as safe C++ comments;
this is diagnostic only and does not rewrite an ABI based on an unresolved
constraint.

Function-boundary recovery can be carried into a generated project with
`CENTRIFUGE_EMIT_BOUNDARY_EVIDENCE=1`. The resulting `function_boundaries.json`
preserves shared-body/interior-entry evidence, normalized clone partitions,
merged-entry candidates, and proof-gated materializable split plans. Matching
source bodies receive the same evidence as comments; the analyzed function map
is never rewritten implicitly.

The same controls are available directly on `recover-project`: use
`--apply-boundary-resolutions` to feed only materializable split plans back
into whole-program analysis, `--apply-semantic-aliases` to emit one canonical
body plus ABI/type-checked forwarding wrappers for equivalent functions, and
`--emit-boundary-evidence` / `--emit-inline-evidence` to preserve the audit in
JSON and source comments. `--apply-obfuscation-proofs` applies only proven
opaque/Bogus-CF dead edges and ordinal-safe junk-instruction proofs to the
generated source. All five remain proof-gated and scoped to that
invocation; ambiguous clones, inline matches, and conflicting type constraints
are never rewritten.

Completed symbolic call exploration is also preserved in
`symbolic_call_effects.json`: each record is keyed by caller, call site, and
concrete target and retains return constants/ranges, bounded read/write sets,
symbolic address-effect expressions, unknown-write state, and the
completion/evidence tier. Set
`CENTRIFUGE_EMIT_SEMANTIC_EVIDENCE=1` to copy those target-specific effects
into recovered function provenance comments; this does not devirtualize an
indirect call without an independent target proof.

Set `CENTRIFUGE_EMIT_CPP_EVIDENCE=1` to carry recovered C++ semantic calls,
virtual dispatch sites, and runtime operations into the corresponding source
functions as provenance comments. This preserves constructor/destructor,
factory, vtable, RTTI, and exception-operation evidence without replacing an
ambiguous indirect call or inventing a source-level class declaration.

The same opt-in switch also preserves expression-level optimization provenance
in decompiled bodies.  MBA, branchless-select, sign-mask, and compiler abs
rewrites can emit `semantic-rewrite` comments naming the ordered chain of
exact fixed-width rules (joined with `|`); the default remains comment-free
and the rewrite itself is still gated by the semantic engine's canonical
bit-vector representation.

For x86-64 projects, `CENTRIFUGE_EMIT_ABI_ATTRIBUTES=1` materializes an
unambiguous recovered `win64/ms`, `vectorcall`, or `sysv64` decision as compiler
ABI attributes on declarations and definitions. `vectorcall` keeps the Win64
integer home-space model but exposes six vector argument banks instead of four;
MSVC/clang-cl declarations use `__vectorcall`, while GNU/Clang output keeps a
compilable empty-attribute fallback. Ambiguous functions remain unqualified;
the default remains off for source compatibility with hosts that cannot express
a foreign ABI.

The same opt-in materializes x86-32 `fastcall`, `stdcall`, and `thiscall`
declarations when their evidence is unambiguous. MSVC uses the native keywords;
32-bit GCC/Clang uses the corresponding function attributes, while non-32-bit
hosts keep empty fallbacks so generated source remains compilable for review.

Indirect call sites additionally retain one ABI hypothesis record per bounded
target, including the target-local convention, ABI confidence, ambiguity flag,
and provenance. Mixed x86-64 callers also retain caller/target register
mapping, an explicit ABI-mismatch flag, observed forwarded adapter evidence,
and the target's required Win64 32-byte home-space size. A `vectorcall` target
is treated as Win64-like for home-space and integer-register evidence but remains
distinct from plain `win64`, so vector-argument ABI mismatches are not silently
accepted. Call sites now also
record the proven caller-side stack reservation immediately before the call;
`shadowSpaceObserved` is set only when that reservation reaches 32 bytes, so
the report distinguishes a target requirement from materialized home space.
The call-site ledger also retains outgoing stack writes that survive a
cross-basic-block must-dataflow join, with their caller-RSP offset, width,
write address, and constant value when known. Overlapping writes are tracked
byte-wise and reassembled only when the final contiguous range is must-written;
multi-instruction ranges keep zero provenance when no single write owns every
byte. Target-local evidence filters them using the target ABI's stack-argument
start. The home-space field is a requirement, not proof that the caller
materialized it. Type-constraint
confidence combines dispatch confidence with that target ABI confidence;
ambiguous indirect targets are labeled in the constraint source instead of
being silently forced into the caller's ABI.

`analyze-all` prints the same ABI-adapter facts for calls that cross a mixed
ABI or require Win64 home space: caller-side reserved bytes, target-required
home bytes, and whether the reservation was materialized at the call site.

Computed indirect calls and jumps also use a bounded register value-set across
basic-block boundaries. A target loaded in a predecessor and consumed by a
later `call/jmp reg` is promoted only when every incoming path supplies a
bounded value; joins with an unknown path stay unresolved. Proven computed
`BRANCHIND` sets are retained in the public symbolic-target ledger and cache,
so source-CFG/jump-table reconstruction does not require symbolic exploration
to be enabled. A complete static set may upgrade an earlier same-site observed
subset when it covers that subset; conflicting target sets remain incomplete.
Complete finite sets are then rendered as auditable source-level `switch`
dispatches with the recovered case targets.

The library API `rankCallingConventionHypotheses` can compare Win64 and
System-V register/stack layouts for detached x86-64 functions. It scores
leading ABI argument order, stack-slot access, variadic traversal, and hidden
sret shape, and marks close results ambiguous instead of silently binding a
prototype to the wrong ABI. AAPCS64 handling also keeps the indirect aggregate
return buffer in `x8` separate from the visible `x0..x7` argument sequence,
preserving its SSA provenance when the physical pointer is hidden in the
recovered signature. The same model accepts loader labels such as `arm64ec`
and `aarch64-windows`, so Windows ARM64-family images do not fall back to the
generic four-register layout.

x86-32 ABI modeling is also explicit: cdecl and stdcall expose stack-only
parameters, fastcall maps the first two integer arguments to ECX/EDX, and
thiscall maps the object pointer to ECX. The decoder's shared eight-byte
register storage slots are kept separate from the 32-bit ABI view width, so
stack bias, parameter types, and hidden-return checks do not silently inherit
x86-64 assumptions. AAPCS32 is modeled explicitly as r0-r3 with a 32-bit
stack/frame basis and evidence-gated r0 hidden aggregate-return recognition;
the recovered signature keeps the physical result pointer separate from the
logical void return.

RISC-V ILP32 is also distinguished from LP64: the a0 hidden aggregate-return
evidence is retained explicitly, and recovered live-in/result-buffer pointers
remain 32-bit even though the decoder stores architectural registers in the
same normalized offset bank.

Raw x86-64 analysis enables this ranker per function automatically. A decisive
winner is used to build that function's SSA and call-site argument map; close
matches keep the conservative native order and are marked ambiguous. Use
`CENTRIFUGE_ABI_HYPOTHESES=1` to enable the same per-function ranking for a
non-raw image. `analyze-all` reports the selected ABI, confidence, and
ambiguity state, and project/body emission follows the selected function ABI.

Indirect calls retain bounded concrete target sets with confidence and
provenance. Constant/computed targets and recovered C++ vtable dispatches feed
the call graph, Mod/Ref pass, import prototype recovery, and cross-function
type constraints. When a function body is emitted, static/type candidates are
preserved as `/* bounded indirect call candidates: ... evidence=... */`
comments; they are not silently promoted to a complete dispatch proof. Only a
complete symbolic replay (`SymIndirectSiteInfo::provenTarget`) or an
independent virtual-call proof may force a unique target into a direct source
call. A complete multi-target `CALLIND` domain is also rendered as a
target-value `switch` when every target resolves to a symbol and all recovered
callee signatures have the same ABI shape; unknown symbols, mixed signatures,
and incomplete exploration remain ordinary function-pointer calls. Incomplete
symbolic exploration follows the same conservative rule and retains its
observed targets as evidence.
The parallel `recover-project` emitter consumes this same frozen ledger and
the recovered virtual-call map, so generated source no longer loses proven
indirect calls or C++ virtual devirtualization merely because it is emitted
in batches. Complete multi-target symbolic jumps are also supplied as bounded
jump tables to that path; incomplete sets remain annotated candidates.

`cpp-types` also decodes MSVC x64 RTTI when the image contains a vftable
symbol: the Complete Object Locator, Class Hierarchy Descriptor, Base Class
Descriptors, PMD displacements, and vtable groups are retained as evidence.
That recovers fixed multiple-inheritance subobject offsets and computes object
size/alignment from complete fixed-base extents, including explicit MSVC
`vbptr` storage. MSVC `vbtable[vdisp]` entries and Itanium vtable-relative
virtual-base slots are resolved when the corresponding ABI table is present;
stripped MSVC table symbols can also be recovered from constructor stores at
`this + PMD.pdisp`; otherwise the dynamic base remains conservative with its encoded evidence,
alongside the existing Itanium RTTI and STL pattern recognition. If an Itanium
offset slot is unavailable, uniquely matching secondary vtable groups can
disambiguate multiple unresolved virtual bases by exact slot fingerprints or
by a fully populated named same-slot override shape; an `offset-to-top` value
then supplies the object offset with separate provenance. A one-to-one group
without either fingerprint remains dispatch evidence only and keeps the
layout offset unknown.
Ambiguous or positive-offset matches remain conservative and do not invent an
offset. Unresolved or malformed
RTTI remains a candidate rather than being turned into a guessed class layout.
STL recovery records the provenance of exact demangled patterns separately
from stripped candidates.  When RTTI is absent, patterns such as
`std::vector-like`, `std::optional-like`, `std::expected-like`,
`std::basic_string_view-like`, `std::span-like`,
`std::variant-like`, `std::function-like`, `std::array-like`,
`std::tuple-like`, `std::list-like`, and `std::deque-like` are emitted only
when their member family and object shape
agree (for example `size/data/begin` plus mutation methods and three
contiguous pointer-sized fields for a vector).  The source, confidence, and
explanation are available through `inferCppLibraryPattern`, while recovered
classes retain the same provenance through `CppClassInfo` and `cpp-types`
output.  These `*-like` labels are intentionally not treated as exact
standard-library types.
Hash containers receive a separate `std::unordered-container-like` candidate
when `find/insert/erase` is accompanied by bucket or load-factor policy
methods; this is kept distinct from the ordered-associative fallback.
Stripped deleting destructors are also promoted only when a known vtable write
and an ABI-named deallocator occur in the same function; a lone `free` call
remains an ordinary deallocation candidate.
For stripped polymorphic classes without a named deallocator, a same-offset
derived-vptr followed by its direct-base vptr is also retained as ABI
`LIFETIME` evidence and promoted to a complete-destructor role.  The method
and its field observations remain owned by the derived class; a lone vptr
store is still treated conservatively as constructor evidence.
For source reconstruction, `CENTRIFUGE_EMIT_EXCEPTION_STRUCTURE=1` or the
typed API/CLI `emitExceptionStructure` / `--emit-exception-structure` can
render the narrow proven shape of one complete protected region with one
returning typed landing pad as `try { ... } catch (...) { ... }`; complete
multi-handler regions preserve one ordered catch arm per landing pad. The RTTI
address stays in a provenance comment because the binary may not contain a
recoverable C++ type declaration. Incomplete, cleanup, mixed, or shared-tail
regions remain labelled CFGs.
When the C++/RTTI recovery has an unambiguous `type_info` identity, generated
source provenance also retains `type_name=...` next to the RTTI address. This
does not invent a catch declaration when the recovered project only has a
layout shell.
Generated projects preserve that recovered layout in `recovered_types.hpp`:
non-overlapping field ranges are materialized with explicit padding, while
base/vptr/vbptr offsets and ABI size/alignment remain visible in the generated
source. Overlapping or incomplete observations use an exact-size byte shell so
the source model cannot silently change the binary ABI. The same header now
exports read-only `recovered_base_layout`, `recovered_vtable_slot`, and
`recovered_virtual_override` arrays for ABI-resolved bases, vtable groups,
slot targets, offset-to-top values, and overrides; unresolved or multi-
candidate facts retain explicit sentinel values/comments rather than guessed
inheritance or fabricated offsets.

## Architecture

```
src/cli/main.cpp        CLI front end
src/loader.cpp          format dispatch (magic sniffing)
src/loader_elf.cpp      ELF32/ELF64 loader (segments, sections, symbols)
src/loader_pe.cpp       PE32/PE32+ loader (sections, imports/delay imports,
                         exports, resources, unwind data, real entry point)
src/disasm.cpp          Disassembler abstraction + builtin backends
src/disasm_x86.cpp      hand-written x86 / x86-64 decoder
src/disasm_riscv.cpp    hand-written RV32I/RV64I + M + C decoder
src/pcode.cpp           p-code IR (varnodes, ops, interpreter)
src/sleigh.cpp          SLEIGH-lite: spec parser, pattern matcher, p-code emitter
src/cfg.cpp             CFG construction + iterative dominators
src/midir.cpp           verified SSA MidIR + object/range alias analysis
src/highir.cpp          structured AST (loops, switch, irreducible SCCs)
src/cpp_recovery.cpp    C++ object graph: Itanium/MSVC RTTI and vtables,
                         this/vptr propagation, PMD-based multiple/virtual
                         inheritance, methods, fields/layout, lifetime,
                         runtime operations, Itanium substitutions, STL
                         patterns, member pointers, thunks, cross-module merging
src/program_graph.cpp   unified functions/types/classes/objects/calls graph
src/project_recovery.cpp recompilable C++/CMake project and report generation;
                         function bodies render in dependency waves on a
                         worker pool (bidirectional constraint relaxation)
src/semantic_coverage.cpp executable-image ISA semantic coverage audit and
                         constructor-level proof inventory (empty
                         constructors remain unproven; exception guards do
                         not count as instruction semantics)
src/function_recovery.cpp function-boundary evidence, cross-function links,
                         and normalized clone-shape audit
src/ir.cpp              function SSA, data-flow types, ABI signatures,
                         optimizer, exception edges, jump tables; hosts the
                         pipelined multicore analysis loop (positional
                         retirement + prefetch-frontier emulation)
src/calling_convention.cpp ABI facts plus ranked Win64/System-V hypotheses
                         with conservative ambiguity handling
src/decompile.cpp       C decompiler (expression reconstruction, stack
                         frames, calls, proof-gated if/switch/return
                         structuring)
sleigh/riscv64.slaspec  RISC-V RV64IMC language module (incl. compressed)
sleigh/x86-64.slaspec   x86-64 language module (common integer + SSE subset)
sleigh/aarch64.slaspec  AArch64 language module, generated by
                         suite/tools/gen_aarch64_spec.py and verified against
                         llvm-objdump by suite/tools/verify_aarch64_spec.py
src/analysis.cpp        function discovery pass
tools/make_samples.cpp  C++ test-binary generator (no Python, no assembler)
include/centrifuge/*.hpp  public API
```

## Windows large-PE benchmark gates

The opt-in benchmark is pinned to the official Blender 4.2.0 Windows x64
portable archive and verifies its SHA-256 before extraction:

```powershell
$blender = .\tests\fetch_blender_windows.ps1
cmake -S . -B build-blender `
  -DCENTRIFUGE_BLENDER_WINDOWS_BINARY="$blender"
cmake --build build-blender --config Release
ctest --test-dir build-blender -C Release -R blender_windows --output-on-failure
```

Krita 6.0.3 can be enabled as a second large Windows PE/DLL recovery gate.
Point CMake at the verified `libkritaui.dll` from the official portable
archive; Blender and Krita may be tested together and produce separate JSON
reports:

```powershell
$krita = .\tests\fetch_krita_windows.ps1
cmake -S . -B build-large `
  -DCENTRIFUGE_BLENDER_WINDOWS_BINARY="C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" `
  -DCENTRIFUGE_BLENDER_WINDOWS_MANIFEST=tests/blender_windows_manifest_5_2.json `
  -DCENTRIFUGE_KRITA_WINDOWS_BINARY="$krita"
cmake --build build-large --config Release
ctest --test-dir build-large -C Release -L "blender|krita" --output-on-failure
```

This gate checks large-PE loading, recovery, C++ project generation,
compilation, linking, and verifier execution. The recovered project
preserves the PE import/DLL inventory, exact initialized global-data
regions, individual resource payloads, and a callable wrapper for
`AddressOfEntryPoint`. The pinned Blender fixture requires zero unresolved
code-generation markers. Its JSON report keeps
`semantic_equivalence_verified` false until Blender startup/render trace
replay is implemented; a successful compile is not treated as behavioral
equivalence.

`recover-project` emits `imports.json`, `globals.json` plus
`data/globals.bin`, `resources/index.json` plus exact resource payloads,
`entrypoint.json`, `type_constraints.json`, and `recovered_metadata.hpp/.cpp`,
`function_boundaries.json`, `symbolic_call_effects.json`, `vm_ir.json`, and
`exceptions.json`, and `cpp_types.json`, in addition to
recovered function sources and the program knowledge graph.

`source_cfg.json` is emitted for every project with `enabled=false`. Pass
`--source-cfg` to rebuild the selected functions through the proof-gated
HighIR layer and record canonical blocks, source nodes (`if`/`switch`/loop/
`try`/landing-pad/irreducible/goto), conditions, jump targets, and exception
classification, including unwind metadata kind, cleanup evidence, RTTI,
catch-object adjustment, and parent-frame adjustment. Structured switch nodes
also carry machine-readable `region_proof` and address witnesses for recovered
jump tables, strict compare chains, and single-entry linear case bodies.
Unproven
restructurings remain explicit CFG data rather than being silently rewritten.

`cpp_types.json` is the lossless C++ recovery view: it preserves ABI selection,
class identity, fields and offsets, base-class PMD/vbase evidence, vtable
groups and slots, virtual overrides, member methods and constructor/destructor
roles, object lifetime events, virtual-call targets, semantic constructor/
destructor calls, RTTI/runtime operations, and per-item confidence/evidence.
It is intended for re-lifters and source emitters that need stronger structure
than generic knowledge-graph edges while retaining uncertainty explicitly.

The generated `functions.json` is the per-entry ABI ledger. In addition to
calling-convention facts it links C++ ownership, method roles, virtual slots,
`this`/return adjustments, STL pattern provenance, and function-local proof
counts for flattening, proven Bogus-CF, and proven junk instructions. The
`indirect_control_flow.json` ledger classifies each dispatch as
`single-target`, `finite-domain`, or `unresolved`; `proven_target_address` is
populated only for a complete unique-target proof. `vm_ir.json` preserves
opcode aliases through `alias_opcodes`, so shared custom-bytecode handlers do
not get mistaken for distinct operations.

`recompile <output-dir> [abi] [max-functions] [--compiler name]
[--force-recover] [--run]` closes the loop end to end: it recovers the
project (or reuses an existing one), auto-detects a toolchain
(`clang++`/`g++`/`cl` direct, CMake as fallback; override with
`CENTRIFUGE_RECOMPILE_COMPILER`), compiles and links the generated C++17
into `recovered_verifier.exe` next to the sources, and optionally runs it.
The `recompile_roundtrip` CTest gate rebuilds `tests/crackme_argv.exe`
from its recovered sources; the DivaMegaMix case study below was rebuilt
the same way (200/200 functions, 0 unresolved markers, 115 KB executable
via CMake+MSVC). Emission is toolchain-portable: no GCC-only builtins
(`recovered_clz64` / `recovered_ctz64` / `recovered_popcount64` /
`recovered_parity32` helpers), `NOMINMAX` before `<windows.h>`, CRT-name
collision renaming, and `recovered_bits()` for integer/pointer return
folding.

Partitioned MemorySSA assigns independent versions to proven-disjoint
stack, global, heap, parameter, and aggregate-field locations.
`analyze-all` computes local Mod/Ref summaries and propagates them to a
fixed point over the call graph, including recursion.

The cross-platform quality benchmark is manifest driven. Replace the
default manifest with a larger Linux/Windows corpus without changing the
runner:

```sh
python tests/quality_benchmark.py --centrifuge build/centrifuge \
  --source-dir . --manifest tests/benchmark_manifest.json \
  --output quality-benchmark.json
cmake -S . -B build-corpus \
  -DCENTRIFUGE_BENCHMARK_MANIFEST=/path/to/large-corpus.json
```

The benchmark runner also accepts recursive Linux/Windows corpus globs and
a previous JSON baseline. Regressions in typed output, unresolved
operations, decode failures, or empty semantics fail the run:

```sh
python tests/quality_benchmark.py --centrifuge build/centrifuge \
  --source-dir . --manifest tests/large_corpus_manifest.example.json \
  --baseline previous-quality.json --output quality-benchmark.json \
  --timeout 300
```

## Case study: DivaMegaMix.exe (402 MB, protected game executable)

Beyond the pinned benchmark fixtures, Centrifuge was run end-to-end against
a 402 MB, entry-obfuscated Windows game executable (PE32+, imagebase
0x140000000, 15 sections including a 368 MB `.code`, 54,071 functions
discovered, 439 imports, no symbols outside imports). Measured discovery
sources: unwind data 45,865, direct-branch targets 7,766, symbols 439,
entry point 1. The unwind-driven majority is why the one large section
without unwind records needed its own seed.

Per-section coverage, and the question of which bytes belong to the game
rather than to the protector, are written up in
`docs/recovered-project.md`: the unpacked implementation in `.bss` is 93.3%
covered with about 15 KB statically unreferenced, while `.code` (368 MB)
and `.didata` are the protector's own code by two independent markers:
they carry no unwind tables, their calls are incoherent when read linearly,
and `.didata`'s calls never touch `.bss`.

- The packed entry stub (0x163D7D020, one-shot page-touch loop jumping to
  0x159E9F870) decompiles to 58 readable lines in ~2.4 s. The loader behind
  it is garbage-instruction-obfuscated (`CMOVS RBP, R14; JMP RBP`) and
  references runtime-decrypted pointers below the imagebase, so static
  analysis stops there. The symbolic executor explores the entry path (31
  pruned states) and classifies it as a dynamic loader.
- An embedded MD5 (ROL 12/17/22/7 schedule, 0x242070DB constants) is
  recovered as a fully structured ~650-line do-while C function.
- Two scalability defects found only on this target were fixed:
  `Semantics::canon` is now memoized (emitter-time per-instruction cost on
  huge basic blocks grew as 2^(n/7) — 55 s at instruction 119, 0.45 s for
  the whole block after the fix), and `vzeroupper`/zero-lane
  `SIMD_INSERT` runs coalesce into a single `recovered_zero_lanes` call
  instead of one nested insert per byte.
- `recover-project win64 200` emits a compilable C++17 recovery project
  (200/200 functions, 0 unresolved markers, imports/globals/resources/image
  regions + knowledge graph); all four generated TUs compile cleanly with
  Clang (`-std=c++17`).

Code behind runtime-decrypted pointers cannot be analyzed statically until a
runtime snapshot supplies the bytes. The emulator now exposes
`materializeEmulatedCode(program, result)`: it patches captured executable
pages in a copied `Program`, promotes existing mappings to RX, and adds new
runtime code pages as executable blocks. The returned program retains loader,
symbol, and unwind metadata and can be passed directly to `CfgBuilder`,
`ProgramAnalysis`, `vm-audit`, or project recovery. Ordinary data writes are
never promoted automatically, and pages not captured by the emulator remain
unproven.

The emulator also exposes bounded `controlTransfers` evidence (or CLI
`--trace-edges`) with concrete source/target PCs and classifications for
fallthroughs, conditional edges, calls, returns, and indirect transfers.
Observed indirect targets remain incomplete evidence unless a separate
coverage/completeness proof promotes them to a jump table.
The public `observedJumpTables(result)` adapter performs that grouping and
deduplication while keeping `provenComplete=false`, so a caller can combine
runtime targets with the static jump-table and symbolic-replay paths without
silently upgrading a partial trace.
`ProgramAnalysis::build` accepts the resulting vector as an optional runtime
hint: executable targets become analyzed function seeds and the hints enrich
their CFGs. Only a caller-supplied `provenComplete=true` table is allowed to
widen source-level switch reconstruction.

A full-scale `recover-project` run against the complete discovered set
(288,196 selected functions, ~26x the 200-function case study above) is in
progress with the pipelined multicore build; the analysis phase alone uses
about an order of magnitude more CPU than the serial path on the same
hardware. Intermediate `[pipe-profile]` lines on stderr report retired /
in-flight / selected counts and per-stage CPU time.

### Tools for this target

The repository holds many one-off scripts; these form the working
pipeline. `docs/recovered-project.md` is the write-up they feed.

- `tools/overlay-capture.py` — required first step. The packer writes
  module addresses and table entries into reserved holes at run time and
  the image carries no relocations, so a tree built from the file alone
  reads zero where the process saw a pointer. This rewrites
  `data/image.bin` from the capture and writes
  `include/recovered_modules.inc`.
- `tools/verify-recovered.ps1` — completeness metrics and build result,
  with a meaningful exit code.
- `tools/check-livein-nonvolatile.py` — finds emitted functions whose
  result could depend on an incoming callee-saved register, and tests a
  sample by emulation.
- `tools/doc-duplicate-sentences.py` — fails when a long sentence appears
  twice (a splice-edit error).
- `tools/self-test.ps1` — runs every checker above against a deliberately
  broken input and requires it to fail, so a broken checker is detected.
- `tools/finish-recovered.ps1` — overlay, clean configure, build,
  independent audit and completeness metrics in one command; `-Deep` adds
  the strict-C++ check, the defect-oriented warning scan, the dead-save
  report and the landmark check.
- `tools/canary-partial-tree.ps1` — the same checks on a tree that is
  still being generated, so a scale-related fault surfaces before a long
  run ends.
- `tools/string-xref.py` — maps the game's strings to the code that
  references them, and with `--verify-tree` checks that the emitted C
  still names those addresses.
- `tools/measure-call-direction.py` — counts where the game's calls land,
  which is how the game/protection split is measured.
- `tools/prune-dead-flag-saves.py` — removes flag saves nothing reads;
  21,434 lines on a 5,000-function tree, verified by rebuilding.
- `tools/job-status.ps1` — reports live recovery jobs from the process
  table (PID files can hold a zero; `Get-Process -Id 0` returns the Idle
  process). Also reports whether a run is bounded and how many files it
  has written, since a run writes nothing until its emission phase.
- `tools/clean-intermediates.ps1` — reclaims disk from finished trees;
  derives its keep-list from live jobs' command lines, reports before
  deleting, requires `-Apply`.
- `tools/audit-doc-numbers.py --summary` — lists where each figure in the
  summary also appears in the body, to catch summary/body drift.
- `tools/update-doc-toc.py` — keeps the write-up's contents list current.

Toolchain note: this work was built and verified with MinGW g++ 16.1.0 on
Windows. The Clang result quoted above predates the current pipeline and
was not reproducible on this machine (no Clang installed); treat the g++
numbers as the current ones.

## Validation

- SLEIGH-lite RISC-V spec: real compiler output (fib recursion, array
  loops, stack frames) — 0 mismatches vs objdump, including compressed
  instructions.
- x86-64 spec: notepad.exe vs objdump — every decoded instruction
  byte-exact, 0 false positives (~50% coverage; sweep stops at uncovered
  long-tail forms).
- **Decompiler round-trip** (`tests/roundtrip.py`): recompile emitted C for
  RISC-V fib/sum_array and compare test vectors with the original C.
- **x86 CPU round-trip** (`tests/x86_roundtrip.py`): execute original
  x86-64 instruction fixtures and recompiled native output at `-O0`,
  `-O2`, and `-O3`. Compare return values and all eight bytes of an
  aligned memory buffer, covering signed/unsigned branches, preserved
  comparison flags, byte/word/dword stores, partial-register writes,
  32/64-bit shifts with boundary counts and negative operands,
  8/16/32/64-bit carry/overflow, ADC/SBB, INC preserving carry,
  CMOV/SETcc, signed loads, LODSQ return values after implicit register
  writes, and memory XCHG/XADD/CMPXCHG (both comparison outcomes). When
  objdump is available, also compile seven leaf functions at `-O2` and use
  their machine code as independent oracles for the emitted C++17.
  Requires an x86-64 host and executable-memory allocation. Passing finite
  vectors is regression evidence, not a proof of whole-program equivalence
  for Blender or Krita. Recompiled C++ enables `-ftrapv` to expose
  accidental signed arithmetic introduced by integer promotions (including
  16-bit multiplication), and treats invalid constant shift counts as
  compilation errors. This is not a replacement for a complete
  undefined-behavior sanitizer.
- `tests/test_sleigh.cpp`: spec disassembly + p-code interpreter semantics.
- `tests/test_x86_flags.cpp`: Intel SHA-1/SHA-256, AES/VAES, GFNI affine
  and inverse-affine, PCLMUL/VPCLMUL hardware/reference vectors; CPUID,
  CPL, CR0/CR4/XCR0 #UD/#NM/#GP/#MF gates; x87 exception and
  precision-control boundaries.
- `semantic-coverage` prints both executable-image coverage and a
  constructor proof inventory. Empty declarations are never counted as
  proved merely because an exception guard exists; the current unproven
  count is expected to decrease as long-tail encodings receive shared
  providers and vectors.

## Repository screenshot

![Reviewcentrifuge private repository screenshot](docs/reviewcentrifuge-repo.png)

