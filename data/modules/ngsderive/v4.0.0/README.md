These files are real ngsderive v4.0.0 outputs (installed from PyPI).

Input data, from the nf-core/test-datasets `modules` branch (MIT licence):

- BAM: https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/illumina/bam/test.rna.paired_end.sorted.bam (+ `.bai`)
- GTF: https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/genome/genome.gtf

Commands:

```bash
B=test.rna.paired_end.sorted.bam
G=genome.gtf
ngsderive readlen -o test.readlen.txt $B
ngsderive strandedness -g $G -o test.strandedness.txt $B
ngsderive strandedness --no-split-by-rg -g $G -o test.strandedness.no_split_by_rg.txt $B
ngsderive instrument -o test.instrument.txt $B
ngsderive encoding -o test.encoding.txt $B
ngsderive endedness -o test.endedness.without_rpt.txt $B
ngsderive endedness -r -o test.endedness.with_rpt.txt $B
ngsderive junction-annotation -g $G -d -o test.junction_summary.txt $B
```

Compared with the files in the parent folder, v4 writes percentages with a `%` sign,
adds a `ReadGroup` column to `strandedness` and `endedness` by default (one row per
read group plus `overall`), and uses CamelCase column names in the
`junction-annotation` summary.
