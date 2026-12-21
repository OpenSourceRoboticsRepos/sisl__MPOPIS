# CLAUDE.md

## What this is

MPOPIS (Asmar, Senanayake, Manuel, Kochenderfer, "Model Predictive Optimized Path Integral Strategies", ICRA 2023,
arXiv 2203.16633): a Julia package implementing MPPI (model predictive path integral control) and MPOPI, which inserts
an adaptive importance sampling (AIS) loop into MPPI's importance-sampling step so that fewer samples reach the same
control quality. Policies: `:mppi`, `:gmppi` (MPPI), and the MPOPI variants `:imppi`, `:pmcmppi` (PMC),
`:μaismppi` (μ-AIS), `:μΣaismppi` (μΣ-AIS), `:cemppi` (cross-entropy), `:cmamppi` (CMA-ES). Environments: the
ReinforcementLearning.jl MountainCar (continuous) and CartPole, a nonlinear single-track car racing model (1..N cars),
and MuJoCo gym tasks through EnvPool (Python, via PyCall). Parameters used in the paper are on the GitHub wiki page
"MPOPIS-Details".

## Layout

- `Project.toml` - package `MPOPIS` 0.2.0 (ReinforcementLearning 0.11, Plots, PyCall, CovarianceEstimation, ...);
  no Manifest.
- `src/MPOPIS.jl` - module and exports.
- `src/mppi_mpopi_policies.jl` - all policy types and the MPPI/MPOPI update (`(pol)(env)` returns the next action).
- `src/utils.jl` - covariance estimation helpers, `block_diagm`, ...
- `src/envs/` - `car_racing.jl`, `multi-car_racing.jl`, `car_racing_tracks/` (CSV tracks; `curve.csv` is the
  1.18 km paper track), `envpool_env.jl` (EnvPool wrapper; restores rollouts by replaying the action history),
  `plots.jl`, `make_mujoco_gif.py` (gym rendering of an action CSV).
- `src/examples/` - `simulate_mountaincar`, `simulate_cartpole`, `simulate_car_racing`, `simulate_envpool_env`
  (each prints per-trial rows and a summary: AVE/STD/MED/L95/U95/MIN/MAX of reward, steps, reward/step, time);
  `example_utils.jl` has `get_policy` and `quantile_ci`.
- `gifs/` - README animations.

## Build / run (upstream)

```julia
] add https://github.com/sisl/MPOPIS
using MPOPIS
install_mujoco_requirements()          # pip install envpool into PyCall's Python
simulate_mountaincar(policy_type=:cemppi, num_trials=5)
simulate_car_racing(save_gif=true)
simulate_envpool_env("HalfCheetah-v4"; frame_skip=5, num_trials=2, policy_type=:cemppi, num_steps=50,
                     num_samples=100, ais_its=5, λ=1.0, ce_Σ_est=:ss, seed=1)
```

## Docker (replication)

- `Dockerfile` (`julia:1.9.4-bookworm`; Julia 1.10+ refuses to precompile MPOPIS because `mountaincar_example.jl` overwrites `RLBase.reward(::MountainCarEnv)`): Python venv `/opt/venv` with `numpy<2`, `envpool==0.8.4` (last release with
  cp311 wheels), `gym==0.26.2`, `gymnasium==0.28.1`; `PYTHON=/opt/venv/bin/python` so PyCall uses it. The repository
  is copied to `/mpopis` and `Pkg.develop`ed into a separate environment `/opt/mpopis_env` (`JULIA_PROJECT`), depot
  `/opt/julia`, `JULIA_NUM_PRECOMPILE_TASKS=3`, `GKSwstype=100` (headless GR). Runs as non-root user `mpopis`.
  CPU only; no GPU code in the package.
- `docker/run_demo.sh` (default CMD) -> `docker/run_demo.jl`: runs the authors' `simulate_mountaincar` (MPPI 40
  samples vs MPOPI-CE 20x2, `MC_TRIALS` trials, default 200; paper Fig. 2 used 1000) and `simulate_envpool_env`
  on HalfCheetah-v4 (MPPI 250 samples vs MPOPI-CE 50x5, `HC_TRIALS`=5 trials (paper 10) of `HC_STEPS`=250 steps, frame skip
  5; paper Table II), compares the summary means with the paper and prints `[demo] RESULT: PASS|FAIL`.
  Other variables: `SEED` (1), `RUN_HC` (1), `MPOPIS_OUT` (captured outputs; default a fresh temp dir).

```bash
docker build -t osrr/sisl__mpopis:demo .
docker run --rm --cpus=3 osrr/sisl__mpopis:demo
docker run --rm --cpus=3 -e MC_TRIALS=20 -e RUN_HC=0 osrr/sisl__mpopis:demo        # quick check
docker run --rm -it osrr/sisl__mpopis:demo julia -e 'using MPOPIS; simulate_car_racing(num_trials=1, num_steps=100)'
```
