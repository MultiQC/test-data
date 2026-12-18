# riker error test data

Real outputs from `riker error` ([riker](https://github.com/fulcrumgenomics/riker) 0.5.1), for the
MultiQC riker module (MultiQC/MultiQC#3737). The samples are the same as in the other riker test
data (HG00240 and HG03953), but cut down to 1 Mb of chr20 so they run in seconds.

## Input

- 1000 Genomes high-coverage CRAMs:
  `http://ftp.sra.ebi.ac.uk/vol1/run/ERR324/ERR3240181/HG00240.final.cram` and
  `http://ftp.sra.ebi.ac.uk/vol1/run/ERR324/ERR3242904/HG03953.final.cram`.
- Reference: `chr20` from
  `http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa`.
- With samtools 1.21 (`quay.io/biocontainers/samtools:1.21--h96c455f_1`), each CRAM was cut to
  reads in `chr20:40000000-41000000` whose mate is also on chr20, with a header that lists only
  chr20. This gives about 230k paired reads per sample, so the overlap file has real values.

```bash
REF=http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa
samtools faidx $REF chr20 > chr20.fa
samtools faidx chr20.fa
samtools view -h -T $REF http://ftp.sra.ebi.ac.uk/vol1/run/ERR324/ERR3240181/HG00240.final.cram chr20:40000000-41000000 \
    | awk 'BEGIN{OFS="\t"} /^@SQ/{if($2=="SN:chr20")print; next} /^@/{print; next} $3=="chr20" && ($7=="=" || $7=="*")' \
    | samtools sort -o HG00240.chr20.bam -
samtools index HG00240.chr20.bam
# and the same for HG03953 (ERR324/ERR3242904)
```

## riker

With `quay.io/biocontainers/riker:0.5.1--h2013a2e_0`, default stratifiers:

```bash
riker error -i HG00240.chr20.bam -o HG00240 -r chr20.fa
riker error -i HG03953.chr20.bam -o HG03953 -r chr20.fa
```

Each run writes `<sample>.error-mismatch.txt`, `<sample>.error-indel.txt` and
`<sample>.error-overlap.txt`. The input BAMs are not included here.
