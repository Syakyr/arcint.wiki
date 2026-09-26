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

## Branch / PR state (updated 2026-09-26, end of session)

`main` = **`2e709dc`** — the p15 toolbox is merged and is the working baseline.

| Ref | Ceiling | 0037 | State |
|---|---|---|---|
| `main` | 0033 / `marfrit-p15` | corrupt, **not applied** | merged (PR #2), built, unit-green, smoke-green, B60-measured |
| `merge/qfn-0.5.3-p0049` (PR #1) | 0049 | **fixed** `bfd2986`, applied | building — brings 0042 (B60 page-fault fix), 0043 (native expert formats), PLE-disk (26.82 GiB -> 2.884 MiB) |
| `pr/docker-toolbox` (upstream marfrit#5) | 0033 | corrupt, not applied | open, additive, 676 insertions |
| `archive/docker-investigation` | — | — | frozen at `ad39322`, the pre-doc-move record |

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

