# configs/tas budget sweep (FairSharingRefill)

- Commit `31305a3ae` (kubernetes-sigs/kueue#21399), `make run-tas-performance-scheduler` with
  `SCALABILITY_EXTRA_ARGS="--qps=1000 --burst=2000"`, `SCALABILITY_ENABLE_FAIR_SHARING=1`,
  `SCALABILITY_SCRAPE_INTERVAL=1s`; refill runs add `SCALABILITY_ENABLE_FAIR_SHARING_REFILL=1 SCALABILITY_REFILL_BUDGET=<n>`.
- `time-tas-<setting>-r<round>`: logs off (`NO_SCALABILITY_KUEUE_LOGS=1`), 5 rounds.
  Order: r1 off 0 8 2 4; r2 0 2 off 4 8; r3 2 4 0 8 off; r4 4 8 2 off 0; r5 8 off 4 0 2.
  b0-r4 and b8-r5 were redone after the V(3) runs because the host slept during the originals.
- `v3-tas-<setting>-r1`: `--withLogsLevel=3`, one run per setting, after the timing runs.
- Each folder: `summary.yaml`, `cqStates.csv`, `minimalkueue.stats.yaml`, gzipped `wlStates.csv`,
  and `calib.txt` (fixed CPU loop before/after the run: single thread, and 16 processes, in seconds).
- Host: i9-13900KF (32 threads), 64 GiB RAM, WSL2 (kernel 6.18, 31 GiB for the VM), Go 1.27.4.
