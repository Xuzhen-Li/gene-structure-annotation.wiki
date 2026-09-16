# gene-structure-annotation

Print-first gene **structure** annotation (GFF + proteins). Not functional GO/KEGG — that is the sibling [gene-function-annotation](https://github.com/Xuzhen-Li/gene-function-annotation/wiki).

## Start here

| Need | Open |
|------|------|
| Three steps + Classroom stop | [README](https://github.com/Xuzhen-Li/gene-structure-annotation#three-steps-start-here) |
| Chinese shortest path | [`docs/zh/`](https://github.com/Xuzhen-Li/gene-structure-annotation/tree/main/docs/zh) |
| Branch chooser (S1 / S11 / …) | [`docs/SCENARIOS.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/SCENARIOS.md) |
| Release gates L0/L1/L2 | [`docs/EVALUATION.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EVALUATION.md) · [checklist](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EVALUATION_CHECKLIST.md) |
| Plant print-first sims | [`examples/plant_sim/`](https://github.com/Xuzhen-Li/gene-structure-annotation/tree/main/examples/plant_sim) |

## One-glance map

- **S1** — RNA + proteins, no close curated ref (BRAKER + compare).
- **S11** — close curated ref GFF → **liftover-first + gap-fill** (may reach L1).
- **S11-lite** — lift-only → `grade=L0` + `status=provisional` (not L1).
- Overlays (S7 tandem/NLR windows, …) are not a primary branch.

## Honest classroom stop

Finish `my_plan.md` (± list paths in `local.env`). That is enough for tonight without BRAKER/Liftoff. Use `RUN=1` only after reviewing printed commands.

## Note

Full docs live in the main repo. This wiki is a thin index so the Wiki tab is not empty.
