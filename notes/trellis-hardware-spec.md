# Hardware Specification Note: Running Trellis

**Subject.** Machine requirements for running [Trellis](https://github.com/wpegden/trellis),
the autoformalization harness of *(Auto)formalization is supposed to be easy: Trellis process
semantics for spelling out rigorous proofs* ([arXiv:2606.09674](https://arxiv.org/abs/2606.09674)).

**Basis.** Read directly from the source tree at commit
`77c0e3eb9fd519ee7dc5e4f05ead6b31d41ba690` (2026-09-24): `INSTALLATION.md`,
`README.md`, `examples/trellis.config.json`, and the checker/observation modules.
Hardware figures attributed to "the repo" below are quoted from that tree.

**Date of note.** 2026-09-26.

---

## 1. The essential point: this is not a GPU workload

Trellis is a *harness*, not a model. It invokes hosted provider CLIs (`codex`,
`claude`, `gemini`) as subprocesses; there is no local inference, no CUDA, and no
model weights. A search for `gpu` or `cuda` across the repository's documentation
returns nothing.

The load on the machine is **Lean elaboration and Mathlib**, executed concurrently
inside a `bwrap` sandbox. Specify the machine as a CPU/RAM/SSD box.

---

## 2. Documented requirements (authoritative)

| Item | Requirement |
|---|---|
| RAM | **32 GB minimum, 48 GB recommended.** "The peak is real, not headroom… Below 32 GB expect OOM kills mid-burst." |
| Disk | **SSD strongly recommended**; budget **~100 GB free**, with swap also on the SSD |
| OS | **Linux only** (`bwrap`, user namespaces, `/proc`, tmux). **Ubuntu 26.04 LTS** recommended — validated end-to-end with *zero* root setup |
| Lean | elan; pinned `leanprover/lean4:v4.33.0`, Mathlib rev `db584cd6d46c92f209a44c0f1c829460d327499d` |
| Other toolchains | Rust (kernel binary), Python **3.12+** (stdlib only — no `pip install`, no `requirements.txt`), Node **22.x** (viewer) |
| Network | Outbound egress for the provider CLIs and for `lake exe cache get` (a few-GB Mathlib `.olean` download) |
| Sidecar | The closure sidecar ("grunts") is **off by default** and "raises every requirement above" |

---

## 3. Core count (derived, not documented)

The repository states no core count. One is implied by the default Lean thread-pool
width: `DEFAULT_PARALLELISM = 6` in `trellis/checker/server.py:118`, with the same
`"6"` fallback for `TRELLIS_LEAN_PARALLELISM` in `trellis/checker/heartbeat.py`,
`trellis/active_node_prewarm/server.py`, and `trellis/atomic_actions/observations.py`.
Writing $k$ for that width and $c_{\mathrm{sup}}$ for the resident supporting
processes (supervisor, checker server, agent CLIs, viewer):

$$
c_{\mathrm{phys}} \;\gtrsim\; k + c_{\mathrm{sup}},
\qquad k = 6 \ \text{(default)},
\qquad c_{\mathrm{sup}} \approx 2\text{–}3
\qquad \Longrightarrow \qquad
c_{\mathrm{phys}} \gtrsim 8\text{–}9 .
$$

So **8 physical cores is the practical floor**. Sixteen is not a requirement; it is
headroom to raise $k$ or to enable the sidecar. Note the SMT correction when sizing
cloud instances, where quoted vCPUs are hardware threads:

$$
c_{\mathrm{phys}} \;=\; \tfrac{1}{2}\,\bigl(\#\text{vCPU}\bigr)
\qquad \text{(hyperthreaded }x86\text{)} .
$$

A "16 vCPU" instance therefore supplies 8 physical cores, which is the floor above
and not the headroom configuration.

Related throttles observed in the tree: the kernel build is pinned to
`CARGO_BUILD_JOBS=2`, and `build_public_tablet_viewer.py` throttles Lean/Lake to one
job with `nice -n 19`, idle I/O priority, and CPU affinity to core 0.

---

## 4. Sizing model

$$
\mathrm{RAM} \;\approx\; R_{0} \;+\; k\,\mu_{L} \;+\; a\,\mu_{A} \;+\; g\,(\mu_{L}+\mu_{A}),
$$

$$
\mathrm{Disk} \;\approx\; D_{\mathrm{tool}} + D_{\mathrm{mathlib}} + (1+g)\,D_{\mathrm{ws}}
+ D_{\mathrm{hist}} + S_{\mathrm{swap}},
$$

$$
\begin{aligned}
R_{0} &= \text{supervisor} + \text{checker server} + \text{tmux} + \text{viewer} \approx 2\text{–}4\ \mathrm{GB}, \\
k &= \mathtt{TRELLIS\_LEAN\_PARALLELISM} \quad (\text{default } 6), \\
\mu_{L} &= \text{per-thread Lean elaboration peak; documented as reaching tens of GB}, \\
a &= |\text{worker}| + |\text{reviewer}| + |\text{verification lanes}| \quad (\text{concurrent agent CLIs}), \\
\mu_{A} &\approx 0.5\text{–}1\ \mathrm{GB} \ \text{per Node/Rust CLI process}, \\
g &= \mathtt{sidecar.daemon.grunts} \quad (\text{default } 2, \ \textbf{disabled}), \\
D_{\mathrm{ws}} &= \text{workspace clone including \texttt{.olean} copies, one per grunt}.
\end{aligned}
$$

**Reading the model.** The term $k\,\mu_{L}$ dominates, and $\mu_{L}$ is heavy-tailed
rather than additive-average — which is precisely why the repo gives 32 GB as a floor
rather than a typical figure. Each grunt contributes a *full additional* $(\mu_L+\mu_A)$
plus a workspace clone; hence the documented advice to leave the sidecar off unless the
minimums are comfortably exceeded, since it buys "a modest speedup and some token
savings, not a better chance of formalizing anything."

**Confidence.** The anchors 32 GB / 48 GB / ~100 GB are the repo's own. The quantities
$R_0$, $\mu_L$, $\mu_A$ are *estimates supplied here* for reasoning about how the
requirement scales in $k$ and $g$; they are not measurements from the source tree.

---

## 5. Recommended configurations

Tier 1 and the $c_{\mathrm{phys}}$ floor follow from §2–§3; the RAM figures above 48 GB
are judgment, taking the next commodity DIMM step.

| Tier | Config | Notes |
|---|---|---|
| **1. Minimum viable** | 8 physical cores / **32 GB** / 250 GB NVMe / Ubuntu 26.04 | Sidecar off (`"enabled": false`, the shipped default). Expect memory pressure if a local Loogle also runs. |
| **2. Recommended** | 8–16 physical cores / **64 GB** / 1 TB NVMe | Clears the 48 GB recommendation with margin; headroom for `grunts: 2`. |
| **3. Comfortable** | 16 physical cores / **128 GB** / 2 TB NVMe | `grunts: 4+`, raised `TRELLIS_LEAN_PARALLELISM`. |

### Verified machine options

| Machine | Verified specs | Fits |
|---|---|---|
| Hetzner **AX52** | Ryzen 7 7700, 8C/16T, 64 GB DDR5, 2×1 TB NVMe Gen4 | Tier 2 |
| Hetzner **AX102** | Ryzen 9 7950X3D, 16C/32T, 128 GB DDR5 ECC, 2×1.92 TB NVMe | Tier 3 |
| AWS **`m7i.4xlarge`** | 16 vCPU = **8 physical cores** (Xeon 8488C), 64 GiB | Tier 2, sidecar off. Add ≥250 GB gp3. |
| GCP **`c4-standard-16`** | 16 vCPU = 8 physical cores, **60 GB** (3.75 GB/vCPU) | Between tiers 1 and 2; clears 48 GB but not 64 GB |

Dedicated hardware is substantially cheaper than cloud for a run measured in days.
Two cautions on the cloud rows: 16 vCPU is 8 physical cores, not 16; and obtaining 16
*physical* cores means a 32-vCPU instance, which carries ~128 GB regardless — so tiers
2 and 3 collapse into one another in cloud SKUs while remaining distinct on bare metal.
Prices quoted by third-party aggregators should be re-verified against the vendor.

### Not a supported host

- **macOS** — VM territory. Allocate **≥32 GB to the Linux guest** (so realistically a
  64 GB+ machine), using UTM or Lima with Apple Virtualization and an arm64 Ubuntu 26.04
  guest; all toolchains ship arm64 and run at near-native speed. Prefer a full VM over
  Docker Desktop / OrbStack, since nested `bwrap` needs privileges the container defaults
  deny.
- **KVM guests** — CPU runs at near-native speed; I/O is the penalty that matters. Give
  the guest ≥32 GB and keep its disk image on SSD. Without `/dev/kvm`, QEMU falls back to
  emulation, which is not practical for Mathlib builds.
- **WSL2** — works (Microsoft's kernel carries no userns restriction), but keep the repo
  and runtime in the ext4 rootfs, *not* under `/mnt/c`.

---

## 6. Distro gate: unprivileged user namespaces

The sandbox is a hard prerequisite — there is deliberately no unsandboxed fallback — and
distros differ on whether stock policy permits unprivileged userns. Probe any candidate
machine as an ordinary user:

```bash
bwrap --unshare-user --ro-bind / / true && echo sandbox-ok
sysctl kernel.apparmor_restrict_unprivileged_userns   # only if the above fails
```

- **No root needed at any point:** Ubuntu 26.04 LTS (recommended) and 25.04+, Ubuntu
  22.04, Linux Mint 22.x, Pop!_OS 24.04, Debian 12+, Fedora, RHEL 8/9/10 and derivatives,
  openSUSE, NixOS, Arch (stock kernels), WSL2.
- **One-time root sysctl required:** Ubuntu 23.10, 24.04 LTS, 24.10 — these ship the
  userns restriction with no bwrap AppArmor profile.
- On the profile-based Ubuntu releases, use the **distro-packaged** `/usr/bin/bwrap`; a
  self-built binary is blocked by the same restriction. Probe with `bwrap`, not
  `unshare -r`.
- On `linux-hardened`, and on DISA-STIG/OSPP-hardened RHEL images
  (`user.max_user_namespaces=0`), unprivileged userns is blocked.

---

## 7. Two constraints that bind harder than the specs

**7.1 Use a dedicated machine.** The repo is explicit: Trellis runs agent CLIs "fully
autonomously with approvals disabled," and "the `bwrap` sandbox is containment, not a
hard boundary" — bursts run as the operator's own user, with network access and read
access to provider credentials (`~/.codex`, `~/.claude`, `~/.gemini` are bind-mounted
read-only into the burst). The stated requirement: *only install and run Trellis on a
dedicated machine with no private or valuable data.* This argues for a disposable cloud
box or dedicated server over a personal workstation, independently of any spec in §5.

**7.2 The binding budget is tokens, not hardware.** The shipped
`examples/trellis.config.json` runs `codex`/`gpt-5.6-sol` at `effort: "xhigh"` across
seven lanes — `worker`, `easy_worker`, `hard_worker`, `reviewer`, `stuck_math_audit`, and
the `correspondence`/`soundness`/`substantiveness` verification lanes — with
`burst_timeout_seconds: 14400` (4 h) and `max_cycles: 0` (unbounded). Grunts default to
`gpt-5.6-luna` with `attempt_wall_seconds` of 3600–5400. A commodity workstation runs the
harness; what is required alongside it is a provider plan tolerating sustained headless
autonomous use over days.

---

## 8. Pre-purchase / pre-launch checklist

```bash
# 1. Sandbox viability (§6) — as an ordinary user, on the candidate machine.
bwrap --unshare-user --ro-bind / / true && echo sandbox-ok

# 2. Provider CLIs and toolchains resolve in the launching shell.
which codex claude gemini lake node

# 3. Provider preflight — cheap, before committing to a real run.
python3 -m trellis.provider_check --config <repo>/trellis.config.json
```

Authenticate each CLI **as the operator account that runs Trellis**, so tokens land in
that account's home: `gemini` writes `~/.gemini/oauth_creds.json`, `claude` writes
`~/.claude/.credentials.json`, `codex` writes `~/.codex/auth.json`. Authenticating as a
different user means the sandbox cannot see the tokens and every burst fails.

---

## 9. Confidence summary

| Claim | Status |
|---|---|
| No GPU; hosted provider CLIs only | **Sourced** — repo structure and documentation |
| 32 GB min / 48 GB recommended; ~100 GB SSD; Linux-only; toolchain versions | **Sourced** — `INSTALLATION.md` |
| Sidecar off by default and raises all requirements | **Sourced** — `README.md` §10, `examples/trellis.config.json` |
| $k=6$ default Lean parallelism | **Sourced** — `trellis/checker/server.py:118` et al. |
| $c_{\mathrm{phys}} \gtrsim 8$ | **Derived** from $k=6$ (§3) |
| 64 GB / 128 GB tiers; $R_0,\mu_L,\mu_A$ | **Judgment** — not documented anywhere in the tree |
| Named machine specs | **Verified** against vendor/aggregator sources; prices indicative only |

Authoritative Lean/Mathlib memory figures from the `leanprover-community` Zulip archive
could not be consulted when this note was written (network egress restriction), so §4's
$\mu_L$ remains unvalidated against community measurements. Third-party Lean projects
independently cap Lean at 8 threads (`-j8` / `LEAN_NUM_THREADS=8`) on Mathlib-importing
builds, which is mild corroboration that $k=6$ targets a similar regime — anecdotal, not
authoritative.

---

## References

1. Trellis source tree — [github.com/wpegden/trellis](https://github.com/wpegden/trellis) @ `77c0e3e`:
   `INSTALLATION.md` §"System requirements", §"Choosing a distro"; `README.md` §10
   (Closure Sidecar); `examples/trellis.config.json`; `trellis/checker/server.py:118`;
   `SECURITY.md`.
2. *(Auto)formalization is supposed to be easy: Trellis process semantics for spelling out
   rigorous proofs* — [arXiv:2606.09674](https://arxiv.org/abs/2606.09674).
3. AWS — [M7i instance types](https://aws.amazon.com/ec2/instance-types/m7i);
   [`m7i.4xlarge` detail](https://sparecores.com/server/aws/m7i.4xlarge).
4. GCP — [machine families resource guide](https://docs.cloud.google.com/compute/docs/machine-resource);
   [`c4-standard-16` detail](https://sparecores.com/server/gcp/c4-standard-16).
5. Hetzner — [AX52](https://www.hetzner.com/dedicated-rootserver/ax52/);
   [AX102 announcement](https://www.hetzner.com/pressroom/new-amd-ryzen-7950-server/);
   [AX line configurations](https://docs.hetzner.com/robot/dedicated-server/server-lines/ax-server/).
6. Lean — [mathlib4 README](https://github.com/leanprover-community/mathlib4/blob/master/README.md);
   [Lake README](https://github.com/leanprover/lean4/blob/master/src/lake/README.md);
   [Loogle](https://github.com/nomeata/loogle).
