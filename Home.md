# gene-structure-annotation

Workshop-style wiki (layout inspired by [SMBE 2025 BPP workshop wiki](https://github.com/bpp/smbe-2025-workshop/wiki)): **TOC → classroom stop → path → evaluate**. Not GO/KEGG — sibling [gene-function-annotation](https://github.com/Xuzhen-Li/gene-function-annotation/wiki).

### Workshop map

### [Start tonight (classroom)](Start-tonight)
* [Before you click `flow.py`](Start-tonight#before-you-click-flowpy)
* [Done when](Start-tonight#done-when)
* [Print-only vs `RUN=1`](Start-tonight#tonight-print-only--later-run1-snakemake--np-tone)

### [Concepts (anti-examples)](Concepts)
* [softmasked_fraction ≠ TE%](Concepts#1-softmasked_fraction--genome-te)
* [GFF ≠ function](Concepts#2-structure-gff--function-done)
* [soft ≠ hard](Concepts#3-soft-mask--hard-mask)

### [Choose branch](Choose-branch)
* [Evidence → engine](Choose-branch#evidence--engine-hoff--b3-style)
* [S11 vs S11-lite](Choose-branch#evidence--engine-hoff--b3-style)

### [Soft-mask / trusted TE](Soft-mask-TE)
### [Evaluate / release](Evaluate-release)
### [Red-lines](Red-lines) · [Plant-sims](Plant-sims) · [Chinese-door](Chinese-door)

---
## Overview

| | |
|--|--|
| **Objectives** | (a) Produce `my_plan.md`. (b) Name a **primary** branch (S1 / S11 / S11-lite…). (c) State that tonight’s stop ≠ BRAKER / Liftoff. |
| **Time** | Classroom stop ≈ **30–45 min** (plan only). |
| **Requirements** | Clone this repo; edit answers + (optional) path list in `local.env`. |

## Agenda (classroom)

| Min | Do |
|-----|-----|
| 0–10 | Read **Tonight** + skim [Red-lines](Red-lines) |
| 10–25 | Run `flow.py` → open `my_plan.md` |
| 25–40 | List paths in `local.env` **or** honest stop |
| After class | [Choose-branch](Choose-branch) / soft-mask → `RUN=1` on cluster |

## Tonight

| Box | Do |
|-----|-----|
| **Submit tonight** | `my_plan.md` (± path / DB list) — that is the homework |
| **Print-only until review** | `flow.py` / `print_qc_commands.py`; if `print_qc` prints `[STOP]` and exits 1 ⇒ **no** `RUN=1` |

Do **not** treat BRAKER / Liftoff / `RUN=1` as tonight’s deliverable.

Expand: [Start-tonight](Start-tonight) · [Concepts](Concepts) · [Red-lines](Red-lines)

## Path

Pick a **primary** draft: **S1** (RNA+proteins, no close ref) or **S11** (close curated GFF → lift + gap-fill). Lift-only is **S11-lite** (provisional), not full S11.

Overlays (S7 tandem/NLR windows, S5 paper bar) are **not** a primary branch. Soft-mask only with a **trusted** TE curatedlib before drafts.

![Structure overview](https://raw.githubusercontent.com/Xuzhen-Li/gene-structure-annotation/main/docs/figures/structure_overview.png)

[Choose-branch](Choose-branch) · [Soft-mask-TE](Soft-mask-TE) · [Plant-sims](Plant-sims)

## Evaluate

Release grades are **L0 / L1 / L2**. Write `grade=` and `status=provisional|qualified` separately — never `status=L1`.

Default lab bar is **L1**. Paper/T2T is **L2** (your lineage + OMArk + second curation — not a grape checkbox copy).

[Evaluate-release](Evaluate-release)

### Wiki pages

| Page | Use when |
|------|----------|
| [Concepts](Concepts) | Anti-examples (oral check) |
| [Start-tonight](Start-tonight) | Classroom stop, `RUN=1`, `print_qc` STOP |
| [Red-lines](Red-lines) | Hard do-nots (second screen) |
| [Choose-branch](Choose-branch) | S1 vs S11 vs S11-lite |
| [Soft-mask-TE](Soft-mask-TE) | Trusted lib, fraction ≠ TE% |
| [Evaluate-release](Evaluate-release) | L0/L1/L2 + checklist |
| [Plant-sims](Plant-sims) | Three print-first plant lines |
| [Chinese-door](Chinese-door) | Pointer to `docs/zh` |

Full ops docs live in the [main repo](https://github.com/Xuzhen-Li/gene-structure-annotation).
