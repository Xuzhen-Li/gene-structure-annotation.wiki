# Soft-mask / trusted TE

## Before A0 (30 s)

- [ ] Near-species **borrow** *or* own **curated** trusted lib — not working / raw EDTA / `cat`+CD-HIT
- [ ] Real **`sha256sum`** hex → METHODS (**no** `YOUR_SHA256` / FILL / empty)
- [ ] Soft-mask **Done when** (below) ticked before any A0 `RUN=1`

Offline clone checklist: [`docs/TRUSTED_TE_PATH.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/TRUSTED_TE_PATH.md).

Concept first (GTN RepeatMasker / ACTG lab style), then tools.

## Soft ≠ hard (say this before A0)

| | Soft-mask (`-xsmall`) | Hard-mask |
|--|----------------------|-----------|
| Sequence | Repeats become **lowercase** | Repeats become **`N`** |
| For BRAKER/GALBA | **Use soft** | Hard-mask **truncates genes silently** — do not train / predict on N-out exons |

**Checkpoint before you claim A0 done:** can you answer “soft ≠ hard” in one sentence? If not, stop.

## Why trusted curatedlib

BRAKER-class predictors over-call inside repeats if you skip masking, hard-mask to `N`, or soft-mask with a library that still holds **host genes** or **untrusted consensi**.

EDTA/`--curatedlib` tone: curatedlib must be **trusted** (manual / panel-clean). A big FASTA after `cat` + CD-HIT, raw EDTA, or whole working lib is **not** curatedlib.

## Fraction ≠ TE%

`softmasked_fraction` after A0 = lowercase bases vs **this trusted library**, **not** genome-wide TE content.

**Anti-example:** “softmasked_fraction is 12%, so TE is 12% of the genome.” Wrong — that number is mask vs *this* lib, not TE biology.

Do not switch to working/raw EDTA to inflate the fraction.


## Soft-mask — Done when (before A0 / `RUN=1`)

Tick **all** before soft-mask or any draft that needs `GENOME_SOFT`:

- [ ] **curatedlib** path + version + **sha256** filled (near-species borrow OK with provenance).
- [ ] Confirmed **not** working lib / raw EDTA / `YOUR_SHA256` / empty checksum.
- [ ] Oral check: soft ≠ hard **and** `softmasked_fraction` ≠ genome TE%.
- [ ] METHODS template lines ready for trusted TE (filename · version · sha256 · source).

**Fail closed:** any unchecked box ⇒ **no A0** / no `RUN=1` RepeatMasker. Classroom may stop after Concepts only.

Copy-paste borrow checklist: [`docs/TRUSTED_TE_PATH.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/TRUSTED_TE_PATH.md) (no real sha256 / `YOUR_SHA256` ⇒ **forbid A0**).

## Near-species borrow

Borrowing a near-species trusted lib is **allowed** when METHODS records **filename + version + sha256**. Own build preferred when you have panel evidence.

## TE floor ≠ gene product

Trusted soft-mask is a **precondition** for gene calling — it is not a catalog of crop gene products. Do not present TE consensi as the gene annotation.

Hard list: [Red-lines](Red-lines) · full scheme: [docs/TE_LIBRARY.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/TE_LIBRARY.md) · GTN soft vs hard: [RepeatMasker tutorial](https://training.galaxyproject.org/training-material/topics/genome-annotation/tutorials/repeatmasker/tutorial.html)

[Home](Home) · [Choose-branch](Choose-branch)
