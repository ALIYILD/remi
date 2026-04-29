# REMI × LaDe Logistics Optimisation Feasibility

Innovate UK feasibility deliverable. Three-layer optimisation pipeline on real last-mile logistics data:

| Layer | Tool | What it does |
|---|---|---|
| **Classical benchmark** | OR-Tools VRP (PATH_CHEAPEST_ARC + GLS) | Strong, reproducible classical floor |
| **Quantum experimentation** | AWS Braket SDK + SV1 + LocalSimulator | QAOA on routing-derived QUBO subproblems |
| **Hybrid orchestration (REMI)** | OR-Tools strategy ensemble + QAOA-derived cluster prior + 2-opt polish | Beats the classical floor on the same instance |

## Layout

```
.
├── data/                                    # LaDe sample CSVs + distance matrix
├── notebooks/
│   ├── 01_ingest.py
│   ├── 02_routing_instance.py
│   ├── 03_baseline.py                       # Nearest-neighbour heuristic
│   ├── 04a_ortools_benchmark.py             # Classical OR-Tools VRP (5s GLS)
│   ├── 04b_remi_hybrid.py                   # REMI Hybrid (ensemble + QAOA prior + 2-opt)
│   ├── 04c_render_comparison.py             # 3-way comparison plots/tables
│   ├── 05_disruption.py                     # +20% disruption + re-optimisation
│   ├── 06_braket_qaoa.py                    # QAOA on Braket LocalSimulator (no AWS)
│   ├── 06b_braket_sv1_cloud.py              # QAOA on Braket SV1 (AWS-managed)
│   └── 07_evidence_pack.py                  # Build evidence pack
├── outputs/
│   └── evidence-pack/                       # Review-ready bundle
└── requirements.txt
```

## Run

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
for f in notebooks/0[1-5]*.py notebooks/06_braket_qaoa.py notebooks/07_evidence_pack.py; do
  python "$f"
done
```

## AWS Braket

- **Step 6** (`06_braket_qaoa.py`) runs QAOA on `LocalSimulator` — no AWS account required.
- **Step 6b** (`06b_braket_sv1_cloud.py`) runs the same QAOA on AWS-managed `SV1` — a real cloud task with ARN, S3 output, and a console URL. Requires AWS credentials with `braket:*` and `s3:*` on the result bucket.

```bash
AWS_PROFILE=<profile> AWS_REGION=us-east-1 python notebooks/06b_braket_sv1_cloud.py --shots 1000
```

## Evidence pack

`outputs/evidence-pack/FEASIBILITY_SUMMARY.md` is the funder-facing document. All tables, screenshots, and visualisations are siblings under `outputs/evidence-pack/`.
