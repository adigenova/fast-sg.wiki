##  Fast-SG inputs 

### Illumina assembly
We used the DISCOVARdenovo illumina assembly of NA12878 as input, we donwloaded the assembly from:

`wget ftp://ftp.broadinstitute.org/pub/crd/Discovar/assemblies/51400.newchem/a.lines.fasta -O NA12878.asm.fa`

Then we selected the contigs larger than 2kb using the followings commands:

`samtools faidx NA12878.asm.fa`

`sort -rn -k2,2 NA12878.asm.fa.fai | awk '{if($2 >=2000){print $1}}' > NA12878.asm.2kb.lst`

`samtools faidx NA12878.asm.fa $(cat NA12878.asm.2kb.lst | xargs) > NA12878.asm.2kb.fa`

### Nanopore reads
We downloaded the ultra-long nanopore reads ([rel4](https://github.com/nanopore-wgs-consortium/NA12878#rel4)) produced by [Jain et al](https://www.biorxiv.org/content/early/2017/04/20/128835) for NA12878. The flow cell used were the followings:
 
| Flowcell | Kit      | FASTQ                                                                                       |
|----------|----------|----------------------------------------------------------------------------------------------------|
| FAF15665 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-16056159-FAF15665.fastq.gz)   |
| FAF13748 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-17958431-FAF13748.fastq.gz)   |
| FAF10039 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-2901545329-FAF10039.fastq.gz) |
| FAF09968 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-3439856925-FAF09968.fastq.gz) |
| FAF09277 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-3709819546-FAF09277.fastq.gz) |
| FAF14035 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-3976726082-FAF14035.fastq.gz) |
| FAF15694 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-4109802543-FAF15694.fastq.gz) |
| FAF09713 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-4111860526-FAF09713.fastq.gz) |
| FAF18554 | Rapid    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-4178920553-FAF18554.fastq.gz) |
| FAF15630 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-4244782843-FAF15630.fastq.gz) |
| FAF09640 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-4245291640-FAF09640.fastq.gz) |
| FAF09701 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-4249180049-FAF09701.fastq.gz) |
| FAF15586 | Ultra    | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-82266371-FAF15586.fastq.gz)   |
| FAF05869 | Ligation | [FASTQ](http://s3.amazonaws.com/nanopore-human-wgs/rel4-nanopore-wgs-87644245-FAF05869.fastq.gz)   |


Then, all FASTQ files were concatenated and the reads were rename using the following command:

`zcat *.fastq.gz | awk 'BEGIN{h=1;s=2;i=1}{if(NR==h){print ">ONT_"i; h+=4;i++;} if(NR == s){print $0; s+=4;}}' | fold | gzip > ULTRA-LONG-RENAME-FOLD.fa.gz`

## Running Fast-SG