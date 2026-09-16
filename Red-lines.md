# Red lines (structure)

Hard English do-nots. Second screen after [Home](Home) Tonight. Classroom detail: [Start-tonight](Start-tonight).

## Classroom

- Tonight submit **`my_plan.md`** (± path list in `local.env`) — **not** BRAKER / Liftoff / full QC.
- Classroom minimum ≠ finish BRAKER tonight.
- Use **`RUN=1` only after reviewing** printed commands; have HPC/containers + data first.
- If `print_qc_commands.py` prints `[STOP]` / exits 1 on `YOUR_*` or bare `eukaryota`, do **not** paste those `RUN=1` blocks yet.
- Do not treat overlays (S7, S5) as a substitute for a named primary draft branch.

## TE

- Soft-mask only with a **trusted curatedlib** — never raw EDTA, whole working lib, `cat`+CD-HIT, or TEsorter `all.cls.lib` as `--curatedlib`.
- Soft-mask (`-xsmall`) for BRAKER/GALBA-class runs — **never hard-mask to `N`** for gene prediction.
- Do not put NLR / CDS / non-TE-track repeats into curatedlib.
- `softmasked_fraction` after A0 = lowercase bases vs **this trusted lib** — **≠ genome-wide TE%**. Do not inflate it with working/raw EDTA libs.
- Near-species borrow of trusted lib is OK only with **filename + version + sha256** in METHODS.
- Never leave a placeholder checksum such as `YOUR_SHA256` or an empty sha256 field in METHODS.
- Do not casually `--overwrite` a frozen EDTA discovery tree.

## METHODS

- Write **`grade=L0|L1|L2`** and **`status=provisional|qualified` separately** — never `status=L1`.
- Name the **primary draft ID** (S1 / S11 / S11-lite / …) and tool **versions**.
- Lift-only with no gap-fill → label **S11-lite** + `status=provisional` — do **not** claim full S11/L1.
- Do not call an L0 package “publication-final.”
- Do not call L1 “S5” without OMArk + second curation round.
- Do not cite private notebook or cluster absolute paths in METHODS.
- Trusted TE: record curatedlib version + sha256 (own build or near-species borrow with provenance).

## Bioinfo

- Prediction ≠ annotation — a predictor exit 0 is not a release.
- Assembly must be declared fit (`ASSEMBLY_OK`) before spending draft time.
- BUSCO lineage must be a **named clade generation** — no bare `eukaryota` / `YOUR_*` as pasteable G6.
- BUSCO alone is insufficient — pair with PSAURON / OMArk / AGAT as the gates require.
- Proteins must match the release GFF; release pack under `release/TAG/` (your freeze id) with GFF + proteins + METHODS + qc.
- Do not silent-replace StringTie compare with the primary draft; merge only when you truly have two+ gene sets.
- RNA-only without proteins is not a silent S1 — do not force a broken BRAKER path.

## Genetics (structure)

- Structure ≠ function — this wiki stops at GFF + proteins; GO/KEGG live next door.
- Soft-mask ≠ hard-mask — lowercase repeats keep sequence; `N` deletes evidence predictors need.
- TE floor ≠ gene product — trusted mask is a precondition, not an annotation of genes.
- Overlay ≠ primary — S7 tandem/NLR windows and S5 paper bar decorate a primary branch; they are not the chooser answer.
- Do not invent gene IDs / false numbering that break the hand-off to function (`RELEASE_TAG` / stable `proteins.faa`).

Back: [Home](Home)
