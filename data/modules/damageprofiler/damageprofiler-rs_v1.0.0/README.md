# damageprofiler-rs 1.0.0, `profile`

JSON summaries of the `profile` command of
[damageprofiler-rs](https://github.com/apeltzer/damageprofiler-rs), a Rust rewrite of DamageProfiler.
MultiQC reads them in the `damageprofiler` module.

- **Tool**: damageprofiler-rs 1.0.0 from Bioconda, build `osx-arm64/damageprofiler-rs-1.0.0-hfc06a8d_0`
  (`conda install -c conda-forge -c bioconda damageprofiler-rs=1.0.0`).
- **Other tools**: samtools 1.25, bwa 0.7.19, picard 3.5.0.

| Folder        | Input                              | What it covers                                            |
| ------------- | ---------------------------------- | --------------------------------------------------------- |
| `JK2782`      | `JK2782.mapped.bam`                | Double-stranded library: damage is G>A at the 3' end      |
| `JK2802`      | `JK2802.mapped.bam`                | A second sample to compare with                           |
| `JK2782_half` | Half of the reads of JK2782        | Input from standard input, so the JSON has no file name   |
| `I20653`      | 0.1 % of the reads of `I20653.bam` | Single-stranded library: damage is C>T at both ends       |
| `no_reads`    | The header of `JK2782.mapped.bam`  | No reads: frequencies and read length statistics are null |

Each folder has the file `damageprofiler-rs.json` as the tool wrote it. The tables, plots and the HTML
report that `profile` also writes are left out, because MultiQC does not read them.

## Input

`JK2782.mapped.bam` and `JK2802.mapped.bam` are mammoth mitochondrial captures from the `eager` branch of
[nf-core/test-datasets](https://github.com/nf-core/test-datasets/tree/eager/testdata/Mammoth/bam):

```bash
base=https://raw.githubusercontent.com/nf-core/test-datasets/eager/testdata/Mammoth/bam
curl -L -o JK2782.mapped.bam $base/JK2782_TGGCCGATCAACGA_L008_R1_001.fastq.gz.tengrand.fq.combined.fq.mapped.bam
curl -L -o JK2802.mapped.bam $base/JK2802_AGAATAACCTACCA_L008_R1_001.fastq.gz.tengrand.fq.combined.fq.mapped.bam
samtools view -H --no-PG JK2782.mapped.bam > no_reads.sam
```

`I20653.bam` has the reads of the ENA run
[ERR10036263](https://www.ebi.ac.uk/ena/browser/view/ERR10036263) (study PRJEB54899, an early medieval
individual from Gretzinger et al. 2022, doi:10.1038/s41586-022-05247-2), mapped to hs37d5:

```bash
bwa aln -n 0.01 -l 1024 -o 2 hs37d5.fa ERR10036263.fastq > I20653.sai
bwa samse hs37d5.fa I20653.sai ERR10036263.fastq | samtools view -u -F 4 -q 25 - | samtools sort -o sorted.bam -
picard MarkDuplicates --INPUT sorted.bam --OUTPUT I20653.bam --METRICS_FILE duplicates.txt --REMOVE_DUPLICATES true
```

## Commands

```bash
damageprofiler-rs profile -i JK2782.mapped.bam -o JK2782
damageprofiler-rs profile -i JK2802.mapped.bam -o JK2802
samtools view -b -s 0.5 --no-PG JK2782.mapped.bam | damageprofiler-rs profile -i - -o JK2782_half
damageprofiler-rs profile -i I20653.bam --library ss --subsample 0.001 -o I20653
damageprofiler-rs profile -i no_reads.sam -o no_reads
```
