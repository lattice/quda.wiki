QUDA includes an internal Hybrid Monte Carlo (HMC) layer that exercises the GPU-resident gauge / fermion / momentum infrastructure end-to-end. It began life as a development and validation harness for solver-acceleration work (notably MG with [Eigenspace Tracking](https://github.com/lattice/quda/wiki/Eigenspace-Tracking)) and has since grown into a functioning HMC in its own right: two-flavour pseudofermion forces for **Wilson, Wilson-clover, twisted-mass (degenerate singlet), and twisted-clover (degenerate singlet)**, four symplectic integrators, MG-preconditioned solves with automatic re-setup, and Metropolis accept/reject — all validated statically (per-link and directional force oracles at the 1e-7 level, exact heatbath identities) and dynamically (dH ∝ dt^p at the theoretical integrator order for every action × integrator combination; see [Validation](https://github.com/lattice/quda/wiki/HMC-Utilities#validation-dh-scaling-studies)).

> ### Status: working, under review
>
> The HMC layer works well within its supported scope and is validated to the level documented on this page. It should nevertheless be regarded as **work in progress**: it is new code awaiting deep scrutiny from the QUDA review team, and interfaces and conventions may still move in response. For production ensemble generation the mature path remains driving QUDA from an established lattice code (Chroma, tmLQCD, MILC, ...) via the inverter / force C-API.
>
> Supported now:
>
> * **Wilson, Wilson-clover, twisted-mass and twisted-clover (degenerate singlet) two-flavour HMC** — complete forces (hopping + clover-sigma + per-action TrLog determinant terms), heatbath, action, all four integrators, MG integration.
>
> Not yet available (out of scope for the current contribution):
>
> * **Non-degenerate twisted doublets** (ε ≠ 0) — the underlying kernels exist; the force/heatbath layer is singlet-only.
> * **Staggered, HISQ, asqtad HMC.**
> * **Domain-wall and Möbius HMC.**
> * **Multi-flavour / RHMC / rational forces** (n_f ≠ 2).
> * **Hasenbusch mass preconditioning, multiple pseudofermions per flavour** (planned next).
> * **Stout / HEX / link smearing inside the action.**

## Contents
1. [What is provided](https://github.com/lattice/quda/wiki/HMC-Utilities#what-is-provided)
2. [Test-suite coverage](https://github.com/lattice/quda/wiki/HMC-Utilities#test-suite-coverage)
3. [CLI parameters](https://github.com/lattice/quda/wiki/HMC-Utilities#cli-parameters)
4. [Example invocations](https://github.com/lattice/quda/wiki/HMC-Utilities#example-invocations)
5. [Saved gauges and checkpoints](https://github.com/lattice/quda/wiki/HMC-Utilities#saved-gauges-and-checkpoints)
6. [What this is *not*](https://github.com/lattice/quda/wiki/HMC-Utilities#what-this-is-not)

## What is provided

### Integrators

Polymorphic `Integrator` hierarchy (`include/hmc_integrator.h`, `lib/hmc_integrator.cpp`) with a common factory + `getOrCreateIntegrator` cache that survives across trajectories so per-integrator persistent state (e.g. nested-FGI's coarse deflation manager) is not torn down and rebuilt every trajectory.

| Integrator | Description | Order | CLI |
|------------|-------------|-------|-----|
| `LeapfrogIntegrator` | Standard 2nd-order PQP leapfrog. | 2 | `--hmc-integrator 0` |
| `OmelyanIntegrator` | 2nd-order minimum-norm Omelyan, `λ = 0.1931833...` | 2 | `--hmc-integrator 1` |
| `FGIntegrator` | 4th-order Hessian-free force-gradient (Yin–Mawhinney / Schäfers; PQPQP_FG, `λ=1/6`, `ξ=1/72`). | 4 | `--hmc-integrator 2` |
| `NestedFGIIntegrator` | 4th-order force-gradient outer + leapfrog/Omelyan inner. Uses a `LowModeForce` inner approximation built from a coarse-grid deflation manager, allowing the inner timescale to skip the expensive fine-grid solve. Required when MG is enabled. | 4 | `--hmc-integrator 3` |

The Hessian-free force-gradient term follows Schäfers et al. (arXiv:2501.17632 Eq. 8) with the appropriate convention mapping for QUDA's force sign convention. The implementation invalidates and rebuilds the extended-gauge halo around the gauge-displacement step inside the FG sub-step (a missing rebuild was a real bug encountered during development).

### Forces and actions

Two-flavour even-odd-preconditioned pseudofermion forces are provided for **Wilson, Wilson-clover, twisted-mass (degenerate singlet), and twisted-clover (degenerate singlet)**, all through one action-generic entry point.

| Function | File | Purpose |
|----------|------|---------|
| `computeEOFermionForce` | `lib/hmc.cpp` | Action-generic EO fermion force: hopping term for all actions, plus the clover-sigma and (twisted) TrLog terms for clover-type actions. Fields are built dagger-explicitly (`Dagger(DAG_YES)` + PC `Dslash` under asymmetric matpc), which handles the twisted μ → −μ flip that a γ₅-sandwich cannot. |
| `computeFermionAction` / `computeEOFermionAction` | `lib/hmc.cpp` | Pseudofermion action `S_f = φ†(M̂†M̂)⁻¹φ` plus the per-action determinant term (`−2·TrLog[C_oo]` clover, `−TrLog[(C²+μ̃²)_oo]` twisted clover). MG-enabled path uses the γ₅ two-pass with the μ-flip twisted actions require (pass 1 solves `M(−μ)`). |
| `generateEOPseudofermion` | `lib/hmc.cpp` | Heatbath `φ = M̂†η` from Gaussian `η`, so `S_f = ‖η‖²` exactly (checked per-configuration by `HMC.HeatbathActionIdentity`). |
| Standard QUDA gauge force | `lib/gauge_force_quda.cu` (existing) | Pure-gauge Wilson plaquette force, called from `Integrator::kick`. |

**Force convention.** With QUDA's momentum machinery (`momAction` `T = ¼Σ_a p_a²` in Gell-Mann components, MD flow `U' = exp(dt·P)U`), conservation of `H = T + S` requires the *stored* force to satisfy `F_a = −2·∂S/∂u_a` — the same convention the production gauge force obeys. All fermion-force coefficients are derived under this convention and pinned by three static oracles (per-link, directional, gauge-consistency) plus the dynamical `dH ∝ dt^p` arbiter (see Validation below).

**State-refresh discipline.** `gaugePrecise` is a ghost-padded field whose pads only `loadGaugeQuda` fills; the Dirac operators read the pads. Every device-side gauge write in the HMC path (drift, nested inner step, force-gradient excursion and restore, Metropolis reject-restore) must be followed by the full refresh — ghost exchange, sloppy-gauge sync, extended-gauge rebuild, in-place clover recompute (computed at double, demoted) and in-place sloppy-clover family refresh. This is centralised in `hmcRefreshResidentGaugeState` (`lib/hmc_integrator.cpp`); skipping any element produces a dt-independent dH plateau that pointwise force tests at the initial gauge cannot see. In-place is mandatory throughout: reallocating any of these fields dangles pointers an MG hierarchy captured at setup.

The C-API is `hmcTrajectoryQuda` (one trajectory) and `hmcRunQuda` (multi-trajectory loop with Metropolis accept/reject, optional thermalisation, optional checkpointing).

### MG re-setup integration

The HMC loop is the natural test bed for MG-preconditioner staleness. Three update modes are wired into `hmcRunQuda`:

| Mode | Trigger | Cost | Description |
|------|---------|------|-------------|
| Thin update | every accepted trajectory | cheapest | Coarse Dirac rebuilt from new gauge; null vectors and prolongator preserved. |
| Standard refresh | iter-ratio trip OR `--hmc-mg-setup-interval N` | medium | Existing null vectors polished with `--mg-setup-maxiter-refresh N` CG iters; prolongator and coarse Dirac rebuilt. |
| Pool refresh (with [Eigenspace Tracking](https://github.com/lattice/quda/wiki/Eigenspace-Tracking)) | as standard refresh, plus `--eigentracking-mg-refresh-iters N>=0` | medium-cheap | Existing null vectors replaced from the eigentracker pool, polished `N` CG iters per vector; prolongator and coarse Dirac rebuilt. |
| Full re-setup | `--hmc-mg-setup-interval N` with `thin_update_only=FALSE` and ET disabled | most expensive | Null vectors regenerated from random with `--mg-setup-maxiter` CG iters. |

The 2.0× iter-ratio adaptive trigger is QUDA's default safety net: if per-solve iters exceed 2.0× the early-trajectory baseline, the configured refresh path fires.

### Eigenspace tracking

See the dedicated [Eigenspace Tracking](https://github.com/lattice/quda/wiki/Eigenspace-Tracking) page. The HMC layer is the primary integration site — it is where the tracker's "operator changes between solves" assumption is non-trivially exercised.

## Test-suite coverage

`tests/hmc_test.cpp` registers the following gtest cases. They all run on small lattices (default `4^4`) and complete in seconds; they form the regression net for HMC-side changes.

| Test | What it verifies |
|------|------------------|
| `HMC.ParameterDefaults` | `QudaHMCParam` defaults round-trip through `newQudaHMCParam` / `checkHMCParam`. |
| `HMC.LeapfrogTrajectory` / `HMC.OmelyanTrajectory` / `HMC.ForceGradientTrajectory` / `HMC.NestedFGIParameterSetup` | Each integrator runs a single trajectory without crashing and produces a finite `dH`. |
| `HMC.MultiTrajectoryRun` | `hmcRunQuda` with `n_traj > 1` correctly resets per-trajectory state. |
| `HMC.MGPreconditionedRun` | MG-preconditioned trajectory works end-to-end (single trajectory, smoke-test of all three MG-update modes). |
| `HMC.GaugeForceActionConsistency` | `S(U + dt·F) - S(U) = dt × dS/dU + O(dt²)`; cross-checks the gauge force against finite-difference of the gauge action. |
| `HMC.DirectionalForceTest` / `HMC.PerLinkForceTest` | Per-link numerical derivative of the action vs analytical force. The single most important regression test for any new force kernel. Registered per action (`hmc_force_oracles_{clover,twisted_mass,twisted_clover}` ctest entries) together with degenerate-limit cross-checks (μ → 0 reproduces Wilson/clover, csw → 0 reproduces twisted mass). |
| `HMC.HeatbathActionIdentity` | Exact per-configuration identity `S_f = ‖η‖²` for the pseudofermion heatbath (bilinear part). Catches mis-sampled heatbaths (`φ = M̂η` instead of `M̂†η`) that dH and reversibility tests cannot see, and sharply tests the twisted μ-dagger handling. |
| `HMC.dHStatistics` / `HMC.dHScaling` / `HMC.dHScalingNestedFGI` | Multi-trajectory `<dH>` distributions and `dH ∝ τ·dt^p` scaling for the integrator order `p`. Catches integrator scaling regressions. |
| `HMC.ReversibilityTest` / `HMC.ReversibilityAllIntegrators` | Bit-for-bit reversibility for each integrator (`U(τ)` then `U(-τ)` returns to the starting gauge). |
| `HMC.Production` | Long-running production-style trajectory; configurable via CLI for in-context testing on real lattices. The test harness used for the [Eigenspace Tracking](https://github.com/lattice/quda/wiki/Eigenspace-Tracking) results. |

## Validation: dH scaling studies

Two 8⁴ studies validate every action × integrator combination dynamically (the per-link and directional oracles pin the force normalisation *pointwise*; only `dH ∝ dt^p` scaling ties force, action, `momAction` and integrator together).

**Deterministic hot-start study.** Single trajectory per point from an identical hot start (fixed momentum seed, no thermalisation), four geometric step sizes, least-squares fit of `log|dH|` vs `log dt`:

| action \ integrator | leapfrog (p≈2) | Omelyan (p≈2) | FGI (p≈4) | nested-FGI† |
|---|---|---|---|---|
| Wilson         | 1.998 | 1.999 | 4.006 | 2.420 |
| clover         | 1.998 | 1.999 | 4.005 | 2.011 |
| twisted-mass   | 1.998 | 1.999 | 4.006 | 2.421 |
| twisted-clover | 1.998 | 1.999 | 4.005 | 2.010 |

**Equilibrated study.** Per point: load a 100-sweep β = 6 quenched heatbath lattice, run 5 forced-accept trajectories (dynamical-fermion thermalisation), 5 with Metropolis on (equilibration, discarded), then 5 measured; `⟨|dH|⟩` of the measured five enters the fit. This removes hot-start bias and exercises accept/reject:

| action \ integrator | leapfrog | Omelyan | FGI | nested-FGI (post-fix)‡ |
|---|---|---|---|---|
| Wilson         | 2.189 | 2.000 | 4.040 | 4.074 |
| clover         | 2.094 | 1.999 | 4.054 | 4.071 |
| twisted-mass   | 2.184 | 2.000 | 4.040 | 4.076 |
| twisted-clover | 2.334 | 1.999 | 4.055 | 4.036 |

† The hot-start nested-FGI column was measured **before** the nested force-gradient state-refresh fix and is superseded — see the next section. Its apparent p ≈ 2 was a bug wearing the naive theoretical expectation as camouflage.

‡ Nested-FGI re-measured post-fix on the coarser FGI step grid (n_outer ∈ {4, 6, 9, 14}, i.e. the h⁴-dominated side of the two-term crossover; `n_inner = 3`, all 5/5 accepted at every point): clean effective 4th order for all four actions.

Notes:

* FGI holds clean 4th order for the clover-type actions only if the force-gradient gauge excursion recomputes the clover at the displaced gauge — without it the correction silently degenerates to 2nd order.
* The equilibrated protocol is more than a formality: its Metropolis phase exposed a state-restore bug in the reject path (missing ghost-pad refresh → every post-rejection trajectory ran on a broken operator with a systematic O(500) dH offset) that no fixed-acceptance test had ever exercised. Coarse-step points reject, fine-step points don't — the contaminated points faked a `dt⁹` leapfrog fit until the restore was routed through the standard refresh discipline.
* Mixed precision (double outer, single MG) reproduces double-quality conservation for clover-type nested-FGI once the sloppy-clover family is refreshed in place each step; pure single precision floors at `|dH| ≈ 26` on 8⁴ and is not recommended for clover-type energy bookkeeping.

### Nested-FGI integrator order: (h, m) theory verification

The nested-FGI scheme is structurally the *adapted nested force-gradient* integrator of [Shcherbakov, Ehrhardt, Finkenrath, Günther, Knechtli & Peardon (arXiv:1512.03812)](https://arxiv.org/abs/1512.03812), Eq. (2.11): a 5-stage force-gradient outer scheme (λ = 1/6, middle weight 2/3, ξ = 1/72) whose drift is replaced by `m` fixed leapfrog substeps of the cheap (low-mode) action. The theory prediction is a two-term error surface

    dH(h, m) = a·(h/m)² + b·h⁴ + higher order

— the outer h² term is cancelled by the force-gradient correction, the inner leapfrog leaves an h² term suppressed by 1/m², and the b·h⁴ term is the surviving outer remainder. Asymptotically (h → 0 at fixed m) the scheme is therefore order 2, but with the inner coefficient suppressed it exhibits an *effective order 4* over the practical step-size window.

This was verified directly with a 30-point (h, m) grid — `n_outer ∈ {6…40}` × `m ∈ {1, 2, 3, 6, 12}`, Wilson 8⁴, one deterministic trajectory per point from an identical thermalized start (fixed seed, `tol = 1e-10`), signed dH fitted against the model (`run_nested_fgi_theory.sh` / `fit_nested_theory.py`):

* **Round 1 falsified the surface and found a bug.** dH was *m-independent* (h² coefficient a ≈ 3.85 at every m, p_eff = 2.01 for all m), which the theory forbids: the inner term must scale as 1/m². The culprit was the nested `forceGradientStep`, whose displacement/restore legs predated the state-refresh unification and skipped the ghost exchange (a violation of the state-refresh discipline above) — the central kick's solves read pre-displacement pads and the force-gradient cancellation left an m-independent O(h²) residue.
* **Round 2 (post-fix) matches the theory quantitatively.** Global two-parameter fit: a = −0.68, b = +32.7 with 2.7 % median relative residual over all 30 signed dH values spanning four orders of magnitude. Coefficients fitted on the m ≤ 3 half of the grid blindly predict the m ∈ {6, 12} rows (median error 10 %), *including the dH sign changes* at the predicted crossover h\*(m) = √|a/b|/m. The fixed-h slope in m walks from 0 (b·h⁴ plateau) to −2 (inner term) exactly as the model dictates, and the fixed-m effective exponents — which range from 0.9 to 5.7 through the interference region — are all reproduced by the same two numbers.

Practical corollaries: `n_inner` is a genuine conservation knob (doubling it cuts the inner error term ×4); and near the crossover a single-exponent `dt^p` fit is ill-posed — apparent p anywhere between 2 and 6 is consistent with correct behaviour, so scaling checks of the nested integrator should either fit the two-term model or sit clearly on one side of h\*.

The harnesses (`run_dh_scaling.sh`, `run_dh_scaling_thermalized.sh`, `run_nested_fgi_theory.sh`) drive `HMC.Production` and live alongside the build; the in-tree `HMC.dHScaling` gtest pins the Wilson leapfrog case as a fast regression.

## CLI parameters

The HMC layer adds the following groups to `tests/hmc_test`. `--inv-multigrid true` (and the standard MG parameter group) is required to exercise the MG path.

### Trajectory configuration

| Flag | Description | Default |
|------|-------------|---------|
| `--hmc-integrator <0/1/2/3>` | Leapfrog / Omelyan / FG / Nested-FGI. | `2` (FG) |
| `--hmc-tau <τ>` | Trajectory length. | `1.0` |
| `--hmc-n-steps <N>` | Outer MD steps per trajectory. | `20` |
| `--hmc-beta <β>` | Pure-gauge coupling. | `5.6` |
| `--hmc-n-trajectories <N>` | Total trajectories in `hmcRunQuda`. | `1` |
| `--hmc-thermalization <N>` | Auto-accept (no Metropolis) for the first `N` trajectories. | `0` |
| `--hmc-momentum-seed <seed>` | RNG seed for momentum sampling and Metropolis draws. Same seed → reproducible accept/reject sequence (required for paired comparisons of solver flags). | `0` |
| `--fermion-t-boundary <periodic/anti-periodic>` | Fermion temporal BC. | anti-periodic |

### Gauge I/O

| Flag | Description |
|------|-------------|
| `--hmc-gauge-infile <path>` | Load starting gauge from a LIME-format file (e.g., a Chroma `cfg`). |
| `--hmc-gauge-outfile <path>` | Write final gauge to LIME at the end of the run. |
| `--hmc-checkpoint <N>` | Write a gauge checkpoint every `N` accepted trajectories. |
| `--hmc-checkpoint-prefix <str>` | Prefix for checkpoint filenames. |

### Nested FGI inner timescale

| Flag | Description | Default |
|------|-------------|---------|
| `--hmc-n-inner-steps <N>` | Inner sub-trajectory steps per outer FG step (cheap-force scale). | `5` |
| `--hmc-inner-integrator <0/1>` | Inner integrator: leapfrog (0) or Omelyan (1). | `1` |
| `--hmc-n-defl <N>` | Coarse deflation eigenpair count for the LowModeForce inner approximation. | `8` |
| `--hmc-defl-refresh-interval <N>` | Inner steps between coarse-deflation Rayleigh-Ritz refreshes (0 = frozen). | `0` |

### MG re-setup interaction

| Flag | Description | Default |
|------|-------------|---------|
| `--hmc-mg-setup-interval <N>` | Force MG refresh every `N` accepted trajectories (0 = no periodic refresh). | `0` |
| `--hmc-mg-setup-iter-ratio <r>` | Adaptive trigger: refresh when iters/solve exceeds `r×` baseline. | `2.0` |
| `--hmc-mg-setup-iter-baseline-traj <N>` | Trajectories used to establish baseline. | `5` |

See [Eigenspace Tracking](https://github.com/lattice/quda/wiki/Eigenspace-Tracking) for the full set of `--eigentracking-*` flags.

## Example invocations

### Fast regression test (4^4 Wilson, all integrators)

```
./tests/hmc_test --gtest_filter="HMC.ReversibilityAllIntegrators" \
    --dim 4 4 4 4 \
    --dslash-type wilson --mass -0.5 \
    --prec double --prec-sloppy double --prec-precondition double \
    --verbosity verbose
```

Runs reversibility checks on all four integrators in a few seconds. Use this as the smoke test after any HMC code change.

### Per-link force test

The most stringent regression for force-kernel work. Compares numerical `(S(U + ε·δU) - S(U)) / ε` against the analytical force, link by link.

```
./tests/hmc_test --gtest_filter="HMC.PerLinkForceTest" \
    --dim 4 4 4 4 \
    --dslash-type wilson \
    --prec double --prec-sloppy double --prec-precondition double \
    --verbosity verbose
```

### Production-style trajectory with MG + Eigenspace Tracking

24³×48 Wilson at `m = -0.835` (`κ = 0.158`), nested FGI with 80 outer steps at `τ = 1`, MG with eigentracker pool refresh every accepted trajectory:

```
./tests/hmc_test --gtest_filter="HMC.Production" \
    --dim 24 24 24 48 \
    --prec double --prec-sloppy single --prec-precondition single \
    --prec-null single --prec-eigensolver single --prec-refine single \
    --dslash-type wilson --mass -0.835 \
    --inv-type gcr --solution-type mat-pc --solve-type direct-pc --matpc even-even \
    --niter 5000 --tol 1e-9 \
    --hmc-integrator 3 --hmc-tau 1.0 --hmc-n-steps 80 --hmc-beta 5.6 \
    --inv-multigrid true --mg-levels 2 --mg-block-size 0 4 4 4 4 --mg-nvec 0 24 \
    --mg-setup-inv 0 cgnr --mg-setup-iters 0 2 \
    --mg-setup-tol 0 1e-6 --mg-setup-maxiter 0 2000 --mg-setup-maxiter-refresh 0 100 \
    --eigentracking true --eigentracking-mg-refresh-iters 2 \
    --hmc-mg-setup-interval 1 \
    --hmc-mg-setup-iter-baseline-traj 5 \
    --fermion-t-boundary anti-periodic \
    --hmc-gauge-infile path/to/start.lime \
    --hmc-gauge-outfile path/to/end.lime \
    --hmc-checkpoint 5 --hmc-checkpoint-prefix path/to/ckpt_ \
    --hmc-n-trajectories 20 --hmc-momentum-seed 67890
```

This is the configuration used to produce the [Eigenspace Tracking](https://github.com/lattice/quda/wiki/Eigenspace-Tracking#results-24x48-wilson-hmc-at-light-mass) results. The matching baseline (no ET) drops the four `--eigentracking-*` lines and `--hmc-mg-setup-interval 1`.

## Saved gauges and checkpoints

LIME-format I/O is supported via the existing QUDA helpers. Gauge files written by this layer can be read by Chroma, tmLQCD, etc., and vice versa. Checkpointing writes the gauge after every `N`-th accepted trajectory, named `<prefix>traj_<n>.lime`.

## What this is *not*

For users surveying QUDA's gauge utilities and deciding whether to use this layer for production running:

* **Not yet review-hardened** — the layer is validated as documented above but is new code under active review; treat conventions and interfaces as subject to change until it has been through the QUDA review process.
* **Not a staggered / HISQ / domain-wall HMC** — no force kernels for these actions are wired into this layer. Production: use MILC + QUDA, CPS + QUDA.
* **Not a multi-flavour or mass-preconditioned HMC** — single-pseudofermion n_f = 2 only, degenerate-singlet twists only. No rational approximation; no Hasenbusch splitting yet (planned); no multi-time-scale separation beyond the nested-FGI inner / outer split.
* **Not a HMC with smeared links in the action** — pure-gauge force is Wilson plaquette only.

If you need any of the above today, drive QUDA from a production HMC code (Chroma, tmLQCD, MILC, ...) via the standard inverter / force C-API. For the supported action set, the layer documented here is a complete, validated HMC and a convenient self-contained harness for solver-side development.
