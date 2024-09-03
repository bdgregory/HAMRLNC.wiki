## Docker Distribution
HAMRLNC is primarily provided as a docker image and we highly recommend running HAMRLNC via docker on a Unix-based terminal. If you are not familiar with container technology and would like to learn the basics, please check out [CyVerse Container & Cloud Native Camp Documentation](https://cc.cyverse.org/). It is open source. Dig in! Please see this [page](https://docs.docker.com/engine/install/) for directions on how to install docker on your computer if you don't already have it installed.
To run HAMRLNC on your Unix-based OS, you need to first pull the pipeline's [docker image](https://hub.docker.com/r/chosenobih/hamrlnc/tags) to your computer or build the pipeline's docker image using the [Dockerfile](https://github.com/harrlol/HAMRLNC/blob/main/Dockerfile) in the pipeline repo

Pull HAMRLNC docker image. This should take a few minutes depending on your internet speed.
```
docker pull chosenobih/hamrlnc:v0.04
```

After pulling the image, run the code below to be sure that you now have the image on your computer
```
docker image ls
``` 
![Screenshot from 2024-09-03 16-24-48](https://github.com/user-attachments/assets/11a39c54-a249-46cd-a7b7-72329f649dd0)


Print the help function of HAMRLNC
```
docker run \
  --rm -v $(pwd):/working-dir \
  -w /working-dir chosenobih/hamrlnc:v0.04 \
  -h
```

## Direct Execution
Alternatively, HAMRLNC can also be run directly through downloading this GitHub repository and making the shell file executable. This does, however, require the user to manually download any necessary dependencies, create and build a conda environment, and accurately provide the path to dependencies as arguments to HAMRLNC. Users might wish to utilize this option if they have access to a cluster computing environment, if they are familiar with computational pipelines, or if they wish to partake in developing this pipeline. See below for a tutorial.

Pull the repo into your working directory
```
git clone https://github.com/harrlol/HAMRLNC.git
```

Create a local conda environment
```
conda create --name hamrlnc --file /path/to/HAMRLNC/for_server/req.txt
conda activate hamrlnc
```

Create a working directory for this tryout project
```
mkdir /path/to/tryout
```

Clone the necessary GitHub repos
```
git clone https://github.com/harrlol/HAMRLNC.git
git clone https://github.com/harrlol/HAMR.git
git clone https://github.com/pantherdb/pantherapi-pyclient.git
wget https://github.com/broadinstitute/gatk/releases/download/4.3.0.0/gatk-4.3.0.0.zip
unzip gatk-4.3.0.0.zip
cd
```

Download genome and annotation files to your working directory
```
wget https://ftp.ensemblgenomes.ebi.ac.uk/pub/plants/release-57/fasta/arabidopsis_thaliana/dna/Arabidopsis_thaliana.TAIR10.dna.toplevel.fa.gz -P /tryout
gunzip /tryout/Arabidopsis_thaliana.TAIR10.dna.toplevel.fa.gz
wget https://ftp.ensemblgenomes.ebi.ac.uk/pub/plants/release-57/gff3/arabidopsis_thaliana/Arabidopsis_thaliana.TAIR10.57.gff3.gz -P /tryout
gunzip /tryout/Arabidopsis_thaliana.TAIR10.57.gff3.gz
```

Call hamrlnc
```
cd /tryout
/HAMRLNC/HAMRLNC.sh \
    -o project_content \
    -c PRJNA478205.csv \
    -g Arabidopsis_thaliana.TAIR10.dna.toplevel.fa \
    -i Arabidopsis_thaliana.TAIR10.57.gff3 \
    -l 50 -n 10 -k -r -t \
    -S /HAMR \
    -H /pantherapi-pyclient/pthr_go_annots.py
```

## HAMRLNC Graphic User Interface (GUI)
HAMRLNC application is currently being integrated into [Discovery Environment](https://de.cyverse.org/) to support users who may prefer to run HAMRLNC through a GUI. CyVerse DE is a web-based analysis platform with a friendly user interface where users can easily upload data, run computational analyses, and share results; all with a few mouse clicks.