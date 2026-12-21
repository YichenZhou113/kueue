# TAS contention scenarios (FairSharingRefill)

- Commit `31305a3ae` (kubernetes-sigs/kueue#21399), `make run-tas-performance-scheduler` with
  `SCALABILITY_TAS_GENERATOR_CONFIG=<config>`, `SCALABILITY_EXTRA_ARGS="--qps=1000 --burst=2000"`,
  `SCALABILITY_ENABLE_FAIR_SHARING=1`, `SCALABILITY_SCRAPE_INTERVAL=1s`; refill runs add
  `SCALABILITY_ENABLE_FAIR_SHARING_REFILL=1 SCALABILITY_REFILL_BUDGET=<n>` (`b2`, `b8`).
- `configs/`: the generator configs used. `tas-contended.yaml` and `tas-backlog.yaml` are the final ones;
  `tas-backlog-500ms.yaml` is the backlog config with the original 500 ms runtime; `tas-backlog-halfcap.yaml`
  and `tas-backlog-long.yaml` are the two controls.
- `final/`: the final configs. `time-<config>-<setting>-r<round>` are timing runs with logs off
  (`NO_SCALABILITY_KUEUE_LOGS=1`), 5 rounds per config. Order: r1 off b2 b8; r2 b2 b8 off; r3 b8 off b2;
  r4 off b8 b2; r5 b2 off b8. `v3-<config>-<setting>-r1` are `--withLogsLevel=3` runs after the timing runs.
- `runtime-500ms/`: `tas-backlog-500ms`, same layout and order. `v3-backlog-admission-timeline.txt` has
  per-workload latency segments and admissions per second from the V(3) logs of off and b2.
  The V(3) run `v3-tas-backlog-b8-r1` spans a WSL clock resync; its timestamps are unreliable, so only its
  counts were used.
- `controls/`: `tas-backlog-halfcap` (deep queue may borrow up to 2,048 CPU) and `tas-backlog-long` (3 s
  runtime), off and b8, 3 rounds (r1 off b8, r2 b8 off, r3 off b8; halfcap, then long), plus one V(3) run
  each for halfcap. `v3-halfcap-admission-timeline.txt` as above.
- Each run folder: `summary.yaml`, `cqStates.csv`, `minimalkueue.stats.yaml`, gzipped `wlStates.csv`,
  and `calib.txt` (fixed CPU loop before/after the run: single thread, and 16 processes, in seconds).
- Host: i9-13900KF (32 threads), 64 GiB RAM, WSL2 (kernel 6.18, 31 GiB for the VM), Go 1.27.4.
