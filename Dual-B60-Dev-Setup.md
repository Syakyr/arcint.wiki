# Dual-B60 dev environment — operator setup guide

**This is the "I'm setting this up three weeks from now and have forgotten how" page.**
Everything is ordered as you'll actually do it: provision once → prep the host →
pull → run → verify.

Companion pages: [[Dual-B60-Host-Tier]] (the experiment charter and the bandwidth
argument) · [[Home]] (branch/PR state).

Everything below is implemented on branch **`exp/dual-b60-host-tier`**:

| File | What it is |
|---|---|
| `docker/Dockerfile.dev` | The dev image (tier‑1 base + toolchain + agent CLI) |
| `.github/workflows/build-dev-image.yml` | CI build → GHCR. **Needs no secrets.** |
| `docker/dev-run.sh` | One-command launch with all flags + preflight + card lock |
| `.dockerignore` | Stops secrets in the build context reaching any image |

---

## The one rule that shapes everything

> **Nothing credential-shaped is ever baked into an image.**
>
> Docker layers are permanent. A secret added at build time stays recoverable
> from the layer store **forever**, even if a later `RUN rm` deletes it — the
> deleted file is still in the earlier layer. Anyone who can `docker pull` the
> image would hold the credential.
>
> So: **SSH key = bind-mounted read-only at runtime. API keys = `-e` env vars at
> runtime.** The build consumes no secrets at all, which is what makes it safe to
> run unattended on a public GitHub runner.

If you ever find yourself adding `secrets:` to the build step or
`--build-arg SSH_PRIVATE_KEY=...`, **stop** — that is the exact mistake this
design exists to prevent.

---

## Part 1 — Provision (do once, ~15 min)

### 1.1 gitAmadeus: a read-only deploy key

**Use a deploy key scoped to the one repo. Never your personal SSH key.**

The difference is the whole point: if the image or the key leaks, a read-only
single-repo deploy key costs you *"one repo is readable."* A personal key costs
you *"your entire account."*

1. On gitAmadeus: repo → **Settings → Deploy keys → Add deploy key**
2. Paste the **public** half, leave it **read-only** (do **not** enable write)
3. Save the **private** half on the B60 host:
   ```bash
   install -m 600 /path/to/deploy_key ~/.config/arcint-dev/gitamadeus_deploy_key
   ```

> **gitamadeus is Forgejo, not GitHub.** If you go near its CI, read the
> `forgejo-ops` skill first — workflow dispatch is by **workflow filename**,
> GitHub `permissions:` blocks are ignored, and outputs use `$FORGE_OUTPUT`.

### 1.2 GitHub: two tokens, different scopes

| var | scope | why |
|---|---|---|
| `GH_TOKEN` | fine-grained PAT: contents read/write + PRs on `Syakyr/arcint` only | the agent pushes branches and opens PRs |
| GHCR pull | classic PAT with **`read:packages`** only, **or** make the package public | `docker pull` |

Do **not** reuse one token for both. The GHCR pull token should not be able to
write code.

### 1.3 Any other API keys

Add them to the pass-through list in `docker/dev-run.sh` → `PASS_THRU=( ... )`.
Already listed: `GH_TOKEN`, `GITAMADEUS_KEY`, `HF_TOKEN`, `HF_HOME`, proxy vars,
`ARCINT_DEVICE`, `ARCINT_PORT`.

### 1.4 Keep them in one file on the host

```bash
# ~/.config/arcint-dev/env
export GH_TOKEN=ghp_...
export GITAMADEUS_KEY=$HOME/.config/arcint-dev/gitamadeus_deploy_key
export MODELS_ROOT=/models
export DEV_IMAGE=ghcr.io/syakyr/arcint-dev:dev
```

```bash
chmod 600 ~/.config/arcint-dev/env
source ~/.config/arcint-dev/env
```

Never commit this file. It is not in the repo and must never be.

---

## Part 2 — Host prep on the B60 box

### 2.1 Container runtime

`docker` or `podman` — `dev-run.sh` auto-detects either.

### 2.2 GPU driver and render nodes

```bash
lspci -nnk | grep -A3 -i vga     # which driver is bound to each B60
ls -l /dev/dri/renderD*           # render nodes must exist
groups                              # you need video / render, or run rootful
```

If `/dev/dri/renderD*` is missing, the `i915`/`xe` driver isn't loaded and
nothing GPU-related will work. Fix that before anything else.

### 2.3 Record the PCIe link — **this is the experiment's key number**

The B60 is **x8 Gen5-capable but this EPYC 7402 / Huananzhi H12D-8D combo drops
it to x8 Gen4 ≈ 15.75 GB/s theoretical (~13–15 GB/s practical)**. Boards
silently negotiate lower. Record what you actually got:

```bash
lspci -vvv | grep -E 'LnkSta:|LnkCap:'
```

**Compare `LnkSta` (negotiated) against `LnkCap` (capable).** A x4 or Gen3 link
invalidates every bandwidth estimate in [[Dual-B60-Host-Tier]] — better to find
that out now than after a wasted card window.

### 2.4 Record the NUMA / NPS setting

```bash
sudo dnf install -y numactl    # or apt equivalent
numactl --hardware
```

On EPYC Milan, **NPS1/2/4 changes NUMA locality of both the GPUs and the DMA
path.** Write down which setting produced which measurement — a different NPS
makes numbers incomparable, and that confusion is expensive to untangle later.

### 2.5 Models directory

```bash
sudo mkdir -p /models && sudo chown $USER /models
```

Weights are **bind-mounted read-only**, never baked. See the rule above.

### 2.6 Disk space

Image + build tree + kernel caches. `dev-run.sh` warns under 40 GB free.

---

## Part 3 — Pull and run

```bash
source ~/.config/arcint-dev/env

docker pull "$DEV_IMAGE"          # or: podman pull

# Verify the host without launching anything:
./docker/dev-run.sh --check

# Interactive shell:
./docker/dev-run.sh

# One-shot command:
./docker/dev-run.sh -- 'cd /work/arcint && ctest --test-dir build -L unit'
```

`dev-run.sh` encodes, with a comment on each:

| flag | the failure it prevents |
|---|---|
| `--device /dev/dri` + `video`/`render` groups | Arc compute needs the DRM render node |
| `--pid=host` | `sop-card-window.md` requires a **zombie sweep by pid**. Without the host PID namespace you cannot see or kill an orphaned process holding the GPU, and a zombie mid-leg poisons every later measurement |
| `--network=host` | The engine binds `127.0.0.1` in its own netns, so a host-side probe has nothing to connect to. Measured: run 35830030865, `curl (7)` while the stub was logging "listening" |
| `-v arcint-cache:/var/cache/arcint` | A cold OpenVINO kernel cache turns **every** start into a recompile |
| `-v ~/.pi:/root/.pi` | The audited pi state stays auditable (see below) |
| card lock (`/tmp/arcint-b60.lock`) | Two sessions on one B60 produce measurements that look like code regressions |

---

## Part 4 — Inside the container: clone the private repo

The deploy key is mounted at **`/run/secrets/gitamadeus_key`, read-only**.

### The gotcha that will bite you

**SSH refuses keys with loose permissions, and you cannot `chmod` a read-only
mount.** So copy it to a writable location first:

```bash
install -m 600 /run/secrets/gitamadeus_key /root/.ssh/gitamadeus_key

ssh-keyscan git.amadeus-algo.com >> /root/.ssh/known_hosts 2>/dev/null

GIT_SSH_COMMAND="ssh -i /root/.ssh/gitamadeus_key -o IdentitiesOnly=yes" \
  git clone git@github.com:placeholder/private-repo.git /work/private
```

`IdentitiesOnly=yes` matters — without it ssh offers every key it can find and
the server may reject the wrong one before reaching yours.

Alternatively, set it once for the shell:
```bash
export GIT_SSH_COMMAND="ssh -i /root/.ssh/gitamadeus_key -o IdentitiesOnly=yes"
```

---

## Part 5 — Verify before you trust any measurement

```bash
# toolchain + agent
gcc --version | head -1
cmake --version | head -1
gh --version | head -1
pi --version
gh auth status

# GPU userspace actually sees the cards
clinfo                      # expect 2x B60; empty = driver/userspace mismatch
ls /usr/lib/marfrit-openvino/openvino/libs/ | head

# the runtime is the +p20 ceiling you think it is
docker inspect -f '{{index .Config.Labels "ai.arcint.ov.patchceiling"}}' "$DEV_IMAGE"
#   -> 0067
```

**Driver/userspace mismatch is the nasty one.** If the container's
level-zero/ocl-icd disagrees with the host kernel driver (`i915` vs `xe`) you get
confusing half-failures, not clean errors. `clinfo` listing the devices is the
cheap check that they agree.

---

## Part 6 — Troubleshooting

| symptom | likely cause | do |
|---|---|---|
| `no /dev/dri/renderD*` | driver not loaded | `lspci -nnk`, load `i915`/`xe` |
| `clinfo` empty inside container | userspace/kernel-driver mismatch, or device not passed through | re-check `--device`, compare `clinfo` host vs container |
| `curl (7)` against the engine | container netns isolation | use `--network=host` (dev-run.sh already does) |
| `Permission denied (publickey)` on clone | key perms, or missing `IdentitiesOnly=yes` | `install -m 600` the copy; set `IdentitiesOnly=yes` |
| `dubious ownership` from git | bind-mounted repo owned by host uid | already handled — Dockerfile sets `safe.directory` |
| every start recompiles | cold OV kernel cache | check the `arcint-cache` volume actually mounted |
| measurement looks like a regression but code is unchanged | **another process on the GPU** | check the card lock; `fuser -v /dev/dri/renderD*` |
| `pi` won't start | Node too old | build asserts ≥ 22.19.0; check `node --version` |
| pull denied | GHCR package is private | `read:packages` PAT, or make package public |

---

## Part 7 — Do not do these

1. **Do not bake any secret into the image.** Layers are permanent and recoverable.
2. **Do not use a personal SSH key** for gitAmadeus. Read-only deploy key, one repo.
3. **Do not bake model weights** into a layer. Tens of GB, slow pulls, registry
   limits, forced re-pull on every rebuild.
4. **Do not bake pi extensions.** Your pi-audit protocol gates extensions on
   approved pinned refs with a recorded `snapshotSha256`. Baking them produces a
   running agent whose extension set nobody approved and `audit-verify` cannot
   check. Mount `~/.pi`.
5. **Do not run the agent remotely and SSH to the B60 per leg.** The card window
   (sampler before the leg, card identity by PCI id — **DRM numbering is inverted
   vs OpenVINO** — zombie sweep by pid, exclusive hold) is stateful and
   timing-sensitive, and degrades badly over SSH with no PID visibility.
6. **Do not drive the Strix Halo from this loop.** Query its llama-swap stats;
   never run legs on it. Any load you put there perturbs the 52.21 t/s baseline
   you are trying to beat, and halogen's own numbers are caveated on package power
   (~85 W) and IOMMU settings.
7. **Do not skip `--check`** after any host change. It is 10 seconds.

---

## What is verified vs not

**Verified here (2026-09-27):** `bash -n` clean on `dev-run.sh`; both workflow
YAMLs parse; the card-lock logic tested for free / live-holder / stale cases
(acquire → block → reclaim + trap cleanup); the Node ≥ 22.19 assertion tested
positive and negative; the tier‑1 `+p20` base exists and CI is green
(run 36320093483, `ctest -L unit` 5/5).

**Not verified here:** the dev image has **not been built or run** — this
container has no Docker/Podman and no GPU. The first real validation is
`./docker/dev-run.sh --check` on the B60 host, then `clinfo` inside it. Treat
`Dockerfile.dev` as unproven until that passes, and expect to adjust package
names — Fedora 43's `nodejs` version in particular is asserted at build time
rather than assumed, so if it is too old the build will fail loudly and tell you.
