# Evaluate / release (L0 · L1 · L2)

## Grades

| Grade | Meaning |
|-------|---------|
| **L0** | Provisional — thin evidence, lift-only (S11-lite), open curation debt |
| **L1** | Qualified lab release — hard gates G1–G8 (G9 if applicable) |
| **L2** | Paper / T2T bar — L1 **plus** S5 overlays |

**Accept & stop:** METHODS checklist incomplete or `print_qc` still `[STOP]` ⇒ **no cluster / no L1 claim** (classroom plan-only exempt).

**grade ≠ status** — never write `status=L1`.

## METHODS required checklist (JOSS / EAR tone)

Missing any line ⇒ pack **not ready** (classroom plan-only is exempt).

- [ ] `grade=L0|L1|L2`
- [ ] `status=provisional|qualified`
- [ ] `primary=` (S1 / S11 / S11-lite / …)
- [ ] Tool versions (BRAKER / Liftoff / AGAT / …)
- [ ] BUSCO lineage **name + generation** (no `YOUR_*` / bare `eukaryota`)
- [ ] Trusted TE lib: filename + version + **sha256** (own or near-species borrow)
- [ ] Proteins match **this** release GFF; pack under `release/TAG/`

Wrong fill such as `status=L1` ⇒ send back — do not argue in the Classroom screen.

## Non-grape L2

Do not copy the Vitis case as a checkbox. Self-report at least:

1. Named clade BUSCO / Compleasm generation
2. OMArk tables + OMAmer DB version
3. Second curation round + stop rules
4. Trusted TE version + sha256
5. Optional: cite the Vitis case only as packaging example

Classroom / L1 work does **not** need the L2 section.


## Golden pack — what “done” looks like

A qualified structure release is a **directory** `release/TAG/` that looks like this (names may use `TAG.*` **and** stable aliases):

```
release/TAG/
  TAG.gff3          # or genes.gff3
  TAG.proteins.faa  # or proteins.faa  (matches THIS GFF)
  METHODS.md        # grade= · status= · primary= · versions · TE sha256 · BUSCO lineage
  qc/               # AGAT counts, BUSCO summary, PSAURON table (no private BAM/FASTQ)
```

**Done when (pack):**

- [ ] `python3 pipeline/check_release_pack.py release/TAG` → exit **0** (GFF + proteins + METHODS-like file present).
- [ ] METHODS required checklist on this page is fully ticked (classroom plan-only exempt).
- [ ] `grade` / `status` / `primary` agree with the branch you actually ran (S11 vs S11-lite).
- [ ] Proteins were extracted from **this** release GFF (not an older draft).

EXAMPLE layout (no real sequences): [`examples/golden_pack/`](https://github.com/Xuzhen-Li/gene-structure-annotation/tree/main/examples/golden_pack).

**Picture for students:** if you cannot `ls` those four bullets, you are not done — you still have a working folder, not a golden pack.

## Checklists

- Recommended BUSCO/Compleasm names: [`docs/LINEAGES.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/LINEAGES.md)

- [EVALUATION.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EVALUATION.md) — full gates
- [EVALUATION_CHECKLIST.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EVALUATION_CHECKLIST.md) — tick sheet

[Home](Home) · [Red-lines](Red-lines) · [Start-tonight](Start-tonight)
