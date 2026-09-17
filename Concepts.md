# Concepts (copy these wrong → fail the oral check)

Four anti-examples students actually say. Full hard list: [Red-lines](Red-lines). Soft-mask detail: [Soft-mask-TE](Soft-mask-TE).

## 1) `softmasked_fraction` ≠ genome TE%

**Wrong:** “A0 softmasked_fraction is 12%, so TE is 12% of the genome.”  
**Right:** That fraction is lowercase bases vs **this trusted lib**, not TE biology. Inflating it with working/raw EDTA is a red line.

## 2) Structure GFF ≠ function done

**Wrong:** “We have a GFF, so GO/KEGG is finished.”  
**Right:** This wiki stops at GFF + proteins. Domains / GO live in the [function wiki](https://github.com/Xuzhen-Li/gene-function-annotation/wiki).

## 3) Soft-mask ≠ hard-mask

**Wrong:** “We N-masked repeats so BRAKER won’t see TEs.”  
**Right:** Soft-mask keeps sequence as lowercase. Hard-mask to `N` **truncates genes silently** — do not predict on hard-masked genomes.

## 4) TE floor ≠ gene product

**Wrong:** “We built a TE library, so gene annotation is done.”  
**Right:** Trusted TE is the **soft-mask floor** before drafts. Gene products are GFF + proteins — a separate layer.

## Checkpoint before A0

Can you answer soft ≠ hard in one sentence? If not, stop — then run soft-mask with a **trusted** curatedlib only.

Chinese teaching: [`docs/zh/05_softmask与A0.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/zh/05_softmask与A0.md) · [`docs/zh/02_TE与基因的关系.md`](https://github.com/Xuzhen-Li/gene-structure-annotation/blob/main/docs/zh/02_TE与基因的关系.md)

[Home](Home) · [Soft-mask-TE](Soft-mask-TE) · [Chinese-door](Chinese-door)
