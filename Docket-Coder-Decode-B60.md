# Docket — the coder decodes at half its recorded rate on the B60

Charter: `qwen36-coder-b5-ov` on an Arc Pro B60 serves **34.7 t/s** decode
against a **standing, gated 66.5 t/s** for the same artifact on the same card
class. Find which variable carries the gap, or establish that it is a
build/plugin regression and name both binaries.

This is a docket, not a finding. Nothing below was measured on this host.
Open the issue tracker against it once the environment is up; until then this
page is the whole record.

Evidence classes per the repo convention (`DESIGN.md:20-23`): `code` = read
from source, `measured-here` = exercised on this host, `record` = a number
this repository already holds from its own hardware, `reported` = the
operator's observation, not yet reproduced here.

> **No GPU and no OpenVINO build on this seat** (`ARCINT_OPENVINO=OFF`,
> `measured-here`). Every number in §2 is `record`; §1 is `reported`. A
> narrated mechanism that was not measured is retracted, not edited
> (§7.0.1) — so §4 states, for each hypothesis, the test that would kill it.

---

## 1. The observation (`reported`, 2026-09-27)

Prompt: *"Write me a standalone HTML to generate the Tower of Hanoi game,
with choices to have from 3 to 7 layers of the tower."* Playground, no
tooling, `max_tokens` reached.

```
lgc  slot 0: prefill    39 tok in  0.86 s ( 45.2 t/s) | graph 0.86 s, embed 0.00 s, pages 0.00 s, restore 0.00 s, wait 0.00 s, other 0.00 s
lgc  slot 0: decode  16384 tok in 472.19 s ( 34.7 t/s) | graph 459.81 s, embed 2.69 s, sample 5.02 s, emit 4.63 s, wait 0.00 s, other 0.05 s | draft accept 0.0% (0/0), propose 0.00 s, verify 0.00 s, re-forward 0.00 s, rollback 0.00 s
```

Read off those lines (`code`, from the per-slot log fields):

- **Decode is graph-bound: 459.81 s of 472.19 s = 97.4%.** The host side
  (embed + sample + emit + other) is 12.4 s, 2.6%. This is not a
  host-bound loop and no host-side knob (pinning, threads, emit) will move it.
- 28.1 ms per decoded token (459.81 / 16384).
- `wait 0.00 s` — no lane contention, no queue.
- `draft accept 0.0% (0/0)` — no drafter ran. Correct: this artifact exports
  no MTP head (`models/allowlist-raw.json`, `mtp_head_exported: false`).
- Prefill: 39 tokens is not a throughput sample. See §3.

The serving config (`reported`):

```
image    ghcr.io/syakyr/arcint:parity-0.5.0.1        (marfrit-openvino +p20, patches 0003-0067)
model    --model /models/qwen36-coder-b5-ov
serving  --served-model-name qwen36-coder-b5-ov --device GPU.0 --host 0.0.0.0 --port ${PORT}
memory   --n-ctx 120000 --prefix-cache-mib 8192 --cache-dir /var/cache/arcint
runtime  --queue-timeout 30 --mtp off -v
podman   --device /dev/dri, keep_original_groups, seccomp=unconfined,
         -e ZES_ENABLE_SYSMAN=1 -e ZE_AFFINITY_MASK=0   (shared macro, every model)
```

## 2. What the record says (`record`)

The card is the card the bars were set on — `DESIGN.md:26-28`: *"the 24 GB
card"* **is** the Intel Arc Pro B60 (Xe2, BMG-G21, PCI `8086:e211`, 22.71
GiB usable to OpenVINO). These transfer directly.

| measurement | record | where |
|---|---|---|
| coder decode, warm 2nd request, B60 | **66.5 t/s** — **gated, lower-is-worse at 60.0** | `tests/acceptance/cells.json` → `coder-served-large-decode`; bar restated `DESIGN.md:520` |
| coder decode, cold 1st request, B60 | 66.6 t/s (report only) | same cell |
| coder prefill, B60 | 2,812 cold / 2,821 t/s warm | same cell |
| reference config for those numbers | coder int4, `--paged-kv u8`, **no offload (no device pool)**, 1 lane, **default `n_ctx`**, one fresh process, second request; binary `arcint 82cce71`, plugin **`+p4`** | same cell's `references[].config` |
| coder depth curve, 16 GiB card | 45.1 / 44.5 / 40.3 t/s at 8.9k / 37.7k / 71.7k | `FURTHER-READING.md:36-40` |
| KV cost per token, coder | u8 11.3 KiB · u8:i4 8.8 KiB · f16 20.0 KiB | `FURTHER-READING.md:50` |
| f16 vs u8 decode | f16 **7.8% ahead** at 53.5k (u8 is default because it *fits*, not because it is fast) | `FURTHER-READING.md:48-51`; default `u8` at `src/config.h:203` |
| dense Qwen3.8-27B, same B60 | **25.0 t/s** `--mtp off`; 36.3 t/s with MTP (90.8% accept) | `models/allowlist-raw.json`, `qwen38-intel-int4-ov.status` |
| 35B-A3B (same MoE family, 256 experts) | 62.7 t/s decode at 53.5k, 1,584 t/s prefill | `models/allowlist-raw.json`, `qwen36-35b-a3b-int4-ov.status` |

## 3. Why this is a defect, not "MoE is just slow"

The operator's alternative is the dense 27B. On this same card the dense
model decodes at **25.0 t/s without MTP** and 36.3 t/s *with* MTP. The
coder's recorded rate is **66.5 t/s** — a 2.66× advantage over dense-no-MTP
and 1.83× over dense-with-MTP. That is the MoE actually paying.

At 34.7 t/s the advantage has collapsed to **1.39× over dense-with-MTP**.
So the intuition "I might as well run the dense model" is arithmetically
correct *for the number observed* and wrong *for the artifact*: the headroom
is recorded, it is just not being reached. That is what makes this worth a
window rather than a shrug.

Two things are **not** the explanation, and should be struck off before any
leg burns time on them:

- **Cold vs warm.** The reference cell measured 66.6 cold against 66.5 warm.
  A cold compiled-blob cache is worth ~0.15 t/s on this path.
- **Generation depth.** The coder's own depth curve loses ~10% across 63k
  tokens (45.1 → 40.3). This run reaches ~16.4k. Depth cannot produce 2×.

And one thing is **not measurable from the line quoted**:

- **Prefill rate at 39 tokens.** 45.2 t/s on a 39-token prompt is a
  latency sample, not throughput; the recorded 2.8k t/s is long chunked
  prefill. Still: 0.86 s of *graph* for 39 tokens means ~0.85 s of fixed
  cost sits in that first call. Re-run the identical request and read the
  second one before saying anything about prefill at all.

## 4. Hypotheses, each with the test that kills it

Ordered by (likelihood × cheapness). One variable per leg. Capture the
reservation line (§5) on every leg — it is the cheapest discriminator on
the board.

**H1 — Plugin level: `+p4` (reference) vs `+p20` (this image).**
The 0.5.0.1 release notes say the native per-expert route needs patches
0044–0067; that is most of the MoE dispatch path moving under a path that
the reference cell measured at `+p4`.
*Test:* same request, same flags, image at `+p4` (or a source build at
`82cce71`). *Killed if* both levels read the same within ~5%. *If it holds*
this is an upstream regression and belongs filed with both binaries named,
not tuned around.

**H2 — `--prefix-cache-mib 8192`.**
8 GiB off 22.71 GiB, on top of 12.8 GiB of weights (`weights_bytes`
13,760,293,946). The reference decode cell runs with the prefix cache at
its default, **0 = off** (`src/config.cpp:316`). With `--offload-ratio`
unset the expert slot pool is 0 (`src/exec/fit.h:42`), so that 8 GiB is
pure reservation competing with the live page pool.
*Test:* `--prefix-cache-mib 0`, everything else identical. *Killed if* the
reservation line shows the 8 GiB did not come out of the live pool, or the
rate is unchanged.

**H3 — explicit `--n-ctx 120000` vs default.**
An explicit depth changes the meaning of the reserve: *"an explicit depth
already defines the reserve as whatever remains after the request"*
(`src/config.cpp` usage, `--prefix-cache-reserve` block). The reference ran
at default `n_ctx`.
*Test:* drop `--n-ctx`. *Killed if* the reservation terms come out
identical.

**H4 — card contention, and `ZE_AFFINITY_MASK` on a dual-B60 host.**
The shared `arcint-base` macro pins **every** model to `ZE_AFFINITY_MASK=0`.
`docs/sop-card-window.md §2` is emphatic that device numbering is not to be
trusted — on the dev host DRM order is *inverted* against OpenVINO (DRM
`card1` = B60 = OpenVINO `GPU.0`). On a host with two identical B60s that
mapping must be re-established, not inherited. Two containers both masked to
`0` are the same physical card.
*Test (before anything else — costs one `fuser`):* `fuser /dev/dri/*` at
the start and end of the leg; confirm the device from inside the process via
`core.get_property(dev, "FULL_DEVICE_NAME")` and
`"GPU_DEVICE_TOTAL_MEM_SIZE"`; run one leg with the *other* card's container
stopped. The B60's sysfs reads sanely (idle 0, `cur` 1200, `max` 2400) —
unlike the A770's unpopulated `act_freq=8517` — so `sop-card-window.md §2`
applies directly here.
*Relevance:* the repo's neighbour findings are **open, not settled** —
7.0.2ct measured a concurrent atomic/multiply neighbour inflating the next
FC up to 4.3× in isolation; 7.0.2cu failed to reproduce it on the B60 at
16 MiB. A 2× decode gap on a two-card host is exactly the shape that
finding was never closed against.

**H5 — the container itself.**
`seccomp=unconfined`, cgroup memory accounting, and the fact that
*"driver and USM-host memory are charged to the physical host, not a
container's cgroup"* (`DESIGN.md:515-518`). The reference was a **source
build on the dev host**, not a container.
*Test:* run the same image with `--network host` and no affinity mask, or
the same binary outside the container. *Killed if* container and host agree.

**H6 — small knobs, worth one leg together, not six.**
`--gate-pad 16` (recorded −13% prefill wall, −5% decode on MoE; the
coder's own systemd note leaves it off as decode-bound), and `--paged-kv
f16` (7.8% ahead at 53.5k, 20.0 vs 11.3 KiB/token). Both are single-digit
percent. *Neither can explain 2×, and neither should be run before H1–H4.*

## 5. Protocol before any leg (`docs/sop-card-window.md`)

1. **Sampler before the leg**, running the whole time. Host memory: ZFS ARC
   is large and not in `MemAvailable` (`DESIGN.md:515-518`).
2. **Card identity by PCI id**, never by number — `8086:e211` is the B60;
   DRM numbering is inverted on this hardware family.
3. **Cards free**: units inactive *and* disabled, `pgrep` for the serving
   binary empty, `fuser /dev/dri/*` empty. Zombie sweep by pid.
4. **Capture the reservation line** from the `-v` load log
   (`src/exec/backend_ov.cpp:4681`):
   `reservation: weights+graph X GiB + drafters X + expert slots X (probe-static) + activations + margin + N × (GDN rows + KV/token) of X GiB -> max ctx N per lane`.
   Every H2/H3 verdict is readable off this one line. Save it per leg.
5. **Two requests per leg, both reported**: cold first, warm second. The
   gate is on the warm second (`§8.8` reporting discipline).
6. **Fixed prompt, fixed seed, greedy** — the same 39-token prompt is fine
   for the speed leg; do not mix prompts between arms.
7. **400 tokens and 16,384 tokens as separate arms** (H-depth control), so
   the depth term is measured rather than assumed.

## 6. The A/B matrix

| arm | change from the §1 config | expect | kills |
|---|---|---|---|
| A0 | none (baseline; capture reservation) | reproduces 34.7 ±5% | the observation itself |
| A1 | `--prefix-cache-mib 0` | up if H2 | H2 if flat |
| A2 | drop `--n-ctx` | up if H3 | H3 if reservation identical |
| A3 | other card's container stopped; `ZE_AFFINITY_MASK` unset | up sharply if H4 | H4 if `fuser` was already clean |
| A4 | image at plugin `+p4` / source `82cce71` | 66-ish if H1 | H1 if equal to A0 |
| A5 | `--gate-pad 16 --paged-kv f16` | +5–8% | nothing; it is the ceiling check |
| A6 | 400-token generation | ≈ A0 per-token | depth as a variable |

Read the arms as a decision tree, not a sweep: **A3 first** (one `fuser`
call, no leg needed), then **A4** (it decides whether this is *our* bug or
the engine's), then A1/A2 off the reservation line.

## 7. Sub-docket — the looping output (separate defect, do not merge with §1–6)

`reported`: the answer "keeps looping its wrong HTML output again and
again", to 16,384 tokens, in a playground with no tooling.

Why it is a separate question: a looping run still decodes at the model's
rate — looping is not a speed cause. But it does change the depth term, so
the speed legs must use a fixed token budget (§5.7) and not this run.

What is known (`code`):

- The coder's served sampler defaults are **`provisional`** — the
  Qwen3-family card values (temp 0.7 / top_p 0.8 / top_k 20 / rep 1.05),
  inherited, never measured (`src/core/model_registry.cpp:11-21`,
  `SamplerDefaults::provenance`). `/props` reports that provenance so an
  inherited default is not mistaken for a measured one.
- The chat template is pinned (`template_sha e84f32a23fdda276`,
  `models/allowlist-raw.json`) — template drift between export and server
  is a checked thing (§3.7), so "wrong template" is not a free assumption.
- The artifact carries no MTP head, so nothing in the drafting path is
  implicated.

Questions for the docket, in order:

1. Is it looping, or is it a long correct answer that never found the stop?
   Save the raw completion; do not judge from the playground render.
2. Does `--temp 0` (greedy) loop too? The Prüfstand's 10/10 for this
   artifact is a **greedy** result — a sampling-only defect would be
   invisible to it.
3. Does the request carry `enable_thinking:false` / the right chat template
   variant for this checkpoint?
4. Does it loop with `repetition_penalty` at 1.0 vs 1.05 vs 1.1? The
   provisional 1.05 has never been validated on this artifact.
5. Is the HTML actually wrong, or is it wrong-then-repaired-then-looping?
   A model that knows the answer and cannot commit is a different defect
   from one that does not know it.

Gate for the sub-docket: a minimal reproduction (prompt + sampler settings +
the first divergence) that fails in a script, not a playground.

## 8. Gate / exit criteria

The docket closes with one of:

- **(a) Closed with a cause.** One variable named, the gap closed to
  ≥ 60 t/s warm on the B60 with it changed, and the reservation line
  before/after attached. The config in the llama-swap macro updated to match.
- **(b) Closed as a regression.** The reference config (§2) reproduces
  66.5 on `+p4` and 34.7 on `+p20` with everything else held. That is an
  upstream defect: file it with both binaries, both plugin levels, the two
  reservation lines, and the per-slot log lines. Do not tune around it.
- **(c) Closed as a verdict against the docket.** The gap does not
  reproduce under the reference config — the measurement was of something
  else. Record what that something was. A verdict requires the measurement
  that says so; "could not reproduce it" without the reference run is not a
  verdict.

Standing bar, restated so nobody has to go find it: **≥ 60 t/s warm decode,
coder int4, 24 GB card (B60), `--paged-kv u8`, no offload, 1 lane,
default `n_ctx`, fresh process, second request** (`DESIGN.md:520`,
`coder-served-large-decode`).

## 9. Status (append-only)

- **2026-09-27** — Docket opened. Nothing measured. This seat has no GPU
  and no OpenVINO build (`ARCINT_OPENVINO=OFF`, `measured-here`), so §2 is
  entirely `record` and §1 entirely `reported`. The operator's environment
  setup is the entry criterion; open the issue tracker against this page
  when it exists.
