# Start tonight (structure)

Classroom / honest stop. Full hard list: [Red-lines](Red-lines).

## Before you click `flow.py`

1. Clone [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation).
2. Copy `pipeline/flow_tool/answers.example.yaml` → `my_answers.yaml` and answer the yes/no evidence questions.
3. Optional: copy `config/example.env` → `config/local.env` and list paths (placeholders are OK if you **stop** tonight).

```bash
python3 pipeline/flow_tool/flow.py --answers my_answers.yaml -o my_plan.md
```

## Done when

- [ ] You generated and **read** `my_plan.md` (stages make sense).
- [ ] Paths in `local.env` are listed **or** honestly left empty for tonight.
- [ ] You can say one line: write `grade=` and `status=` separately (never `status=L1`).

## When ready (after class)

Walk stages in `my_plan.md` with **`RUN=1` only after review**. Default with RNA+proteins and no close ref: branch **S1**.

If `print_qc_commands.py` prints `[STOP]` and exits 1 (`YOUR_*`, bare `eukaryota`, empty `PROTEINS_FA`), fix `local.env` — do not paste `RUN=1` yet.

## Keypoints

1. **`my_plan.md` is tonight’s deliverable** — not BRAKER / Liftoff.
2. **S11 ≠ S11-lite** — lift+gap-fill may reach L1; lift-only stays provisional.
3. **`[STOP]` means fix env** — placeholders are not a runnable QC plan.

[Home](Home) · [Choose-branch](Choose-branch) · [Red-lines](Red-lines)
