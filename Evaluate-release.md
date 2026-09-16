# Evaluate / release (L0 · L1 · L2)

## Grades

| Grade | Meaning |
|-------|---------|
| **L0** | Provisional — thin evidence, lift-only (S11-lite), open curation debt |
| **L1** | Qualified lab release — hard gates G1–G8 (G9 if applicable) |
| **L2** | Paper / T2T bar — L1 **plus** S5 overlays |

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

## Checklists

- [EVALUATION.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EVALUATION.md) — full gates
- [EVALUATION_CHECKLIST.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/EVALUATION_CHECKLIST.md) — tick sheet

[Home](Home) · [Red-lines](Red-lines) · [Start-tonight](Start-tonight)
