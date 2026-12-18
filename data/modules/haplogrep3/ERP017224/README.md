# Haplogrep 3 reports for ENA project ERP017224

These are real `haplogrep3 classify --extend-report` reports, one per sample, for the
91 mitochondrial capture libraries of ENA project
[ERP017224](https://www.ebi.ac.uk/ena/browser/view/ERP017224) (PRJEB15464).

The data are from ancient Egyptian mummies, published in:

> Schuenemann, V., Peltzer, A., Welte, B. et al. Ancient Egyptian mummy genomes suggest an
> increase of Sub-Saharan African ancestry in post-Roman periods. Nat Commun 8, 15694 (2017).
> https://doi.org/10.1038/ncomms15694

Because this is ancient DNA with a wide range of coverage (mean depth 11x to 4284x), the
reports show a realistic spread of results: 13 macro-haplogroups, haplogroup quality from
0.65 to 1.00, and between 0 and 13 polymorphisms in the "not found" and "remaining" columns.

The files are meant as a demonstration dataset for MultiQC. The variant calling below is
deliberately simple, so do not use these haplogroups for research.

## How the files were made

Software:

- samtools 1.25 (`quay.io/biocontainers/samtools:1.25--h9dcdb79_0`)
- bcftools 1.25 (`quay.io/biocontainers/bcftools:1.25--he84ed4f_1`)
- Haplogrep 3.3.2 ([release archive](https://github.com/genepi/haplogrep3/releases/tag/v3.3.2)), with tree `phylotree-fu-rcrs@1.3`

Input:

- The BAM files that the authors submitted to ENA, mapped to the mitochondrial genome and
  with duplicates removed (`*.MT_realigned.qF.sorted_rmdup.bam`). The three nuclear capture
  runs of the project (`*udg.fixedRG.bam`) are not used.
- The rCRS reference [NC_012920.1](https://www.ncbi.nlm.nih.gov/nuccore/NC_012920.1), with
  the sequence name changed to `chrMT` to match the BAM files.

The sample name is the part of the BAM file name before the first underscore, for example
`JK2134` for `JK2134_GGTTAGTCTAACCG_L004_R1_001.fastq.merged.fq.MT_realigned.qF.sorted_rmdup.bam`.

List the BAM files of the project:

```bash
curl -s "https://www.ebi.ac.uk/ena/portal/api/filereport?accession=ERP017224&result=read_run&fields=run_accession,submitted_ftp,submitted_md5&format=tsv" \
  | grep MT_realigned
```

Then, for each sample (`$s` is the sample name and `$s.bam` the downloaded BAM file):

```bash
# Remove records that have no sequence. One record in JK2896 is like this,
# and bcftools mpileup 1.25 stops with a segmentation fault when it reads it.
samtools view -b -e 'length(seq) > 0' -o $s.filtered.bam $s.bam
samtools index $s.filtered.bam

# Haploid variant calls against rCRS
bcftools mpileup -f rCRS.chrMT.fasta -q 30 -Q 20 -d 100000 -a FORMAT/AD,FORMAT/DP -Ou $s.filtered.bam \
  | bcftools call -m -v --ploidy 1 -Ou \
  | bcftools view -i 'QUAL>=30 && INFO/DP>=5' -Oz -o calls.vcf.gz

# The read group sample name in the BAM files is the sequencer, so set the real sample name
echo $s > name.txt
bcftools reheader -s name.txt -o $s.vcf.gz calls.vcf.gz

# Haplogroup classification
haplogrep3 classify --tree phylotree-fu-rcrs@1.3 --in $s.vcf.gz --out $s.txt --extend-report
```

## Things to know

- The input is a VCF file, so Haplogrep 3 reports the range `1-16569` for every sample and
  reads positions without a variant call as the reference allele. In samples with low
  coverage this gives more "not found" polymorphisms and a lower quality.
- All reports have the `--extend-report` columns. The older files in the parent directory
  (`HG002.txt`, `HG003_HG004.txt`) do not, so their rows have empty cells in those columns.
