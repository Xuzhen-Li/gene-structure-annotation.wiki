# Soft-mask / trusted TE

## Why trusted

BRAKER-class predictors over-call inside repeats if you skip masking, **hard**-mask to `N`, or soft-mask with a library that still holds **host genes** or **untrusted consensi**.

A big FASTA after `cat` + CD-HIT is **not** a curatedlib. Only the **trusted** product goes to `--curatedlib` / gene soft-mask.

## Fraction ≠ TE%

`softmasked_fraction` after A0 = lowercase bases vs **this trusted library**, not genome-wide TE content. A thin trusted lib can look “low” — that is expected. Do not switch to working/raw EDTA to inflate the number.

## Near-species borrow

Borrowing a near-species trusted lib is OK when METHODS records **filename + version + sha256**. Own build preferred when you have panel evidence.

Hard list: [Red-lines](Red-lines) · full scheme: [docs/TE_LIBRARY.md](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/TE_LIBRARY.md)

[Home](Home) · [Choose-branch](Choose-branch)
