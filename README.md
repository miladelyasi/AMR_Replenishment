# AMR Replenishment

Research code and synthetic simulation data for **Benchmarking Immediate-Start Dispatch for Autonomous Mobile Robot Line-Side Replenishment in Robotic Compact Storage and Retrieval Systems**, by Milad Elyasi.

**[Download the benchmark code and data](https://github.com/miladelyasi/AMR_Replenishment/releases/download/benchmark-2026-11/benchmark_code_and_data.zip)** · [Release page](https://github.com/miladelyasi/AMR_Replenishment/releases/tag/benchmark-2026-11)

Extract `benchmark_code_and_data.zip` and open `benchmark/README.md`. The archive contains the simulator, instance configurations, seed-level outcomes, per-review logs, and analysis scripts. Its SHA-256 checksum is `7206ce8fa958c93ff71b72b0f0b116af60cd73d8bf9f6cbe8da0dbb8575d7736`.

## Reproduce the numerical results

From the extracted `benchmark/` directory, use Python with NumPy 2.2.6 to run the following commands. Regenerating the tables from the recorded outcomes requires no solver license.

```bash
python code/experiments/analyze_benchmark.py records --out regenerated
python code/experiments/analyze_checks.py checks/records records --out regenerated_checks.json
python code/experiments/analyze_learning.py learning --out regenerated_learning.json
```

The first command reproduces the main benchmark tables, the second reproduces the line-coverage and mission-accounting checks, and the third reproduces the Appendix B numerical comparisons. The archive README gives the dependencies and commands for running fresh simulations, including the Gurobi version used for MILP runs.

## Related study materials

The [shielded rolling-horizon study package](https://github.com/miladelyasi/AMR_Replenishment/tree/50ece2b5de457ee8224b8c5d94c4fcf8a3403461) has its own [reproduction guide](https://github.com/miladelyasi/AMR_Replenishment/blob/50ece2b5de457ee8224b8c5d94c4fcf8a3403461/README.md) and experiment counts. Use the benchmark download above for the immediate-start dispatch results.
