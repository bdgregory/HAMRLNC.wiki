## Commandline Arguments and Description

| Command | Description |
| :---: | :---: |
| Required |
| -o | \<pipeline output directory\> <br> name of the directory where you would like your hamrlnc run to be |
| -c | \<filenames for each fastq.csv\> <br> a csv file that corresponds each srr code (or name of fastq file) to your desired nomenclature for each read |
| -g | \<reference genome.fa> <br> a fasta file of the genome of the model organism |
| -i | \<reference genome annotation.gff3> <br> a gff3 file of the genome of the model organism, note we require gff3 instead of gtf |
| Optional |
| `-l` | \<minimum average read length\> <br> average: auto-detect |
| -n | \[number of threads\] <br> default=4 |
| -r | \[perform fastqc\] <br> default=false |
| -d | \[raw fastq folder\] <br> default=NA |
| -t | \[trim raw fastq\] <br> default=false |
| -D | \[raw bam folder\] <br> default=NA |
| -b | \[sort raw bam\] <br> default=false |
| `-I` | \[STAR genome index folder\] <br> default=NA |
| -k | \[activate modification annotation workflow\] <br> default=false |
| -p | \[activate lncRNA annotation workflow\] <br> default=false |
| -u | \[activate featurecount workflow\] <br> default=false |
| -f | \[HAMR filter\] <br> default=filter_SAM_number_hits.pl |
| -m | \[HAMR model\] <br> default=euk_trna_mods.Rdata |
| -Q | \[HAMR minimum quality score: 0-40\] <br> default=30 |
| -C | \[HAMR minimum coverage: 0-∞\] <br> default=10 |
| -E | \[HAMR sequencing error: 0-1\] <br> default=0.01 |
| -P | \[HAMR maximum p-value: 0-1\] <br> default=1 |
| -F | \[HAMR maximum FDR: 0-1\] <br> default=0.05 |
| -O | \[Panther [organism taxon ID](http://pantherdb.org/services/oai/pantherdb/supportedgenomes)\] <br> default="3702" |
| -A | \[Panther [annotation dataset](http://pantherdb.org/services/oai/pantherdb/supportedannotdatasets)\] <br> default="GO:0008150" |
| -Y | \[Panther test type: FISHER or BINOMIAL\] <br> default="FISHER" |
| -R | \[Panther correction type: FDR, BONFERRONI, or NONE\] <br> default="FDR" |
| -y | \[keep intermediate bam files\] <br> default=false |
| -q | \[halt program upon completion of checkpoint 2\] <br> default=false |
| -G | \[attribute used for featurecount\] <br> default="gene_id" |
| -x | \[max intron length for lncRNA-annotation-unique STAR mapping\] <br> default=NA |
| -H | \[SERVER alt path for panther\] |
| -U | \[SERVER alt path for HAMRLNC\] |
| -W | \[SERVER alt path for GATK\]
| -S | \[SERVER alt path for HAMR\]
| -J | \[SERVER alt path for CPC2\]
| -M | \[SERVER alt path for Rfam\]
| -h | \[help message\]|

## Input FASTQ files
Read depth of input dataset is an important factor to consider if a user is interested in using HAMRLINC to annotate RNA modification. We recommend a read depth of at least 20M for paired-end reads and 40M for single reads, for diploid genomes. When having lower read depth and replicates, merge the datasets to get more depth of coverage. <br>
HAMRLNC uses [seqkit](https://github.com/shenwei356/seqkit) to automatically detect the read lengths of your input FASTQ files. If your inputs have differing average read length, or you are combining different batches of sequencing experiments in one analysis, the minimum of them will be used. This ensures a stringent mapping step. You can also specify this using the `-l` option. 

## Reference genome and annotation files
We recommend that users download the reference genome and annotation files for their sample organism from [ENSEMBL](https://plants.ensembl.org/index.html). Annotation files from other sources might not contain certain transcript features like ncRNA. HAMRLINC relies on the information from the user supplied annotation file for the subtype classification of predicted modified transcripts.

## HAMR Parameters
The default parameters are tested and provide a reasonably stringent criteria on top of the layers of statistical analysis HAMR performs for each modification call. Before making any changes, we suggest gaining a good understanding of each parameter's function, as outlined in this [protocol](https://doi.org/10.1007/978-1-4939-8808-2_4).

## Gene ontology (GO) Implementation
We use [Panther's_API](https://www.pantherdb.org/) to generate the GO terms of modified transcripts. Before activating the flag for this analysis, first check panther's [webiste](http://pantherdb.org/services/oai/pantherdb/supportedgenomes) specification for a list of panther's supported organisms and annotation dataset [website](http://pantherdb.org/services/oai/pantherdb/supportedannotdatasets). Record down the respective ID's and use the corresponding flag of HAMRLNC for the proper panther parameters. For example, to run a GO analysis on the molecular functions in a mouse sample, add flags `-O 10090` and `-A GO:0003674`.