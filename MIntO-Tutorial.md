# 1. Before starting 

We assume that:
> MIntO has been installed at `/server/apps/MIntO` and the pipeline dependencies have been downloaded using `dependencies.smk` (take a look at [installation&dependencies](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies)).

> We will denote this installation directory as `$MINTO_DIR` in this tutorial.

> Our working directory for the tutorial will be `/mypath`. Raw data will be located in `/mypath/IBD_tutorial_raw`, and data processing will happen in `/mypath/IBD_tutorial`.

For this tutorial, we are going to use a subset of 10 gut microbiome samples, matching Illumina metagenomic (**metaG**) and metatranscriptomic (**metaT**) data, to illustrate the use of MIntO. 
- **metaG** samples are composed of 7.7 million inserts (between 628,436 and 834,494 inserts).
- **metaT** samples are composed of 11.5 million inserts (between 466,724 and 1,602,400 inserts).

> The subset of 10 gut microbiome samples is available at [Zenodo](https://doi.org/10.5281/zenodo.6369313).
> * `IBD_tutorial_raw.tar.gz` comprises the raw reads to run this tutorial!
> * `IBD_tutorial_output.tar.gz` comprises the output, after running MIntO.  

We benchmarked MIntO using a 64-bit Linux server with 2x AMD EPYC 7742 64-Core processors and 2TB of memory. When restricting snakemake to use 700GB of memory and 96 CPUs, the running time was as follows (5 hours in total):

- QC_1.smk - 4 minutes
- QC_2.smk - 20 minutes
- assembly.smk - 30 minutes
- binning_preparation.smk - 7 minutes
- mags_generation.smk - 180 minutes
- gene_annotation.smk - 15 minutes
- gene_abundance.smk - 7 minutes
- integration.smk - 5 minutes

> Our recommendation is to use a 64-bit linux server with at least 8 CPUs and 64 GB RAM. More CPUs and memory will result in shorter execution in real time.

# 2. Download the data

Let us download the data to our working directory `/mypath`.

## 2.1. Get data from Zenodo

The following commands will prepare the data for you.

```bash
cd /mypath
wget https://zenodo.org/record/6369313/files/IBD_tutorial_raw.tar.gz
tar xfz IBD_tutorial_raw.tar.gz
```

The output looks like this:

```console
[user@server /]$ cd /mypath
[user@server mypath]$ wget https://zenodo.org/record/6369313/files/IBD_tutorial_raw.tar.gz
--2023-01-03 16:15:28--  https://zenodo.org/record/6369313/files/IBD_tutorial_raw.tar.gz
Resolving zenodo.org (zenodo.org)... 188.185.124.72
Connecting to zenodo.org (zenodo.org)|188.185.124.72|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 2175843932 (2.0G) [application/octet-stream]
Saving to: ‘IBD_tutorial_raw.tar.gz’

IBD_tutorial_raw.tar.gz  100%[===============================================>]   2.03G  55.7MB/s    in 2m 18s

2023-01-03 16:17:47 (15.1 MB/s) - ‘IBD_tutorial_raw.tar.gz’ saved [2175843932/2175843932]

[user@server mypath]$ tar xfz IBD_tutorial_raw.tar.gz
[user@server mypath]$ cd IBD_tutorial_raw
[user@server IBD_tutorial_raw]$ ls
metaG  metaT
[user@server IBD_tutorial_raw]$ ls *
metaG:
CD136  CD138  CD140  CD142  CD146  CD237  CD238  CD240  CD242  CD244

metaT:
CD136  CD138  CD140  CD142  CD146  CD237  CD238  CD240  CD242  CD244
[user@server IBD_tutorial_raw]$ ls meta?/*/*
metaG/CD136/CD136.1.fq.gz  metaG/CD237/CD237.1.fq.gz  metaT/CD136/CD136.1.fq.gz  metaT/CD237/CD237.1.fq.gz
metaG/CD136/CD136.2.fq.gz  metaG/CD237/CD237.2.fq.gz  metaT/CD136/CD136.2.fq.gz  metaT/CD237/CD237.2.fq.gz
metaG/CD138/CD138.1.fq.gz  metaG/CD238/CD238.1.fq.gz  metaT/CD138/CD138.1.fq.gz  metaT/CD238/CD238.1.fq.gz
metaG/CD138/CD138.2.fq.gz  metaG/CD238/CD238.2.fq.gz  metaT/CD138/CD138.2.fq.gz  metaT/CD238/CD238.2.fq.gz
metaG/CD140/CD140.1.fq.gz  metaG/CD240/CD240.1.fq.gz  metaT/CD140/CD140.1.fq.gz  metaT/CD240/CD240.1.fq.gz
metaG/CD140/CD140.2.fq.gz  metaG/CD240/CD240.2.fq.gz  metaT/CD140/CD140.2.fq.gz  metaT/CD240/CD240.2.fq.gz
metaG/CD142/CD142.1.fq.gz  metaG/CD242/CD242.1.fq.gz  metaT/CD142/CD142.1.fq.gz  metaT/CD242/CD242.1.fq.gz
metaG/CD142/CD142.2.fq.gz  metaG/CD242/CD242.2.fq.gz  metaT/CD142/CD142.2.fq.gz  metaT/CD242/CD242.2.fq.gz
metaG/CD146/CD146.1.fq.gz  metaG/CD244/CD244.1.fq.gz  metaT/CD146/CD146.1.fq.gz  metaT/CD244/CD244.1.fq.gz
metaG/CD146/CD146.2.fq.gz  metaG/CD244/CD244.2.fq.gz  metaT/CD146/CD146.2.fq.gz  metaT/CD244/CD244.2.fq.gz
```

## 2.2. Data description

The files listed in Section 2.1 are from a subset of 10 samples from the Inflammatory Bowel Disease Multi’omics Database (IBDMDB) corresponds to two participants with Crohn’s disease, (`CD1` and `CD2`). 

**metaG** samples from `CD1`: CD136, CD138, CD140, CD142, CD146,
```
metaG/CD136/CD136.1.fq.gz
metaG/CD136/CD136.2.fq.gz
metaG/CD138/CD138.1.fq.gz
metaG/CD138/CD138.2.fq.gz
metaG/CD140/CD140.1.fq.gz
metaG/CD140/CD140.2.fq.gz
metaG/CD142/CD142.1.fq.gz
metaG/CD142/CD142.2.fq.gz
metaG/CD146/CD146.1.fq.gz
metaG/CD146/CD146.2.fq.gz
``` 

and from `CD2`: CD237, CD238, CD240, CD242 and CD244.
```
metaG/CD237/CD237.1.fq.gz
metaG/CD237/CD237.2.fq.gz
metaG/CD238/CD238.1.fq.gz
metaG/CD238/CD238.2.fq.gz
metaG/CD240/CD240.1.fq.gz
metaG/CD240/CD240.2.fq.gz
metaG/CD242/CD242.1.fq.gz
metaG/CD242/CD242.2.fq.gz
metaG/CD244/CD244.1.fq.gz
metaG/CD244/CD244.2.fq.gz
```

And their respective **metaT** for both participants:
```
metaT/CD136/CD136.1.fq.gz
metaT/CD136/CD136.2.fq.gz
metaT/CD138/CD138.1.fq.gz
metaT/CD138/CD138.2.fq.gz
metaT/CD140/CD140.1.fq.gz
metaT/CD140/CD140.2.fq.gz
metaT/CD142/CD142.1.fq.gz
metaT/CD142/CD142.2.fq.gz
metaT/CD146/CD146.1.fq.gz
metaT/CD146/CD146.2.fq.gz

metaT/CD237/CD237.1.fq.gz
metaT/CD237/CD237.2.fq.gz
metaT/CD238/CD238.1.fq.gz
metaT/CD238/CD238.2.fq.gz
metaT/CD240/CD240.1.fq.gz
metaT/CD240/CD240.2.fq.gz
metaT/CD242/CD242.1.fq.gz
metaT/CD242/CD242.2.fq.gz
metaT/CD244/CD244.1.fq.gz
metaT/CD244/CD244.2.fq.gz
```

### Note:
> MIntO expects input to be gzipped fastq files named by sample ID with the extentions `.1.fq.gz` and `.2.fq.gz` for the forward and reverse reads, respectively.

> MIntO expects each sample to have its own directory (named by sample ID) with the paired end files - e.g. sample `CD136` should have `CD136/CD136.1.fq.gz` and `CD136/CD136.2.fq.gz`.

> MIntO expects the same sample ID in metaG and metaT reads to match the data and generate the gene and function expression profiles.

## 2.3. Copy the metadata

Let us copy metadata from the MIntO repository.
```console
[user@server mypath]$ mkdir /mypath/IBD_tutorial
[user@server mypath]$ cp $MINTO_DIR/tutorial/metadata/tutorial_metadata.txt /mypath/IBD_tutorial
```

## 2.4. Our objective

The samples above have been filtered from the original ones and only include reads matching to 5 genomes:
* _Faecalibacterium prausnitzii_
* _Parabacteroides distasonis_
* _Bacteroides fragilis_
* _Ruminococcus bromii_
* _Bacteroides uniformis_ 

Here, we are going to retrieve these MAGs from **metaG** using the _genome-based assembly-dependent_ mode. And then integrate **metaT** and **metaT** for matching samples.

Let's go! 

# 3. Analysis with MIntO

## Tips on running `Snakemake`:

> In this tutorial, we provide commands to perform analysis on a standalone server without a queuing system. If you have `slurm` on your cluster, you can replace `--cores 8` with `--cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --local-cores 8` in all `Snakemake` commands to let `slurm` manage your jobs. This will create error and output files for each `Snakemake` rule run via slurm as `slurm-<rulename>.o<JobID>` and `slurm-<rulename>.e<JobID>`, respectively.

> You can have a better look at how to launch MIntO with different clusters in the [snakemake  documentation](https://snakemake.readthedocs.io/en/stable/executing/cluster.html).

> You can add `--dry-run -p` to the snakemake command line for a **dry run** listing what will happen.

## 3.1. STEP1: Quality Control - Part 1 (QC_1)
QC_1 stands for Quality Control Part 1, to first remove sequencing adapters and low quality bases.

`QC_1.smk` requires the configuration file `QC_1.yaml` which has to be filled out by the user. You can find an example configuration file at `$MINTO_DIR/configuration/QC_1.yaml` and the one used to run this tutorial [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/QC_1.yaml)! 

We will take a look into the `# General settings` and `# ILLUMINA` sections, please find out more about other parameters included in `QC_1.yaml` [here](https://github.com/arumugamlab/MIntO/wiki/README-file#parameters-used-in-qc_1smk-should-be-included-in-qc_1yaml).

### "General settings" section for **metaG**

Here's the `#General settings` section for **metaG** analysis.
```
######################
# General settings
######################
PROJECT: IBD_tutorial
working_dir: /mypath/IBD_tutorial
omics: metaG
local_dir: /scratch/johndoe/IBD_tutorial
minto_dir: /server/apps/MIntO
METADATA: /mypath/IBD_tutorial/tutorial_metadata.txt
raw_reads_dir: /mypath/IBD_tutorial_raw/metaG
```

The different variables or fields are described below.

| Field | Description |
|-------|-------------|
|PROJECT | Name of the project (shared between **metaG** and **metaT**)|
|working_dir | Path to the project working directory, where MIntO will generate the outputs. Should use same location for project with both **metaG** and **metaT**.  |
|omics     | `metaG` |
|local_dir | Path to a directory on the local disk on the server (where writing files is faster).<br/> Intermediate files will be created there and final results moved to `working_dir`. <br/>If you have no idea about what I am talking about, think of `local_dir` as a temporary directory with a lot of space!|
|minto_dir | Path to the directory where you have installed MIntO, in this case our `$MINTO_DIR` |
|METADATA  | Path to the file with sample metadata |
|raw_reads_dir | Path to the directory with metaG raw reads |


### "General settings" section for **metaT**
Here's the `#General settings` section for **metaT** analysis.
```
######################
# General settings
######################
PROJECT: IBD_tutorial
working_dir: /mypath/IBD_tutorial
omics: metaT
local_dir: /scratch/johndoe/IBD_tutorial
minto_dir: /server/apps/MIntO
METADATA: /mypath/IBD_tutorial/tutorial_metadata.txt
raw_reads_dir: /mypath/IBD_tutorial_raw/metaT
```

The different variables or fields are described below.

| Field | Description |
|-------|-------------|
|PROJECT | Name of the project (shared between **metaG** and **metaT**)|
|working_dir | Path to the project working directory, where MIntO will generate the outputs. Should use same location for project with both **metaG** and **metaT**. |
|omics     | `metaT` |
|local_dir | Path to a directory on the local disk on the server (where writing files is faster).<br/> Intermediate files will be created there and final results moved to `working_dir`. <br/>If you have no idea about what I am talking about, think of `local_dir` as a temporary directory with a lot of space!|
|minto_dir | Path to the directory where you have installed MIntO, in this case our `$MINTO_DIR` |
|METADATA  | Path to the file with sample metadata |
|raw_reads_dir | Path to the directory with metaT raw reads |

### Note:
> Don't forget to replace `/mypath/` with your path!

> Use **same** locations for `working_dir` for both **metaG** and **metaT** from the same study for integrating them to gene expression.

### "Read quality filtering" section for **metaG** and **metaT**

```
# Read quality filtering
trimmomatic_adaptors: 
TRIMMOMATIC_simple_clip_threshold: 7
TRIMMOMATIC_index_barcodes:
TRIMMOMATIC_threads: 8
TRIMMOMATIC_memory: 5
perc_remaining_reads: 95
```

### "ILLUMINA" section for **metaG** and **metaT**
This is a list of sample identifiers in the `yaml` format. Each sample id is given in a line prepended by `-`.
```
ILLUMINA:
- CD136
- CD138
- CD140
- CD142
- CD146
- CD237
- CD238
- CD240
- CD242
- CD244
```

### Launching QC_1 jobs

Once the configuration file [metaG/QC_1.yaml](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/QC_1.yaml) has been copied to working directory and properly filled out, `QC_1.smk` can be launched for **metaG**:
```console
[user@server mypath]$ mkdir /mypath/IBD_tutorial/metaG
[user@server mypath]$ cd /mypath/IBD_tutorial/metaG
[user@server metaG]$ cp $MINTO_DIR/tutorial/configuration/metaG/QC_1.yaml .
[user@server metaG]$ conda activate MIntO
(MIntO) [user@server metaG]$ snakemake --snakefile $MINTO_DIR/smk/QC_1.smk --use-conda --restart-times 0 --keep-going --latency-wait 60 --configfile QC_1.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

For **metaT**, the `QC_1.smk` can be launched after copying the configuration file [metaT/QC_1.yaml](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaT/QC_1.yaml) and filling it out properly:

```console
[user@server mypath]$ mkdir /mypath/IBD_tutorial/metaT
[user@server mypath]$ cd /mypath/IBD_tutorial/metaT
[user@server metaT]$ cp $MINTO_DIR/tutorial/configuration/metaT/QC_1.yaml .
[user@server metaT]$ conda activate MIntO
(MIntO) [user@server metaT]$ snakemake --snakefile $MINTO_DIR/smk/QC_1.smk --use-conda --restart-times 0 --keep-going --latency-wait 60 --configfile QC_1.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

### When QC_1 finishes

Once `QC_1.smk` finishes to run, MIntO generates the directory `/mypath/IBD_tutorial/metaG/1-trimmed` and partially filled out `/mypath/IBD_tutorial/metaG/QC_2.yaml` configuration file (or the corresponding files in `/mypath/IBD_tutorial/metaT`) to run the next step for each `omics`. [Here](https://github.com/arumugamlab/MIntO/blob/main/configuration/QC_2.yaml) you can see how `QC_2.yaml` file looks like. 
Importantly, `QC_1.smk` estimates the value for `TRIMMOMATIC_minlen` field in `QC_2.yaml` and fills it for you. This is the read-length cutoff that will retain `perc_remaining_reads` percent reads (by default `95%` reads are retained).

## 3.2. STEP2: Quality Control - Part 2 (QC_2)

The second part of the quality control is to remove reads that are shorter than `TRIMMOMATIC_minlen` and delete host-derived sequences.

It uses a `yaml` file that we typically name as `QC_2.yaml`. Take a look at the complete `QC_2.yaml` file [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaT/QC_2.yaml). Let us look at the structure of `QC_2.yaml`.

### "General settings" section

For both **metaG** and **metaT**, this section is identical to that in `QC_1.yaml`. This is also autofilled by `QC_1.smk` for you. Normally, you need not edit these fields at this step.

### "Read length filtering" section

This section sets the parameters for length trimming using **Trimmomatic**. This is also autofilled by `QC_1.smk` for you. Normally, you need not edit these fields at this step.

### "Host genome filtering" section

This section sets the parameters for filtering host reads. Here's an example:
```
# Host genome filtering
PATH_host_genome: /mypath/IBD_tutorial
NAME_host_genome: build_hg18_subset.fna
BWA_index_host_memory: 40
BWA_host_threads: 8
BWA_host_memory: 40
```
Let us dissect this.

| Field | Auto-filled? | Description |
|-------|--------------|-------------|
| PATH_host_genome      | No  | Location of the host genome bwa2 database.<br/> We highly recommend to use a local disk for the host genome database. This will make the alignments much faster. |
| NAME_host_genome      | No  | Name of the database (prefix used when building index with `bwa-mem2 index`) |
| BWA_index_host_memory | Yes | Estimated memory usage (in GB) by `bwa-mem2 index` |
| BWA_host_threads      | Yes | Number of threads when aligning using `bwa-mem2 mem` |
| BWA_host_memory       | Yes | Estimated memory usage by `bwa-mem2 mem` |

**BWA** program parameters (`BWA_*` fields) are autofilled with by `QC_1.smk` with default values corresponding to filtering against human genome. Normally, you need not edit these fields. However, `host_genome` fields need to be filled by the user.
There are two scenarios that can happen with host genome filtering.

<dl>
  <dt><b>Scenario 1</b> - `<PATH_host_genome>/BWA_index/<NAME_host_genome>.bwt.2bit.64` exists</dt>
  <dd>Since index exists, it will not be created. Alignment can proceed.</dd>
  <dt><b>Scenario 2</b> - `<PATH_host_genome>/<NAME_host_genome>` exists</dt>
  <dd>If the `.bwt.2bit.64` file (and others) are missing, then `bwa-mem2 index` will be used to create the database at `<PATH_host_genome>/BWA_index/<NAME_host_genome>.bwt.2bit.64`.</dd>
</dl>

The samples for this tutorial come from human fecal metagenomes already filtered by host-derived sequences. Thus, there is no need to index the entire human genome (build hg38) and map the reads to it. For a fast test on how this step works, we will map the reads to a [subset of the human genome](https://github.com/arumugamlab/MIntO/blob/main/tutorial/build_hg18_subset.fna) (`$MINTO_DIR/tutorial/build_hg18_subset.fna`).

```console
[user@server mypath]$ cd /mypath/IBD_tutorial
[user@server IBD_tutorial]$ cp $MINTO_DIR/tutorial/build_hg18_subset.fna /mypath/IBD_tutorial
```

### "Ribosomal RNA depletion" section

For **omics: metaT**, _ribosomal RNA sequences_ will be removed from the metaT reads using **sortmeRNA** software. For this, the user has to specify the path to the ribosomal RNA database. Here are the fields:

```
# Ribosomal RNA depletion
sortmeRNA_threads: 4
sortmeRNA_memory: 5
sortmeRNA_db: /server/apps/MIntO/data/rRNA_databases
sortmeRNA_db_idx: /server/apps/MIntO/data/rRNA_databases/idx
```

> If the ribosomal RNA database has been downloaded using [`dependencies.smk`](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies), the database will be located at `$MINTO_DIR/data/rRNA_databases` and the database index at `$MINTO_DIR/data/rRNA_databases/idx`. These values are autofilled by `QC_1.smk`. If you downloaded them manually, please update these fields accordingly.

### "Assembly-free taxonomy profiling" section

The user has to select the [taxonomic profiling](https://github.com/arumugamlab/MIntO/wiki/README-file-original#assembly-free-taxonomy-profiling-when---metag-in-working_dirmetagqc_2yaml) tool (`MetaPhlan` or `mOTUs3`). By default, `QC_1.smk` autofills profiler name as `mOTUs3` (**motus_rel**, relative abundance), which will be used by this tutorial.

```
# Assembly-free taxonomy profiling
TAXA_threads: 8
TAXA_memory: 10
taxa_profile: motus_rel
```

> While taxonomy profiling is normally performed for **metaG**, MIntO can perform this also for **metaT** data. If you do not need this for **metaT**, just remove the section from `QC_2.yaml`.

### "Analysis parameters" section

At the end of **QC_2** step, alpha- and beta-diversity plots will be generated. Visualization can be enhanced using metadata variables, e.g. coloring using some feature. Also, further `yaml` files for other steps will be created using the main analysis variable. These need to be defined in `QC_2.yaml`.
The main variable/factor of interest in the study will be used to define co-assemblies, and to color the points in visualization. This is a **required variable** and must be defined in the metadata file also. Other variables are optional. The second factor will be used to shape the points. The column headers or variable names in the **metadata** file denoted by `METADATA` field can be passed via `QC_2.yaml` for this purpose.
For example, in a case-control cohort, `MAIN_factor` could be `disease_status`, and `PLOT_factor2` could be `sample_site`. For time-series data, visualizing metrics over time can be useful.

| Field        | Required | Auto-filled? | Description |
|--------------|----------|--------------|-------------|
| MAIN_factor  | Yes      | No           | the main factor in the metadata file to differentiate in visualization (using color) |
| PLOT_factor2 | No       | No           | the second factor in the metadata file to differentiate in visualization (using shape) |
| PLOT_time    | No       | No           | name of the factor in the metadata file denoting time (e.g. hour, day) |

In this tutorial, we will use subject (variable `participant_ID2`) as `MAIN_factor` and week (variable `week_n`) as `PLOT_time`.

```
#####################
# Analysis parameters
#####################

MAIN_factor: participant_ID2
PLOT_factor2:
PLOT_time: week_n
```

### "ILLUMINA" section

For both **metaG** and **metaT**, this section is identical to that in `QC_1.yaml`. This is also autofilled by `QC_1.smk` for you. Normally, you need not edit these fields at this step.

### Launcing QC_2 jobs

Once the configuration file has been filled out for **metaG**, `QC_2.smk` can be launched: 
```console
[user@server mypath]$ cd /mypath/IBD_tutorial/metaG
[user@server metaG]$ conda activate MIntO
(MIntO) [user@server metaG]$ snakemake --snakefile $MINTO_DIR/smk/QC_2.smk --use-conda --restart-times 0 --keep-going --latency-wait 60 --configfile QC_2.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

For **metaT**:
 
```console
[user@server mypath]$ cd /mypath/IBD_tutorial/metaT
[user@server metaT]$ conda activate MIntO
(MIntO) [user@server metaT]$ snakemake --snakefile $MINTO_DIR/smk/QC_2.smk --use-conda --restart-times 0 --keep-going --latency-wait 60 --configfile QC_2.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

After the second quality control (`QC_2.smk`), the configuration file [`assembly.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/assembly.yaml) will be ONLY generated in the `/mypath/IBD_tutorial/metaG` directory. 

## 3.3. STEP3: Assembly and binning preparation (ONLY FOR metaG)

This step assembles `metaG` reads into contigs and prepares them for the next step, which is the recovery of metagenome-assembled genomes (MAGs). This step is only required in the _genome-based assembly-dependent_ mode.

### Note

> The `assembly.yaml` file **is used by two different Snakemake scripts** (`assembly.smk` and `binning_preparation.smk`). 

In `assembly.yaml` there are different fields to set up, (have a look [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/assembly.yaml)), including:

 - **MetaSPADEs** for (i) individual assembly of short-reads and (ii) hybrid assembly of short-reads and long reads
 - **MEGAHIT** for  co-assembly of short-reads
 - **MetaFlye** for  individual assembly of long-reads
 
> Here, only the first two steps will be run because there are only short-reads. **MEGAHIT** is used to run the co-assembly of all reads (*Full*) and the co-assembly per participant (*CD1* and *CD2*).

Also, **BWA** and **SAMTOOLS** parameters have to be set up to map back the reads to the assemblies (performed by `binning_preparation.smk`)

The complete `assembly.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/assembly.yaml). You can launch `assembly.smk` using:
```console
[user@server mypath]$ cd /mypath/IBD_tutorial/metaG
[user@server metaG]$ conda activate MIntO
(MIntO) [user@server metaG]$ snakemake --snakefile $MINTO_DIR/smk/assembly.smk --use-conda --use-singularity --restart-times 2 --keep-going --latency-wait 60 --configfile assembly.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

And once it has finished, launch `binning_preparation.smk`:
```console
[user@server mypath]$ cd /mypath/IBD_tutorial/metaG
[user@server metaG]$ conda activate MIntO
(MIntO) [user@server metaG]$ snakemake --snakefile $MINTO_DIR/smk/binning_preparation.smk --use-conda --use-singularity --restart-times 2 --keep-going --latency-wait 60 --configfile assembly.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

When `binning_preparation.smk` has finished, the configuration file [`mags_generation.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/mags_generation.yaml) will be available at `/mypath/IBD_tutorial/metaG`.

## 3.4. STEP4: Retrieving MAGs (ONLY FOR metaG)

This step generates MAGs using `VAMB`. The MAGs will be checked by quality with `CheckM` and clustered together with `CoverM` in order to obtain a subset of representative genomes of the community. 

> Here, we will retrieve 5 different MAGs.

In the config file [`mags_generation.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/mags_generation.yaml) the user can choose to perform:

 - **Annotation of the genomes** with `Prokka` 
 - **Taxonomy annotation** with `PhyloPhlAn`

**Note:**
> The following steps in the pipeline to generate the gene and functiona profiles require `Prokka` output.
> Thus, in the configuration file `mags_generation.yaml`, the parameter `RUN_PROKKA` should be set to `yes`.

The complete `mags_generation.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/mags_generation.yaml), where `Prokka` and `PhyloPhlAn` are set to `yes`.

```console
[user@server mypath]$ cd /mypath/IBD_tutorial/metaG
[user@server metaG]$ conda activate MIntO
(MIntO) [user@server metaG]$ snakemake --snakefile $MINTO_DIR/smk/mags_generation.smk --use-conda --use-singularity --restart-times 0 --keep-going --latency-wait 60 --configfile mags_generation.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

## 3.5. STEP5: Annotation of genes and mapping
The configuration file [mapping.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/mapping.yaml) will be generated after running `QC_2.smk`. STEP4 can be skipped if the reads are mapped to reference genomes or to a gene catalog (without retrieving the MAGs). 
This configuration file can be found in both `/mypath/IBD_tutorial/metaG` and `/mypath/IBD_tutorial/metaT` directories, which is used by `gene_annotation.smk` and `gene_abundace.smk`. 

The `gene_annotation.smk` script can be launched if genomes are used as reference (ONLY in _genome-based_ mode: retrieved MAGs or the reference genomes). In fact, this step is useful to annotate the genes from the genomes using different databases: eggNOG, KEGG and dbCAN. 

If you are using a set of reference genomes (_genome-based assembly-free_ mode), the user should provide genomes as FASTA files `.fna`, genome features as GFF files `.gff`, and amino acid sequences of protein-coding genes as FASTA files `.faa`. Also, the reference genomes should be organise with a structure identical to the one that `MIntO` generates when running `mags_generation.yaml`. 

E.g.: the files distribution for two reference genomes downloaded to `mypath/genomes_database` should have this distribution:

    genomes_database
        genome1
            genome1.fna genome1.faa genome1.gff
        genome2
            genome2.fna genome2.faa genome2.gff

In _genome-based assembly-free_ mode, the `mapping.yaml` will look like this: 
     
    # Map reads to reference
    map_reference: reference_genome
    PATH_reference: path_to/genomes_database
    NAME_reference:

In this tutorial, we are running _genome-based assembly-dependent_ mode, using the retrieved MAGs from **metaG**. The `mapping.yaml` will look like this: :

    # Map reads to reference
    map_reference: MAG
    PATH_reference: 
    NAME_reference:

In addition, the user can choose which databases use for the annotation: `eggNOG`, `KEGG` and/or `dbCAN`. The complete `mapping.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/mapping.yaml), where `dbCAN` annotation is run.

`gene_annotation.smk` can be launched as:

```console
[user@server mypath]$ cd /mypath/IBD_tutorial/metaG
[user@server metaG]$ conda activate MIntO
(MIntO) [user@server metaG]$ snakemake --snakefile /mypath/MIntO/smk/gene_annotation.smk --use-conda --restart-times 0 --keep-going --latency-wait 60 --configfile mapping.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

When running `gene_annotation.smk`, a new directory will be generated called `/mypath/IBD_tutorial/DB` (database), which includes the result of gene annotation using the different databases (`eggNOG`, `KEGG` and/or `dbCAN`).

`gene_abundance.smk` uses `gene_annotation.smk` outputs to map the reads to the annotated genes (`/mypath/IBD_tutorial/DB`) and calculates the gene (`omics: metaG`) and transcript (`omics: metaT`) abundances.

`gene_abundance.smk` should be launched two times, one with each omics:

```console
[user@server mypath]$ cd /mypath/IBD_tutorial/metaG
[user@server metaG]$ conda activate MIntO
(MIntO) [user@server metaG]$ snakemake --snakefile /mypath/MIntO/smk/gene_abundance.smk --use-conda --restart-times 0 --keep-going --latency-wait 60 --configfile mapping.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

   **Note:**
To launch `gene_abundance.smk` for **metaT**, just change `--configfile /mypath/IBD_tutorial/metaT/mapping.yaml`. Take a look at the complete `mapping.yaml` file for **metaT** [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaT/mapping.yaml)

When running the _gene-catalog based assembly-free_ mode (e.g. using the IGC), the `mapping.yaml` will look like this: 
     
    # Map reads to reference
    map_reference: reference
    PATH_reference: mypath/IGC_database
    NAME_reference: IGC.faa.gz

Once `gene_abundance.smk` has finished to run, the configuration file [`data_integration.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/data_integration.yaml) will be available at `/mypath/IBD_tutorial/`.

## 3.6. STEP6: Data integration
Finally, we arrived to the last part of MIntO... the most important! Where the data from `metaG` and `metaT` are integrated together.

The [`data_integration.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/data_integration.yaml) is generated at `/mypath/IBD_tutorial/`.

The complete `data_integration.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/data_integration.yaml).
> In `data_integration.yaml`, omics has to be metaG_metaT in the `# General parameters` in order to integrate metaG and metaT results! Read more about the required parameters [here](https://github.com/arumugamlab/MIntO/wiki/README-file#parameters-used-in-integrationsmk-should-be-included-in-data_integrationyaml).

You can run `data_integration.smk` like this:

```console
[user@server mypath]$ cd /mypath/IBD_tutorial
[user@server IBD_tutorial]$ conda activate MIntO
(MIntO) [user@server IBD_tutorial]$ snakemake --snakefile /mypath/MIntO/smk/data_integration.smk --use-conda --restart-times 0 --keep-going --latency-wait 60 --configfile data_integration.yaml --conda-prefix $MINTO_DIR/conda_env --jobs 4 --cores 8
```

   **Note:**
This step has to be run once!

## 3.7. STEP7: Visualisation and outputs
All the relevant outputs for the user will be generated in the folder `/mypath/IBD_tutorial/outputs`:

 - assembly-free and assembly-based taxonomic profiles 
 - gene profiles, including the gene IDs (generated by Prokka when selecting assembly-dependent mode or sequence IDs when choosing assembly-free mode) and normalised gene abundance, transcript or expression
 - function profiles per database, including the function IDs, function description and function abundance, transcript or expression normalized counts. For an easier downstream analysis of these data, phyloseq objects are generated for the taxonomic, gene and function profiles.

In addition, MIntO also generate plots useful to have a preliminary idea of the community analysed and to help the user for downstream analysis:

- [Relative abundance of the top 15 genera from the assembly-free taxonomic profile](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/motus_rel.Top15genera.pdf) 
- PCoA plots using the taxonomy
- [PCoA using gene profiles](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/GE.PCoA-bray.pdf) 
- [PCoA using function profiles](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/FE.dbCAN.enzclass.PCoA-bray.pdf) from the different databases  
- [Summary of genes and features](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/GE_FE_features.pdf) per function database that are expressed in the data.

   **Note:**
After running MIntO, remember to delete the local directory (`/scratch/johndoe/IBD_tutorial`).