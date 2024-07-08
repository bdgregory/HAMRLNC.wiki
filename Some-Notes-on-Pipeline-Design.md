Please carefully read this section as inadequate inputs can impact the proper functioning of the software. If you ever wondered "why did they do this" when running the demo, you should be able to find your answer here. 

### -c
This .csv is a guide for HAMRLNC to locate your fastq files and present your samples in later visualizations. There are 2 columns. Left column contains the keys and right column contains the values. See below for a visual.

![Untitled-1](https://github.com/harrlol/HAMRLNC/assets/87460010/e41c1c09-e509-4147-9ea0-985c7e57a485)

#### Keys 
Either SRR accession codes, or the file basename of the fastq input directory. If you decide to use SRR accession codes, the entire column must be SRR accession codes, visa versa. If you use SRR accession codes, each code must correspond to an existing entry in the [Sequence Read Archive](https://www.ncbi.nlm.nih.gov/sra) database. If you input your own fastq files, the file basenames should NOT include the file suffix like .fq or .fastq.gz in your csv file. The same applies to bam inputs. See paired end example below.
#### Values
Succinct names for each fastq file in the context of the experiment. The naming must follow the form: SAMPLE_SEQTECH_REP. Note "_" is the delimiter and is crucial for the program. SAMPLE includes information on variant, genotype, and treatment. SEQTECH is the sequencing method used. REP is the biological replicate number. Below are some examples.

#### File Naming Conventions Examples
| File name in csv | Actual sample |
| :---: | :---: |
| LemontHeat_mRNA_rep2 | a fastq file generated from mRNA-sequencing replicate 2 of a heat-treated Lemont variant O. sativa individual |
| dxo1Salt_GMUCT_rep1 | a fastq file generated from GMUCT sequencing replicate 1 of a salt-treated A. thaliana individual with the gene AtDXO1 knocked out |

The demo csv files are great examples for what the actual file should look like. 

#### Paired End
In the case of paired end sequencing, ignore the _1 and _2 in your key, and create only 1 row for each paired end sample. For example, if one of your soybean samples are paired end sequenced as /path/to/2024-1-2-soy-illumina3000-XYZ_1.fq and /path/to/2024-1-2-soy-illumina3000-XYZ_2.fq, in your csv, the row for this sample should look something like 

##### Example
| Key | Value |
| :---: | :---: |
| 2024-1-2-soy-illumina3000-XYZ | soyWT_mRNA_rep1 |

### -d
The input folder should contain only your fastq files, and nothing else. 4 types of suffixes are supported: .fq / .fastq / .fq.gz / .fastq.gz. The program will NOT trim your supplied fastq files by default. If you need additional trimming, use the `-t` flag.

### -D
The input folder should contain only your bam files, and nothing else. The program will NOT sort your supplied bam files by default. If your bam files are unsorted, you MUST use the `-b` flag as downstream steps require sorted bam files (sorting is on by default for FASTQ/SRA inputs). If your bam files were obtained using STAR with the default SortedByCoordinate mode, DO NOT sort again here.

### -k, -p, -u
The analysis steps are condensed into three modules, and each of these options can activate one of them. If none of these three flags are included, HAMRLINC will not perform any analysis. 

### Mapping
HAMRLNC uses STAR as its read aligner. For compatibility and stringency, for `-k` or `-u` arm, STAR will run with the baseline options  `--sjdbOverhang $overhang` `--outFilterMultimapNmax 10`, `--outFilterMismatchNmax $mismatch`, where `$overhang` and `$mismatch` are functions of your inputs. When `-p` arm is activated, an additional STAR run take place with the additional `--outSAMstrandField intronMotif` `--outFilterIntronMotifs RemoveNoncanonical` options, and the output bam file of this run will be used exclusively for lncRNA annotation. This distinction is skipped if user supplies the bam files with the `-D` option. We therefore ask the users to be aware and rational of their mapping specifications if they wish to input bam files.

## Required Dependencies
* Linux-based computer, server, or cluster
* [Docker](https://docs.docker.com/engine/install/)
* Minimum memory of 32 GB and minimum disk space of 120 GB