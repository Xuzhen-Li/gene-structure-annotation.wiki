# Start tonight (Classroom)

## What to submit tonight

1. Generate and **read** `my_plan.md` (from `flow.py` + your answers).
2. Optionally list real paths in `config/local.env` (every `/path/to` replaced).
3. Know what L1 ticks mean on the checklist — you do **not** need to finish them tonight.

That is the **Classroom / honest stop**.

## What is NOT tonight

- Do **not** run BRAKER, Liftoff, EVM, or full QC as the classroom deliverable.
- Do **not** paste `RUN=1` blocks until you have reviewed the printed commands and have cluster/containers + data.
- Do **not** treat a thin Home / README skim as “done” without opening `my_plan.md`.

## When ready (after review)

Walk stages in `my_plan.md` with **`RUN=1` only after review**. Default with RNA+proteins and no close ref: branch **S1**.

## `print_qc` honesty

`python3 pipeline/print_qc_commands.py` may print **`[STOP]`** and **`exit 1`** when lineage/paths are still `YOUR_*` placeholders or bare `eukaryota`. That is intentional: fix `local.env` before treating QC as runnable.

See also: [Red-lines](Red-lines) · [Home](Home)
