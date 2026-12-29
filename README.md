# *Psilocybe cubensis* strain Hillbilly genome assembly

Static GitHub Pages report for the genome assembly supplied as *Psilocybe cubensis* strain Hillbilly.

**Live page:** https://anandamide420.github.io/Psilocybe-cubensis-Hillbilly/

The page follows the layout of the [*P. natalensis*](https://anandamide420.github.io/Psilocybe-natalensis/) and [*P. ochraceocentrata*](https://anandamide420.github.io/Psilocybe-ochraceocentrata-genome/) genome pages. The hero image is a data plot of the chromosome scaffolds, not illustrative cover art.

## Headline numbers

- 46,006,761 bp in 54 sequences: chr1–chr13 (44,485,820 bp), chrM (173,722 bp) and 40 unplaced sequences (1,347,219 bp)
- Scaffold N50 3,322,449 bp (L50 = 6); largest sequence chr1, 4,843,551 bp; GC 46.11%
- 33 N-gaps, 245,852 gap bases
- Telomere repeat arrays (TTTAGGG/CCCTAAA) at 15 of 26 chromosome ends; both ends on chr1, chr6, chr8 and chr12
- Predominant ITS (75 of 79 full-length copies, 623 bp) identical to *P. cubensis* holotype PQ315827.1
- ITS identity 99.04% vs the *P. ochraceocentrata* assembly ITS and 97.12% vs the *P. natalensis* assembly ITS
- skani ANI 98.79% vs *P. cubensis* Penis Envy reference GCF_017499595.1, 95.30% vs *P. ochraceocentrata*, 85.91% vs *P. natalensis*
- Psilocybin cluster (*psiR*, *psiT1*, *psiK*, *psiH*, *psiT2*, *psiM*, *psiD*) on chr10, 1,566,420–1,588,192

BUSCO, read QC and annotation were not run or not available, because only the assembly FASTA was supplied.

## Files

| Path | Contents |
|---|---|
| `index.html` | The report |
| `data/Psilocybe_cubensis_Hillbilly.fasta.gz` | Assembly FASTA, gzip |
| `data/hillbilly_sequence_table.tsv` | Per-sequence length, gaps, GC, telomeres |
| `data/hillbilly_assembly_stats.tsv` | Assembly summary |
| `data/hillbilly_ITS_*.fasta`, `data/hillbilly_ITS_copies.tsv` | ITS sequences, alignment and copy coordinates |
| `figures/` | Karyotype, cluster map, ITS alignment, synteny dot plots |
| `SHA256SUMS.txt` | Checksums of `data/` |

No provenance beyond “Psilocybe cubensis strain Hillbilly” was provided with the assembly.
