# Start tonight (structure)

Classroom / honest stop. Full hard list: [Red-lines](Red-lines).

**Offline (in clone):** [`docs/CLASSROOM_TONIGHT.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/CLASSROOM_TONIGHT.md) mirrors Done when + submit + `print_qc` STOP.

## Before you click `flow.py`

1. Clone [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation).
2. Copy `pipeline/flow_tool/answers.example.yaml` → `my_answers.yaml` and answer the yes/no evidence questions.
3. Optional: copy `config/example.env` → `config/local.env` and list paths (placeholders are OK if you **stop** tonight).

```bash
python3 pipeline/flow_tool/flow.py --answers my_answers.yaml -o my_plan.md
```


## Accept & stop — no Done when ⇒ no cluster

**Tonight deliverable (filename locked):** `my_plan.md` only (± path/DB list in `local.env`).

| Gate | Rule |
|------|------|
| Classroom | Hand in `my_plan.md`. Do **not** claim L1 / F-L1 / finished BRAKER / IPS. |
| Before any `RUN=1` | [Done when](#done-when) on this page **and** METHODS checklist / oral [Concepts](Concepts) checks as applicable must be ticked. |
| `python3 pipeline/print_qc_commands.py` | Must exit **0** with **no** `[STOP]` (no `YOUR_*`, bare `eukaryota`, empty `PROTEINS_FA`). Otherwise **no cluster**. |

Unchecked Done when = **forbidden** to paste `RUN=1` / sbatch.

## Done when

- [ ] You generated and **read** `my_plan.md` (stages make sense).
- [ ] Paths in `local.env` are listed **or** honestly left empty for tonight.
- [ ] You can say one line: write `grade=` and `status=` separately (never `status=L1`). Oral: [Concepts](Concepts).


## Tonight: print only · Later: `RUN=1` (Snakemake `-np` tone)

| Box | Do |
|-----|-----|
| **Tonight** | `flow.py` → read plan; optional `python3 pipeline/print_qc_commands.py` — if `[STOP]` / exit 1, **stop** |
| **Cluster later** | Fix real env, then `RUN=1 bash pipeline/…` only after review |

Do not mix the two boxes into one “tool table.”

## When ready (after class)

Before A0 / any soft-mask `RUN=1`: tick [Soft-mask — Done when](Soft-mask-TE#soft-mask--done-when-before-a0--run1) + [`TRUSTED_TE_PATH.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/TRUSTED_TE_PATH.md) (real sha256).

Walk stages in `my_plan.md` with **`RUN=1` only after review**. Default with RNA+proteins and no close ref: branch **S1**.

If `python3 pipeline/print_qc_commands.py` prints `[STOP]` and exits 1 (`YOUR_*`, bare `eukaryota`, empty `PROTEINS_FA`), fix `local.env` — do not paste `RUN=1` yet.

Optional literacy: [Helixer ↔ BRAKER compare](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/COMPARE_HELIXER_BRAKER.md) (classroom S13; print plans only).

## Keypoints

1. **`my_plan.md` is tonight’s deliverable** — not BRAKER / Liftoff.
2. **S11 ≠ S11-lite** — lift+gap-fill may reach L1; lift-only stays provisional.
3. **`[STOP]` means fix env** — placeholders are not a runnable QC plan. Browsing with `--env config/example.env` **will** show `[STOP]` — **expected**, not a broken printer.

[Home](Home) · [Concepts](Concepts) · [Choose-branch](Choose-branch) · [Red-lines](Red-lines)
