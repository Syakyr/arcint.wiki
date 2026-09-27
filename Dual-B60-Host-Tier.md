# Dual-B60 + system RAM for Qwen3.8-Flash-Next — feasibility

**Status: not started. Charter only — no measurement has been done on this question.**
Opened 2026-09-27. Owner: operator. Card window required; B60 is spun down until 2026-09-28.

## The question

Can **2× Arc Pro B60 + system RAM** run Qwen3.8-Flash-Next in the shape
[DominikBucko/qwen38-flash-next-2x3090](https://github.com/DominikBucko/qwen38-flash-next-2x3090)
uses for 2× RTX 3090 — and specifically: **can it beat the Strix Halo boxes already on the bench?**

This is the `sub4bit-vram-kernel` mechanism (routing-aware expert execution: GPU LRU
cache, compute only the routed experts) applied to a two-card host-tier topology.
It is **not** a new campaign so much as a concrete deployment shape for one that
already exists.

> **Read the campaigns from `qfndev`, not `main`.** As of the v0.5.0.1 parity
> merge, upstream's `main` carries no `docs/campaigns/` at all — the dated record
> lives on `qfndev` (their commit `00340b8`). See *Doc-location warning* below.

## Reference point: the 2×3090 build — `measured-there`

Their headline, same request, `fast-256k` profile:

| shape | first token | input tok/s | decode tok/s |
|---|---|---|---|
| 131,072 in + 2,048 out | 47.6 s | **2,752** | **104.5** |
| full 260,096 in + 2,048 out | 98.0 s | **2,654** | **103.1** |

Architecture (from their README, `measured-there`):

- **~60 GB expert weights + 51.2 GB FP8 PLE/ngram table live in system RAM.**
  Full expert set kept; nothing pruned. Weights are W4A16 (Intel AutoRound) + FP8 PLE.
- **LRU-caches active experts onto the GPUs.**
- **MTP3 drafter** recovers decode speed; the target still verifies every token.
- Serving is a pinned **vLLM** build plus their patches — *not* a custom engine.

The mechanism that actually made it work, in their words:

> **Streamed prefill staging.** Each layer's cold experts are copied to the GPU by
> DMA **one or two layers ahead** of large prefill chunks, then the unchanged expert
> GEMM runs from VRAM. **No host stalls between steps**, so async scheduling now
> overlaps input preparation with GPU work.

Plus: P2P all-reduce, a skinny GEMM decode kernel, a smaller MTP draft vocabulary,
and kernel caches that persist between starts.

Their own caveat, which matters more than the headline:

> **Decode speed depends on free RAM.** … With another job filling RAM, the same
> profile gave 91–95 tok/s at full context.

And their host: **8×16 GB DDR4-3200, all eight memory channels populated.**

## Hardware envelope — `verified-spec` (this session, from vendor docs)

| | VRAM | Bus | Bandwidth |
|---|---|---|---|
| **Arc Pro B60** (×1) | 24 GB GDDR6 | 192-bit | **456 GB/s** (Intel datasheet) |
| **2× B60** | 48 GB | 192-bit each | **912 GB/s** aggregate card-side |
| **Strix Halo** (Ryzen AI Max+ 395) | 128 GB unified LPDDR5X-8000 | 256-bit | **256 GB/s** theoretical (~215 GB/s measured under load, third-party) |
| **2× RTX 3090** (reference) | 48 GB GDDR6X | — | ~936 GB/s each card-side |

**The trap in this table:** card-side bandwidth is not the constraint. In a
host-tier design the constraint is the **host→VRAM hop** (PCIe) and the **host RAM**
feeding it. The B60's 456 GB/s is irrelevant if the hop delivers a fraction of it.

## The bandwidth model — where the argument actually lives

Three numbers decide this, and **we have measured none of them on this box**:

1. **Host RAM bandwidth available to the staging path.** The 3090 build leans on a
   fully-populated multi-channel DDR4 box. Our B60 host's channel count, population
   and speed are **unrecorded** — measure first, because a 2-channel host kills the
   design before any kernel is written.
2. **Host→VRAM DMA bandwidth per card, and whether it overlaps compute.**
   Unmeasured here. This is the single most important number.
3. **Expert page size × miss rate**, which converts the above into seconds per token.

### Why our existing negative verdict does not settle this

`nvme-direct-expert-tier` concluded:

> arcwell DMAs NVMe→VRAM at 2.91 GB/s but 1.125 ms/expert, so it **pays as bulk
> residency and loses as a miss handler**.

That is a measurement of a **synchronous miss** — the engine stops and waits. The
3090 build's whole trick is that **it never takes a synchronous miss during
prefill**: staging runs one or two layers ahead, so the hop latency is hidden behind
the previous layer's GEMM.

So the two findings are not in conflict. Ours says *"a blocking host hop loses."*
Theirs says *"don't block."* **The open question is whether arcint's execution model
can issue the copy ahead of the consumer**, which is a scheduling question, not a
bandwidth question.

Evidence class: `measured-here` (our verdict) vs `measured-there` (their trick).
The synthesis is **hypothesised, unmeasured.**

## What arcint needs vs what it has

| need | arcint status | evidence class |
|---|---|---|
| Routing-aware expert execution (compute only routed experts, GPU LRU) | `sub4bit-vram-kernel` — the campaign that exists for exactly this | `code` (campaign on qfndev) |
| Sub-4-bit expert bodies with in-kernel dequant | same campaign; the fusion matcher is the blocker | `code` |
| Host compute tier for offloaded experts | `moe_cpu_expert` exists; v0.5.0.1 shipped CPU-tier decode work (patch 0068: Flash-Next expert decode step **15.3 → 0.97 ms** on CPU) | `code` + `measured-there` |
| PLE table off host | v0.5.0.1 line carries **PLE-disk: 26.82 GiB → 2.884 MiB** resident | `measured-here` (prior session, PR #1 notes) |
| Async / prefetched expert staging ahead of the consumer | **unknown — this is the crux** | unmeasured |
| 2-card P2P / split execution | **unknown** | unmeasured |

### Our current B60 numbers to beat — `measured-here`

- **arcint + MTP: 31.8 t/s** vs **llama.cpp sycl: 22.3 t/s** (2026-09-24, single B60)
- Context ceiling **126,672** with MTP resident on one card
- v0.5.0.1 native route (their measurement, other hardware): 35B prefill
  12.5 → ~960 t/s, decode ~20 → 28 t/s; Flash-Next 48-layer prefill 1.04 → ~15 t/s

**The honest framing:** their 104 t/s decode is on a 2-card + 128 GB host with a
different engine (vLLM) and a different quantisation artifact (W4A16+FP8 PLE).
Comparing our 31.8 t/s to their 104 t/s is not a like-for-like gap — it is a
different point in a design space. The question is not "can we hit 104" but
**"does adding a second B60 plus host-tier staging beat a single B60, and by how
much, on our engine."**

## Open questions (answer in order — each can kill the design cheaply)

1. **Host RAM topology and achievable bandwidth.** Channels, population, speed,
   and GB/s actually achievable from a pinned streaming read. *Cheapest kill.*
2. **Host→VRAM DMA rate per B60, and can it overlap a GEMM?** Pin a buffer,
   async-copy it while running a kernel, measure both with and without overlap.
3. **Does arcint's execution model permit staging ahead of the consumer at all?**
   Read the dispatch path. If the engine is synchronous by construction, this is
   an engine change — and the `research-hybrid-expert-execution` note already
   warns that the *good* prior-art answer was "a plugin change, not an engine
   change." Verify which one this is **before** committing.
4. **Expert page size and miss rate at our routing ratio** (Flash-Next activates
   10 of 512 experts per token).
5. **Does 2× B60 help, or is one card + host tier the better shape?** Their
   P2P all-reduce win suggests multi-card matters for their batch shape; ours may
   not have the same batch shape.

## Proposed gate

Deliberately modest, because the mechanism question dominates the speed question:

> **Dual-B60 host-tier is viable if** a 24 GB-card pair serving Qwen3.8-Flash-Next
> at the reference routing ratio sustains **≥ 1.5× the single-B60 decode rate**
> (i.e. ≥ ~48 t/s on our current 31.8 t/s baseline) at ≥ 128k context, with
> §3.4 history-independent greedy output preserved.
>
> **Close as a verdict (negative) if** Q1 or Q2 shows the host path cannot deliver
> the staged bytes faster than the card consumes them — record the measured
> crossover and stop.

A negative with a measured crossover is a closed campaign. A number without the
crossover is not.

## Invariants

DESIGN §3.4 (history-independent greedy output) and §3.8 are non-negotiable.
Speculation stays greedy-only (already learned the hard way on the B60 leg).
One card window at the end, not many along the way. `docs/sop-card-window.md`
first — sampler before the leg, card identity by PCI id (DRM numbering is
**inverted** vs OpenVINO), zombie sweep by pid.

## Doc-location warning

The v0.5.0.1 parity merge (PR #3) **deletes `docs/campaigns/` from `main`** —
45 files under `docs/`, including all 21 campaign documents, because upstream
moved the dated record to `qfndev` (their `00340b8`: *"main carries the current
state; the dated record stays on qfndev"*).

Consequences for anyone working from `main`:

- `docs/campaigns/README.md` — the RTFM mandate's first step — **does not exist on `main`**.
- The campaign documents **do** exist on `upstream/qfndev`, and are **newer** than
  the copies our `main` had (verified: content differs, not a pure move).
- `AGENTS.md` / `CLAUDE.md` still instruct reading `docs/campaigns/`. On `main`
  that path is empty. **Read them from `qfndev`.**

## What to measure when the B60 is back

Nothing here requires the model. Q1 and Q2 are microbenchmarks and should be done
**before** any arcint run:

1. `numactl --hardware`, DIMM population, and a pinned streaming-read bandwidth test on the B60 host.
2. Host→VRAM pinned-buffer async copy rate, alone and concurrent with a GEMM.
3. Only then: the arcint staging question (Q3), which is a code read, not a run.

## Evidence classes used on this page

- `measured-there` — the 2×3090 repo's own numbers and mechanism
- `measured-here` — our B60 leg (2026-09-24), our nvme-direct-expert-tier verdict, the PLE-disk figure
- `verified-spec` — Intel/AMD vendor datasheet figures, looked up 2026-09-27
- `code` — arcint campaign documents on `qfndev`
- **hypothesised** — the synthesis that overlap rescues the host hop on *our* engine. Unmeasured. Do not build on it until Q1–Q3 are answered.
