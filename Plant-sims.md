# Plant sims (print-first)

![Three plant lines](https://raw.githubusercontent.com/Xuzhen-Li/gene-structure-annotation/main/docs/figures/plant_sim_three_lines.png)

Three **print-first** setups under [`examples/plant_sim/`](https://github.com/Xuzhen-Li/gene-structure-annotation/tree/main/examples/plant_sim). They do **not** download genomes or run BRAKER — they show plan / QC surfaces.

| ID | Species | Stress |
|----|---------|--------|
| **01** | Vitis | S1 + **S7** overlay; trusted TE; no forced A4 |
| **02** | Oryza | Plain **S1**; non-grape EDTA/lineage (no Vitis `--u`) |
| **03** | Solanum | **S11** when `close_curated_ref: true` + trusted near GFF |

Regenerate:

```bash
python3 pipeline/flow_tool/flow.py --answers examples/plant_sim/01_vitis_s1_s7/answers.sim.yaml --emit-commands -o examples/plant_sim/01_vitis_s1_s7/plan.md
# same for 02_oryza_s1 and 03_solanum_s11
```

Paired function sims live in the sibling function repo.

[Home](Home) · [Choose-branch](Choose-branch)

For Solanum / close-ref line: complete [S11 gap-fill — Done when](Choose-branch#s11-gap-fill--done-when) before claiming full S11.
