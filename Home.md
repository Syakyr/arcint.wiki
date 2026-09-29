# arcint — operator notes (Syakyr fork)

Operator-local working notes for running **arcint** on an Intel Arc **Pro B60**
(24 GiB, Xe2). These pages were moved out of the repository tree
(`docker/INVESTIGATION.md`, `docker/HANDOFF-B60.md`, `docker/RUNBOOK-B60-LEG.md`)
so the upstream-facing branch stays free of machine-specific and
fork-specific narrative.

**The code is authoritative in the git tree, not here.** These pages record
measurements, decisions, and run procedure.

## Pages

| Page | What it is |
|---|---|
| [[Investigation]] | Can arcint be packed like [kyuz0/intel-b70-ai-toolboxes](https://github.com/kyuz0/intel-b70-ai-toolboxes)? Gap analysis, the two-tier image design, and the append-only status log of every CI run. |
| [[Handoff-B60]] | Operational slice: what artifacts exist, host prerequisites, spin-up procedure, failure triage by layer. |
| [[Runbook-B60-Leg]] | The measured B60 leg: `podman` + `llama-swap`, serial vs MTP arms, cold/warm cache, and the results sheet. |
| [[Dual-B60-Host-Tier]] | Feasibility charter: 2× B60 + system RAM for Qwen3.8-Flash-Next against the 2×3090 reference shape. Charter only — nothing measured yet. |
| [[Dual-B60-Dev-Setup]] | **Operator setup guide** for the dev environment: provision the deploy key + tokens, prep the host, pull, run, verify, troubleshoot. Written to be read cold, weeks later. |
| [[Docket-Coder-Decode-B60]] | Open docket: the coder decodes at **34.7 t/s** against its standing gated **66.5 t/s** on the B60. Recorded references, six hypotheses each with the test that kills it, the A/B matrix, the card-window protocol, and a separate sub-docket for the looping output. Nothing measured yet. |

## Branch / PR state (updated 2026-09-27, end of session)

`main` = **`2e709dc`** — still the p15 toolbox baseline. **PR #3 is open and not yet merged.**

| Ref | Ceiling | 0037 | State |
|---|---|---|---|
| `main` | 0033 / `marfrit-p15` | corrupt, **not applied** | merged (PR #2), built, unit-green, smoke-green, B60-measured |
| `sync/upstream-main` (**PR #3**) | **0067 / `+p20`** | **fixed** (upstream `ab19b09` re-export), applied | **OPEN, MERGEABLE, CI GREEN** — run 36320093483: `ns` ✓ `tier1-openvino` ✓ (1h18m) `tier2-engine` ✓ (`ctest -L unit` 5/5). Ready to merge |
| `exp/dual-b60-host-tier` | 0067 | fixed | **LIVE** — dev image infra. Descends from `sync/upstream-main`, so it merges cleanly after #3. See [[Dual-B60-Dev-Setup]] |
| `pr/allowlist-refusal-diagnosis` | 0067 | fixed | **NEW 2026-09-27** — one commit (`50644fc`) off `sync/upstream-main`: allowlist refusals name the artifact behind the name. Touches none of the files the 19 sync commits touch, so it rebases clean onto `upstream/main` for a single-commit upstream PR. Not pushed |
| ~~`merge/qfn-0.5.3-p0049` (PR #1)~~ | 0049 | fixed | **CLOSED 2026-09-27** — superseded by #3. Branch kept for the record |
| `pr/docker-toolbox` (upstream marfrit#5) | 0033 | corrupt, not applied | open, additive, 676 insertions |
| `archive/docker-investigation` | — | — | frozen at `ad39322`, the pre-doc-move record |

### Dev image (`exp/dual-b60-host-tier`) — built and verified in CI

Image: **`ghcr.io/syakyr/arcint-dev:dev`** (channel) / `:dev-<sha>` (immutable)

Confirmed from the CI smoke test:

| component | version |
|---|---|
| gcc | 15.3.1 |
| cmake | 3.31.11 |
| gh | 2.87.3 |
| node | **22.22.2** (satisfies pi's ≥ 22.19.0 — asserted at build time, not assumed) |
| pi | 0.85.1 |
| OpenVINO | present at `/usr/lib/marfrit-openvino` |
| Level Zero | `libze_loader.so.1`, `libze_intel_gpu.so.1` (+ tracing/validation layers) |

**Not yet validated:** the image has never run against a real GPU. First real check
is `./docker/dev-run.sh --check` on the B60 host, then `clinfo` inside it.

Three build failures were fixed along the way, all of them *our* bugs, not the
image's — worth remembering because each was a diagnostic that could not tell good
from bad:

1. `grep -q level_zero` — Level Zero libs are named `libze_*`; the string never
   appears, so the check could never pass. Fixed to `libze_(loader|intel_gpu)`.
2. Single-quoted grep pattern inside `bash -c '...'` — terminated the outer
   quoting, giving `syntax error near unexpected token '('`.
3. `clinfo` / `fuser` were referenced by this wiki's own guide but **not installed**
   in the image. Added `clinfo`, `psmisc`, `numactl`.

### What PR #3 changes about the images

Tier 1 is **tagged by pin + ceiling, not by patch level**, because the
`marfrit-pN` stamp stops identifying a patch set from 0046 on (upstream's own
README: builds of 0044–0067 shipped under the `p19` stamp):

```
2026.4.0-marfrit-p15  ->  2026.4.0-ov71640275d29-ceiling0067
```

The ceiling is also an OCI label, so `docker inspect` answers "which patch set is
this" without opening the container:

```bash
docker inspect -f '{{index .Config.Labels "ai.arcint.ov.patchceiling"}}' <tier1>   # expect 0067
```

**Tier 1 must be rebuilt for parity** — the patch set changes from `0003–0033`
(+p15) to `0003–0067` (+p20). v0.5.0.1's CHANGELOG: *"the floor rises from
0.5.0's `+p15`: the native per-expert route needs patches 0044–0067."* Building
the merged engine on a +p15 base would put it under its own declared floor.
Tier 1 is the heavy job: **~1h50m** (measured, run 36262411966).

### The tier2-engine failure that started this

Run 36262411966 was **not a code defect**. Reproduced locally and A/B controlled:

```
A  fixed invocation    599 cases run, 0 failed, 2 skipped                    rc=0
B  PR #1's invocation  599 cases run, 0 failed, 2 skipped
                       1 unnamed skip exceeds --max-skips 0                   rc=1
```

`gguf_iq_decoders_match_gguf_py_on_the_real_shard` (upstream `b07470b`) skips
without `ARCINT_GGUF_REAL` but was never named in ctest's `--allow-skip` list.
Upstream fixed it in `e21ddf9`, which is in their `main` — so merging their main
first makes tier2 green with no cherry-pick. (599 locally vs 606 in CI: CI builds
with `ARCINT_OPENVINO=ON`, which adds 7 cases.)

### ⚠ Parity deletes `docs/campaigns/` from `main`

The merge drops **45 files under `docs/`**, including all 21 campaign documents,
because upstream moved the dated record to `qfndev` (their `00340b8`). The
campaign docs **do** exist on `upstream/qfndev` and are **newer** than the copies
our `main` had — it is not a pure move. `AGENTS.md`'s RTFM mandate still says to
read `docs/campaigns/README.md`, which will not exist on `main`. **Read the
campaigns from `qfndev`.** See [[Dual-B60-Host-Tier]] for the consequence.

Spent branches `merge/toolbox-p15` and `docker-toolbox-investigation` were
deleted after merging; both commits remain reachable from `main`.

**No git tags exist for the toolbox.** All 25 local tags are upstream's
(`v0.1.0`..`v0.5.0`); `origin` carries none. To tag the p15 baseline:

```bash
git tag v0.5.0-toolbox-p15 && git push origin v0.5.0-toolbox-p15
gh workflow run build-toolbox.yml --repo Syakyr/arcint \
  --ref v0.5.0-toolbox-p15 -f tiers=all -f channel=p15
```

Note the workflow is `workflow_dispatch` only — **pushing a tag builds nothing
by itself**; `--ref` is what builds from it. Tier 1's tag is hardcoded
`2026.4.0-marfrit-p15` regardless of the git tag, so tier 1 has no per-tag
identity (harmless while the pin and patch set are unchanged).

## Two things learned the hard way

1. **`patches/0037` on upstream `main` is corrupt** — its last hunk declares
   82 new / 6 old and carries 77 / 2, plus a blank context line that lost its
   leading space. `git apply` refuses it at line 436. The p15 ceiling avoids
   it; only the 0049 branch resolves it by taking qfndev's re-export
   (`bfd2986`).

2. **A green `test_patches_mirror` is not evidence the series builds.** The
   mirror test checks only existence and byte-identity, never parsability — so
   it passed while mirroring the corrupt blob.

