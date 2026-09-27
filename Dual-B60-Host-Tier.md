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

## Hardware envelope — `verified-spec` unless marked

### Cards

| | VRAM | Bus | Bandwidth |
|---|---|---|---|
| **Arc Pro B60** (×1) | 24 GB GDDR6 | 192-bit | **456 GB/s** (Intel datasheet) |
| **2× B60** | 48 GB | 192-bit each | **912 GB/s** aggregate card-side |
| **Strix Halo** (Ryzen AI Max+ 395) | 128 GB unified LPDDR5X-8000 | 256-bit | **256 GB/s** theoretical |
| **2× RTX 3090** (reference) | 48 GB GDDR6X | — | ~936 GB/s each card-side |

### The B60 host — `operator-supplied` (2026-09-27)

**EPYC 7402 (Milan) on a Huananzhi H12D-8D, 8× 32 GB ECC DDR4-3200 = 256 GB.**

| | value | why it matters |
|---|---|---|
| Memory channels | **8, fully populated** | 8 × 25.6 = **~204.8 GB/s** theoretical host bandwidth |
| Realistic streaming (Milan, 8ch) | ~75–85 % of peak → **~155–175 GB/s** | the actual host-tier ceiling; **measure, don't assume** |
| RAM capacity | **256 GB** | **double** the 3090 reference's 128 GB |
| PCIe (CPU/board) | **Gen4, 128 lanes** (EPYC 7402) | the platform is Gen4; there is no Gen5 on this combo |
| **B60 link as it actually runs** | **PCIe 4.0 × 8** | the card is **x8 Gen5-capable**, but this CPU/board drops it to **Gen4** |
| **Host→VRAM per card** | **~15.75 GB/s theoretical** (8 × 16 GT/s × 128/130), **~13–15 GB/s practical DMA** | **this is the binding constraint on the whole design** |
| Host→VRAM, 2 cards | ~31.5 GB/s aggregate | and that is the *ceiling for both cards at once* |

> ⚠ **Correction (2026-09-27, operator).** An earlier draft of this page assumed
> **x16 Gen4 ≈ 31.5 GB/s per card**. That was wrong twice over — wrong lane count
> and wrong generation. The real link is **x8 Gen4 ≈ 15.75 GB/s per card**, i.e.
> **half** of what was written. Every downstream number has been corrected.

**This is the strongest fact on the page.** The 3090 reference build leans on an
8-channel DDR4-3200 host — the *same* ~204.8 GB/s theoretical we have — but only
128 GB of it, and they explicitly caveat *"decode speed depends on free RAM…
with another job filling RAM, the same profile gave 91–95 tok/s."* **We have 256 GB,
so that caveat largely does not apply to us.** The host envelope is equal on
bandwidth and strictly better on capacity.

**Unknowns to check in BIOS before the first leg:** NPS setting (NPS1/2/4 on Milan
changes NUMA locality of both the GPUs and the DMA path), and the Huananzhi
board's actual bifurcation per slot. Huananzhi BIOS option sets vary — do not
assume the AMD reference menu.

**The trap in the card table:** card-side bandwidth is not the constraint. In a
host-tier design the constraint is the **host→VRAM hop** (PCIe) and the **host RAM**
feeding it. The B60's 456 GB/s is irrelevant if the hop delivers a fraction of it.

### The ratio that decides whether this design transfers at all

| | card-side GB/s | host→VRAM GB/s | **card : hop** |
|---|---|---|---|
| **B60** (x8 Gen4) | 456 | 15.75 | **29.0 : 1** |
| **RTX 3090** (x16 Gen4) | 936 | 31.5 | **29.7 : 1** |

**These are near-identical.** That is the single most useful fact on this page, and
it cuts both ways:

- **Good:** the 3090 build's architecture is *proportionally* valid on our hardware.
  We are not trying to run a design whose hop is disproportionately starved. Same
  ratio, same shape of problem — their staging/overlap tricks map onto ours.
- **Bad:** our hop is **half theirs in absolute terms** (15.75 vs 31.5 GB/s per
card). Any part of their performance that was hop-throughput-bound — which is
exactly what *"streamed prefill staging… one or two layers ahead"* is — lands at
**roughly half the rate** for us. Their 2,752 t/s prefill does not transfer as
2,752; the hop-bound ceiling is nearer **~1,380 t/s** if staging is the limiter.

**Which of those two dominates is unknown, and it is now the first thing to
measure.** Overlap hides hop *latency*; it does not create hop *bandwidth*. If
their prefill number was overlap-limited, we scale with our overlap quality. If it
was bandwidth-limited, we are capped at half.

### Two consequences worth stating early

1. **GPU↔GPU P2P is also x8 Gen4 each way.** Their P2P all-reduce win was measured
   on x16 links. Ours is half the bandwidth, routed through the EPYC root complex,
   with IOMMU behaviour on this board unverified. Do not assume their P2P gain
   transfers; if anything this argues for **pipeline/expert parallelism over tensor
   parallelism**, which is far less all-reduce sensitive.
2. **There is a clean upgrade path.** The cards are Gen5-capable; the *platform* is
   the limiter. A Gen5 host doubles the hop to ~31.5 GB/s per card with no card
   change. If Q2 shows the design is hop-bound rather than overlap-bound, that is
   the highest-leverage change available — worth recording before we sink time into
   software workarounds for a hardware limit.

## The baseline to beat: halogen on Strix Halo

The target is **not** our old single-B60 number. It is what the operator's Strix
Halo (EVO-X2) actually serves today, via
**[halogen-flash](https://github.com/peonist-ai/halogen-flash-server)** behind
llama-swap.

**What halogen is** (`verified-there`): a hand-written engine for *one GPU and one
model family* — gfx1151, Qwen3.8-Flash-Next. No general runtime, no portability
layer, no fallback. **5.53 bpw** across 179.55 B params (4.55 bpw trunk+experts,
FP8 n-gram table set aside), ROCm 7.14.0, **~85 W sustained package power**.
Byte-identical to serial greedy at temp 0; two draft sources (model draft head +
prompt lookup) since 0.6.0; opens llama.cpp GGUF directly since 0.7.0.

Halogen's own published figures (`measured-there`, reference machine):

| workload | rate |
|---|---|
| prefill 8,192 | 1,246 t/s |
| prefill 32,768 | 1,424 t/s |
| prefill 131,072 | 1,358 t/s (95 % of the 32k rate — barely decays with depth) |
| decode, draft head @ 32k | 46.0 t/s |
| decode, coding-agent turn (draft + prompt lookup) | **55.7–56.3 t/s** |
| decode, serial greedy @ 1.5k / 32k | 37.6 / 34.1 t/s |

### The operator's live export (llama-swap, 2026-09-27, 1978 s window)

| | |
|---|---|
| Cached | **8,035,121** |
| Prompt | 146,153 (**606.96 t/s**) |
| Generated | 79,371 (**52.21 t/s**) |
| Drafted | 104.7 % (49,114 / 46,889) |
| Per-request decode | ~47–65 t/s, tightly clustered **~50–58 t/s** |
| Per-request prefill | 111–1,114 t/s (scales with uncached prompt size) |

Two things to read off this before setting any gate:

1. **The cache is doing most of the work.** 8.03 M cached vs 146 k prompt tokens —
   a **55:1** ratio. In a coding-agent loop the marginal prefill cost is tiny, so
   *prefill t/s is not the differentiator in this workload; decode is.*
2. **52.21 t/s sits exactly between halogen's 46.0 (draft head) and 55.7–56.3
   (draft + prompt lookup)** — consistent with a real coding-agent mix. Treat
   **~52 t/s sustained decode** as the bar, and note it is a *served* number under
   live load, not a best-of-3 bench.

## First-order scaling estimate — `hypothesised`, NOT a prediction

Decode clearly does **not** scale with card bandwidth. Two reference points:

| setup | card-side GB/s | decode t/s |
|---|---|---|
| Strix Halo (halogen) | 256 | ~52 |
| 2× 3090 (vLLM + patches) | 1,872 | ~104 |

7.3× the bandwidth buys 2.0× the decode → exponent **α = ln 2 / ln 7.31 ≈ 0.35**.
Extremely sub-linear, which means most of decode time is *not* resident-weight
bandwidth — it is the host hop, the drafter, launch overhead, and stalls.

Applying that exponent to 2× B60 (912 GB/s, 3.56× Strix Halo):

> decode ratio ≈ 3.56^0.35 ≈ **1.55×** → **~80 t/s**

**Read this as weak evidence the design is not obviously dead, not as a target.**
It is built from two points on *different engines, different quantisations,
different hosts*, and an exponent fitted to two points is barely a fit at all.

**And note what this model does not contain: the hop.** It scales on *card-side*
bandwidth only. Our hop is half the reference build's (15.75 vs 31.5 GB/s per
card), so if any meaningful part of decode touches host RAM, this estimate is
optimistic by an amount we cannot currently bound. Treat ~80 t/s as the
no-host-traffic upper bound of the optimistic case, not a forecast.

The honest summary: **the card:hop ratio says the architecture transfers; the
absolute hop says we start with half the reference's headroom; and we have not
measured the one number (bytes/token) that turns either into a prediction.**

## Proposed gate — restated against the real baseline

> **Dual-B60 host-tier is viable if** 2× B60 serving Qwen3.8-Flash-Next sustains
> **≥ 60 t/s decode** on a coding-agent workload (draft head + prompt lookup), at
> **≥ 128k context**, with §3.4 history-independent greedy output preserved —
> i.e. **clears the operator's live Strix Halo baseline of 52.21 t/s by ≥ 15 %**.
>
> **Close as a verdict (negative) if** the host-path microbenchmarks (Q1, Q2) show
> the staged bytes cannot arrive faster than the card consumes them — record the
> measured crossover and stop.

The previous draft of this gate used *1.5× our single-B60 31.8 t/s ≈ 48 t/s*.
That baseline is **obsolete** — it is not what the operator is comparing against.
60 t/s against a live 52.21 t/s is the honest bar.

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

1. **Achievable host RAM bandwidth.** Configuration is now known (EPYC 7402,
   8× 32 GB DDR4-3200 ECC = ~204.8 GB/s theoretical). What is unknown is the
   *achievable* number and the **NPS setting** (NPS1/2/4 changes NUMA locality of
   both the GPUs and the DMA path on Milan). Record NPS before measuring — a
   different NPS invalidates comparisons. *Cheapest kill.*
2. **Host→VRAM DMA rate per B60, and can it overlap a GEMM?** **This is now the
   gating measurement, not a secondary one.** The link is **x8 Gen4 ≈ 15.75 GB/s
   theoretical / ~13–15 GB/s practical** — half the reference build's. Pin a
   buffer, async-copy while running a kernel, measure with and without overlap.
   Also confirm the link actually *trained* at x8 Gen4 and not silently lower.
   **Overlap hides hop latency; it does not create hop bandwidth.** Whether their
   prefill number was overlap-bound or bandwidth-bound decides whether we scale
   with our overlap quality or are capped at half.
3. **Does arcint's execution model permit staging ahead of the consumer at all?**
   Read the dispatch path. If the engine is synchronous by construction, this is
   an engine change — and the `research-hybrid-expert-execution` note already
   warns that the *good* prior-art answer was "a plugin change, not an engine
   change." Verify which one this is **before** committing.
4. **Bytes of expert traffic per token, and miss rate at our routing ratio**
   (Flash-Next activates 10 of 512 experts per token). Without this term, 15.75
   GB/s cannot be turned into tokens/s — it is the missing variable in every
   estimate on this page.
5. **Does 2× B60 help, or is one card + host tier the better shape?** Their P2P
   all-reduce win was measured on **x16** links; ours is **x8 Gen4 each way**
   through the EPYC root complex with unverified IOMMU behaviour. Do not assume
   that gain transfers. If anything this argues for **expert/pipeline parallelism
   over tensor parallelism**, which is far less all-reduce sensitive.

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

## Agent topology for a tight loop (operator asked how to wire this up)

The goal: let the agent compile → run → measure on the B60 without a human in the
middle of every cycle, while staying inside a Docker container.

### Recommended: run the agent container **on the B60 host itself**

This is the only option that makes the card window workable. Every alternative
adds a hop exactly where the SOP demands tight process control.

```bash
docker run -it --rm \
  --device /dev/dri:/dev/dri \
  --group-add video --group-add render \
  --pid=host \
  --network=host \
  -v $PWD/arcint:/work/arcint \
  -v $HOME/.pi:/home/coder/.pi \
  -e GH_TOKEN=... \
  arcint-ov:2026.4.0-ov71640275d29-ceiling0067 bash
```

Why each flag, because each one has a failure mode behind it:

| flag | why |
|---|---|
| `--device /dev/dri` + `video`/`render` groups | Arc compute needs the DRM render node; same shape as our `docker-compose.example.yaml` |
| `--pid=host` | **`docs/sop-card-window.md` requires a zombie sweep by pid.** Without the host PID namespace the agent cannot see or kill orphaned card processes, and a zombie holding the GPU poisons every subsequent leg |
| `--network=host` | The engine binds `127.0.0.1` in its own netns; a host-side probe then has nothing to connect to (measured here already: run 35830030865, `curl (7)` while the stub was listening) |
| base = **tier-1 image** | It already carries `intel-compute-runtime`, `intel-level-zero`, `ocl-icd`, gcc, cmake — the exact runtime the engine is built against. Do not start from a bare distro |
| mount `~/.pi` | config, extensions, the pi-audit registry all come along |

### Bake the dev image — do not apt-install per container

**This session cost real time on exactly this.** The container had brew `gcc-16` and
`clang++` but **no glibc dev objects** (`Scrt1.o`, `crti.o`, `crtn.o`, `libm.so`),
so nothing linked. Fixed with `sudo apt-get install -y libc6-dev make` — but in a
transient container that is re-paid on every new container.

Make a `Dockerfile.dev` FROM the tier-1 image adding: `libc6-dev`, `make`, the
test/build tools, `gh`, and the agent. Build it once on the B60 host.

Note: install glibc dev via **apt, matching the host's glibc version exactly** —
brew's `glibc` formula is 2.39 against a 2.43 host here, and linking against an
older libc than you run under is a trap worth avoiding when the matched version is
one `apt` call away.

### Verify the driver/userspace match before trusting any number

The container's oneAPI/level-zero/ocl-icd must agree with the **host kernel** driver
(`i915` vs `xe`). Check inside the container before the first leg:

```bash
clinfo | head -20          # device visible? driver version?
sycl-ls                    # if SYCL is in the picture
cat /sys/module/*/version  # which i915/xe module the host is running
lspci -nnk | grep -A3 -i vga   # kernel driver bound to each B60
```

If the container's userspace and the host kernel driver disagree you get confusing
half-failures, not clean errors.

### Single-tenant the card

Add an explicit lock so two sessions cannot grab the B60 at once — a pid-checked
lockfile on a shared mount is enough. The card window SOP assumes exclusive
possession; a second process touching the GPU mid-leg invalidates the measurement
and, worse, looks like a regression in the code under test.

### Treat the Strix Halo as a read-only baseline

Do **not** drive halogen from this loop. Query it (llama-swap stats / the exported
tables) and compare; never run legs on it. Two reasons:

1. Any load we put on the Strix Halo perturbs the very baseline we are measuring
   against — and halogen's own numbers are caveated on package power (~85 W) and
   IOMMU settings, so it is sensitive to co-tenancy.
2. It is a different engine. "We beat halogen by X" is only a fair claim if the
   baseline was untouched and its conditions are recorded alongside.

### What gitamadeus is good for here

A private gitamadeus repo is fine for the code and the audit trail, and its runners
can run the **device-free** unit gate (`ctest -L unit` passes with no card — proven
this session). But **gitamadeus has no Arc GPUs**, so no card leg can ever run
there. Do not plan the measurement loop around it. Remember it is Forgejo, not
GitHub, before touching its CI (`forgejo-ops` skill).

### What NOT to do

Keeping the agent remote and SSH-ing to the B60 for each leg. It looks cheaper and
is much worse: the card-window discipline (sampler before the leg, card identity by
PCI id — **DRM numbering is inverted vs OpenVINO** — zombie sweep by pid,
exclusive hold, one window at the end) is exactly the kind of stateful, timing-
sensitive procedure that degrades badly over SSH with no PID visibility.

## What to measure when the B60 is back

Nothing here requires the model. Q1 and Q2 are microbenchmarks and should be done
**before** any arcint run:

1. `numactl --hardware`, DIMM population, and a pinned streaming-read bandwidth
   test on the EPYC 7402 — target ~155–175 GB/s achievable of 204.8 GB/s peak.
   Also record the **NPS setting** you find in BIOS.
2. **Host→VRAM pinned-buffer async copy rate per B60, alone and concurrent with a
   GEMM.** Expect **~13–15 GB/s practical against the 15.75 GB/s x8 Gen4
   theoretical** — confirm the link actually trained at x8 Gen4 and not lower
   (`lspci -vvv | grep -E 'LnkSta|LnkCap'` — check *both* negotiated width and
   speed; boards silently drop to x4 or Gen3). The interesting number is how much
   survives concurrency with a running kernel.
3. **Bytes of expert traffic per token** (Q4) — you cannot turn 15.75 GB/s into
   tokens/s without it. This is the missing term in every estimate above.
4. Only then: the arcint staging question (Q3), which is a code read, not a run.

**Cheap ordering matters.** Q1 and Q2 are microbenchmarks needing no model and no
arcint build. If Q2 shows the hop cannot overlap compute, the whole design is
dead and we have spent an hour, not a card window.

## Evidence classes used on this page

- `measured-there` — the 2×3090 repo's own numbers and mechanism; halogen's published figures
- `measured-here` — our B60 leg (2026-09-24), our nvme-direct-expert-tier verdict, the PLE-disk figure, the local unit-gate A/B control
- `measured-by-operator` — the llama-swap export (2026-09-27, 1978 s window) giving the 52.21 t/s served baseline
- `verified-spec` — Intel/AMD/EPYC vendor figures, looked up 2026-09-27
- `operator-supplied` — the EPYC 7402 / H12D-8D / 8×32 GB ECC host configuration
- `code` — arcint campaign documents on `qfndev`
- **hypothesised** — the α≈0.35 scaling estimate and the synthesis that overlap rescues the host hop on *our* engine. Unmeasured. Do not build on either until Q1–Q3 are answered.
