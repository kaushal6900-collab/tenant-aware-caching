# Tenant-Aware Caching in Programmable Data Planes

Welcome to the source code repository for the **M.Tech Project: Tenant-Aware Caching in Programmable Data Planes**.

This project provides a simulation environment in `ns-3` to evaluate network caching architectures and an advanced tenant-isolated caching mechanism (`DynamicWeightedEviction`) that guarantees prioritization for premium tenants during network congestion.

## Prerequisites & Dependencies

The code has been tested with the following versions:
* macOS
* NS 3.36.1
* Boost 1.74
* Z3 4.8.12

To install standard dependencies on macOS (using Homebrew):

```bash
brew install z3 boost
```

---

## 1. Build and Setup

The provided build script automates downloading NS-3, unpacking datasets, applying patches, and building the simulator in optimized mode.

To set up and compile the project for the first time, **run this from the project root directory (`tenant aware caching/`):**
```bash
./build.sh
```

*(Optional) If you modify the core code later and need to recompile manually without redownloading datasets, run this from the project root directory:*
```bash
cd ns3
./ns3 build
```

---

## 2. Running the Simulations

After building the project, export your NS-3 path by **running this from the project root directory (`tenant aware caching/`):**
```bash
source ./set-ns3-home.sh
```

Navigate to the results directory and grant execute permissions to the Python evaluation scripts to prevent "permission denied" errors. **Run this from the project root directory (`tenant aware caching/`):**
```bash
cd ns3/scratch/switchv2p/results
chmod +x *.py
```

### A. Running the Tenant-Aware Evaluation
This evaluates the tenant-aware memory sharing via `DynamicWeightedEviction` to protect premium latency-sensitive tenants.

**Step 1: Execute the tenant evaluation:**
*(Command runs base, static, and dynamic partitioning across memory budgets)*
**Run this from the `ns3/scratch/switchv2p/results` directory:**
```bash
./run.py -w websearch --tenantEval --maxProc 4
```

**Step 2: Generate summaries (JSON/CSV):**
**Run this from the `ns3/scratch/switchv2p/results` directory:**
```bash
./analyze_tenant_eval.py ./websearch_tenant_eval \
   --out-json ./websearch_tenant_eval_summary.json \
   --out-csv ./websearch_tenant_eval_summary.csv
```

**Step 3: Plot the metric figures:**
**Run this from the `ns3/scratch/switchv2p/results` directory:**
```bash
./plot_tenant_metrics.py ./websearch_tenant_eval_summary.json --out-dir ./plots
```
This generates graphs highlighting the FCT reduction and hit-rate improvements in the `plots/` folder.

### B. Running the Base Workloads
To run other base experiments, **run this from the `ns3/scratch/switchv2p/results` directory:**

For standard mode:
```bash
./run.py -w hadoop
```

For gateway mode (only supports `hadoop` workload):
```bash
./run.py -w hadoop --gw
```

For topology mode (only supports `hadoop` workload):
```bash
./run.py -w hadoop --topo
```

* `<WORKLOAD>` options for standard mode: `hadoop`, `websearch`, `alibaba`, `microburst`, `video`.
* **Important:** Open `run.py` and modify `MAX_PROC` to match the number of cores on your machine to avoid out-of-memory (OOM) errors.

---

## 3. Output Metrics Breakdown

Simulation metrics are stored in subfolders named after the workload. The `results.json` output encompasses traditional switch tracking as well as **Tenant-level metrics**:

* **Tenant Output:** `tenant_to_cache_hits`, `tenant_to_cache_lookups`, `tenant_to_hit_rate`, `tenant_to_avg_fct`.
* **Standard Output:** `total_tx_packets`, `total_rx_packets`, `total_dropped_packets`, `total_gw_packets`.
* **Delay Metrics:** `avg_fpl` (First Packet Latency), `avg_fct` (Flow Completion Time), `avg_packet_latency`, `avg_packet_hops`.

---

