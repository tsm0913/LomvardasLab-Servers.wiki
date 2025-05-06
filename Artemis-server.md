Artemis is the newest LomvardasLab server, having launched in March 2025.
If you need help with anything related to Artemis, please fill out [this form](https://forms.gle/4a7XD3h298XSkW3W9). I will check for new requests Friday, and will do my best to have a solution (or at least a response) by the following Monday.

# Hardware specifications
**CPU:** AMD Ryzen Threadripper PRO 7985WX. 
> 64 CPU cores @3,7 GHz (128 CPU threads)

**Memory:** 503 GB
> DDR5 RAM, 5600 MT/s

**GPU:** NVIDIA RTX 4000 Ada Generation 
> ≈20GB VRAM

# General server structure
### Personal files
Each user on Artemis has 2,5TB of space onto which they have full control can save files, scripts, etc. If you have used Aphrodite or Persephone, you have been used to having a:
- home folder, onto which you need to minimize the amount of files
- media folder, where you can keep larger files and analyses

Artemis, integrates the home folder and media folder on the back end, so you don't need to think about it. On the user end, everything appears in the home folder. You can write ≤2,5TB with no issues, after which you will find that you cannot write any more and need to clear up space.

### Shared resources
1. ```/software``` - contains a multitude of useful analysis programs. By default, ```/software/bin``` is added to your path and you can run these programs directly from the command line.
2. ```/reference/genomeRef``` - contains genomes and annotation files.

### Resource limits
At any one time, each user is limited to 8-CPU cores and 64GB RAM. If you need to do anything more resource intensive, you will need to submit it through the Open-PBS job scheduler. Click [here](https://github.com/tsm0913/LomvardasLab-Servers/wiki/Open%E2%80%90PBS-job-scheduler) for more details.

# Pre-installed software

#### General analysis
- python
- conda
- R

#### General sequencing analysis tools
- basespace-cli-v2
```
# Command-line input
bs
```
- samtools
```
# Command-line input
samtools
```
- fastqc
```
# Command-line input
fastqc
```
- bedtools
```
bedtools
```
- docker
```
docker
```
- cutadapt
```
cutadapt
```
- fastp
```
fastp
```

#### Sequence aligners
- STAR
```
STAR
```
- Bowtie2
```
bowtie2
```
- BWA
```
bwa
```
- Subread
```
subread-align
```
- Minimap2
```
minimap2
```
- Hisat2
```
hisat2
```

#### Peak callers
- Genrich
```
Genrich
```
- MACS2 (in progress)

#### Motif analysis
- Homer
```
# Directly type whatever homer command you need to run
# Scripts located in:
# /software/homer/bin
```

### Hi-C analysis
- distiller-nf
```
# Run the following commands to get analysis files
```
