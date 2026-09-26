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

## Branch model

- **`main`** — the working branch. Builds the Docker toolbox and carries the
  engine at a **pinned, measured** OpenVINO patch ceiling. Optimised for the
  B60.
- **`pr/docker-toolbox`** — the sanitized, additive-only subset cut from
  `marfrit/arcint@main`, for upstream review.
- **`archive/docker-investigation`** — the frozen original branch, untouched.

## Evidence classes

Every claim on these pages carries a class, per the repo convention:

- `code` — read from source
- `measured-here` — exercised on this host / this fork's CI
- `unverified` — designed but not run

## Known caveat: the `marfrit-pN` stamp does not identify a patch set

From patch **0046** onward the version stamp deliberately stays at
`marfrit-p19` across many different patch sets. The upstream patch README
discloses this four times:

> the version stamp stays at `marfrit-p19` (disclosed: `p19` is also the
> 0003-0043 stamp, so the 0046 build is identified by its env/parse
> symbols, not the stamp)

**Do not tag images by patch level.** Tag by the arcint tree SHA plus the
explicit patch ceiling actually applied. See [[Investigation]] §8.
