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

## Overlay ≠ primary

- **S7** (plant tandem / NLR windows) — when `plant_tandem_focus: true`; still need a primary (usually S1).
- **S5** — paper/T2T extras on top of L1; say “L2 with S5 overlay”, not “take the S5 branch”.

Half-done Liftoff stays `close_curated_ref: false` until the GFF is trusted.

Full map: [docs/SCENARIOS.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/SCENARIOS.md) · [docs/ROADMAP.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/ROADMAP.md)

[Home](Home) · [Soft-mask-TE](Soft-mask-TE) · [Evaluate-release](Evaluate-release)
