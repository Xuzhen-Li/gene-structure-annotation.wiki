# Choose branch

![S11 vs S1](https://raw.githubusercontent.com/Xuzhen-Li/gene-structure-annotation/main/docs/figures/s11_vs_s1.png)

## Evidence → engine (Hoff / B3 style)

One **primary** draft. Pick by evidence — do not stack every tool “just in case.”

| Evidence you actually have | Primary | Engine (short) |
|----------------------------|---------|----------------|
| RNA + proteins, **no** close curated GFF | **S1** | BRAKER + StringTie **compare** |
| Proteins only (no RNA) | **S2** | GALBA / GeMoMa |
| Close curated reference GFF you trust | **S11** | Lift **first**, then **gap-fill** (may reach L1) |
| Lift only, stop before gap-fill | **S11-lite** | `grade=L0` + `status=provisional` — **not** L1 |
| GPU ab initio as a **compare** lane | **S13** | Helixer / Tiberius / ANNEVO — not a silent replace when RNA exists |
| Classic EVM/PASA stack | **S14** | See `docs/steps/dclab/` |

**Checkpoint (GenAnT / S11 tone):** after lift, ask “did we gap-fill + pass gates?” If no → label **S11-lite**, never claim L1.

## S11-lite

**Lift only** — stop before gap-fill. Write `primary=S11-lite`, `grade=L0`, `status=provisional`. Not L1. Not full S11.

Oral check: “If we stopped after lift only, we must label S11-lite.”

## S11 gap-fill — Done when

Tick **all** before calling the draft **S11** (not S11-lite):

- [ ] Lift finished: lifted GFF exists; lift models still marked provisional until gap-fill+QC.
- [ ] **Gap-fill ran**: unmapped / broken loci filled with a named S1 or S2 engine (tool + version in NOTES/METHODS).
- [ ] One **primary** GFF forward (A4skip OK if single track); StringTie/lift compares are not silent replaces.
- [ ] Oral check: “If we stopped after lift only, we must label **S11-lite** + `grade=L0` + `status=provisional`.”
- [ ] **Not yet L1**: L1 still needs EVALUATION gates + METHODS — gap-fill Done when ≠ release Done when.

**Fail closed:** any unchecked box ⇒ `primary=S11-lite` (or keep working), never claim full S11/L1.

Ops helper: [`pipeline/A2e_s11_gapfill.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/pipeline/A2e_s11_gapfill.md) · demo line: [Plant-sims](Plant-sims) (03 Solanum).


**Classroom compare:** Helixer ↔ BRAKER scaffold (S13 overlay, not default prod) — [`docs/COMPARE_HELIXER_BRAKER.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/COMPARE_HELIXER_BRAKER.md).

**Entry modes + merge QC:** print-first / stage walk / no Snakemake in-repo — [`docs/MERGE_AND_ENTRIES.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/MERGE_AND_ENTRIES.md).

**EGAPx / S8 (对照, not primary):** optional NCBI compare / GenBank door — [`docs/EGAPX_COMPARE.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EGAPX_COMPARE.md).

## Overlay ≠ primary

- **S7** (plant tandem / NLR windows) — when `plant_tandem_focus: true`; still need a primary (usually S1).
- **S5** — paper/T2T extras on top of L1; say “L2 with S5 overlay”, not “take the S5 branch”.
- **S8** — NCBI EGAPx parallel 对照 / submission door; not a silent primary ([`EGAPX_COMPARE.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EGAPX_COMPARE.md)).

Half-done Liftoff stays `close_curated_ref: false` until the GFF is trusted.

Full map: [docs/SCENARIOS.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/SCENARIOS.md) · [docs/ROADMAP.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/ROADMAP.md)

[Home](Home) · [Soft-mask-TE](Soft-mask-TE) · [Evaluate-release](Evaluate-release)
