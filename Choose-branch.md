# Choose branch

![S11 vs S1](https://raw.githubusercontent.com/Xuzhen-Li/gene-structure-annotation/main/docs/figures/s11_vs_s1.png)

## Primary drafts

| You have | Branch | Meaning |
|----------|--------|---------|
| RNA + proteins, **no** close curated ref | **S1** | BRAKER + StringTie **compare** (default) |
| Close curated reference GFF you trust | **S11** | Liftover-**first** + **gap-fill** (may reach L1) |
| Lift only, no gap-fill | **S11-lite** | `grade=L0` + `status=provisional` — **not** L1 |

## Overlay ≠ primary

- **S7** (plant tandem / NLR windows) — when `plant_tandem_focus: true`; still need a primary (usually S1).
- **S5** — paper/T2T extras on top of L1; say “L2 with S5 overlay”, not “take the S5 branch”.

Half-done Liftoff stays `close_curated_ref: false` until the GFF is trusted.

Full map: [docs/SCENARIOS.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/SCENARIOS.md) · [docs/ROADMAP.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/ROADMAP.md)

[Home](Home) · [Soft-mask-TE](Soft-mask-TE) · [Evaluate-release](Evaluate-release)
