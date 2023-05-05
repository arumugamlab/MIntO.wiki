We have designed MIntO installation to be easy, if you follow these instructions.


## 1. Prerequisites

Some of the tasks in metagenomic or metatranscriptomic data analysis are memory- and cpu-heavy. Therefore, it is recommended that you have a powerful server, or even better a high-performance compute cluster.

### 1.1. Hardware requirements

We benchmarked MIntO using a 64-bit Linux server with 2x AMD EPYC 7742 64-Core processors and 2TB of memory ([Saenz et al, 2022](https://doi.org/10.3389/fbinf.2022.846922)). When restricting snakemake to use 10GB of memory and 96 CPUs, the running time was 160 minutes.

> Our recommendation is to use a 64-bit linux server with at least 8 CPUs and 64 GB RAM. More CPUs and memory will result in shorter execution in real time.

### 1.2. Software requirements

The only software prerequisite is to have `conda` installed on your server. If you have `conda` installed on your server, you can directly proceed to [MIntO Installation](#minto-installation). Anaconda can be downloaded and installed following [these instructions](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html).

> Please note:
> - We tested out pipeline on a 64-bit Linux system using Anaconda3.
> - In order to download and install Anaconda, there should be a minimum of 3 GB disk space on your disk.
> - After installing conda, please close the console for the changes to be active. You might have to open a new terminal.


## 2. MIntO Installation

MIntO uses Snakemake as the workflow software.

### 2.1. Install Snakemake

We recommend that you create a `conda` environment only for MIntO that includes Snakemake. This way, you can mess with all the configurations within that `conda` environment. You can install Snakemake as follows:
```
$ conda create -c conda-forge -n MIntO mamba
$ conda activate MIntO
$ mamba install -c conda-forge -c bioconda snakemake
```
Check the official [Snakemake installation instructions](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) if you need further details.

### 2.2. Choose MIntO installation location

You have to choose an installation location. Please make sure that there is enough space available in that location. When the dependencies are installed and all `conda` environments are created, it occupied `84GB` on our server. Let us assume during this tutorial that you want MIntO to be installed in `/server/apps/MIntO`.

### 2.3. Get MIntO

Now, clone MIntO repository into installation location. Since you want MIntO to be installed in `/server/apps/MIntO`,  you can do the following:
```
$ cd /server/apps
$ git clone https://github.com/arumugamlab/MIntO.git
```

This will clone MIntO code into `/server/apps/MIntO`.

We will use `$MINTO_DIR` in the rest of the tutorial to denote this installation location. If you copy-paste commands in Section 3, please set the variable to the right location. E.g.,
```
$ MINTO_DIR=/server/apps/MIntO
```


## 3. Download MIntO dependencies and databases

MIntO uses compartmentalized conda environments with software relevant for the individual steps in the workflow. Therefore, you need all the necessary software dependencies and need to download the databases that they use. Luckily, we provide a script that can do that automatically for you.

### 3.1. Edit the dependency-installation configuration file

MIntO will install all dependencies automatically using Snakemake, but it needs to know where to install. It should be given in the `minto_dir` field in `$MINTO_DIR/configuration/dependencies.yaml`.
> Check the repository-version of the [dependencies.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/dependencies.yaml) file.

You should  provide a temporary location with enough space in the `local_dir` field. In addition, the user has to specify the number of threads and GB per threads to use when downloading the databases and indexing the rRNA database. Here is an example of a completed configuration file:

```
$ cat configuration/dependencies.yaml
######################
# General settings
######################
local_dir: /scratch/johndoe
minto_dir: /server/apps/MIntO

download_memory: 5
download_threads: 2
rRNA_index_memory: 5
rRNA_index_threads: 2
```

> Note that we did not write `$MINTO_DIR` in the `dependencies.yaml` file, but the actual location.

### 3.2. Install the dependencies

MIntO uses several databases that can be downloaded using the Snakemake script `dependencies.smk` and the configuration file `dependencies.yaml`.
> Check the repository-version of the [dependencies.smk](https://github.com/arumugamlab/MIntO/blob/main/smk/dependencies.smk) and the [dependencies.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/dependencies.yaml) files.

The Snakemake script can be launched like this:
```
snakemake --snakefile $MINTO_DIR/smk/dependencies.smk --use-conda --restart-times 0 --keep-going --latency-wait 60  --jobs 4 --configfile $MINTO_DIR/configuration/dependencies.yaml --conda-prefix $MINTO_DIR/conda_env --cores 8
```

If you have the `slurm` queuing system, you could let `slurm` manage the tasks for you by launching it as:
```
snakemake --snakefile $MINTO_DIR/smk/dependencies.smk --use-conda --restart-times 0 --keep-going --latency-wait 60  --jobs 4 --configfile $MINTO_DIR/configuration/dependencies.yaml --conda-prefix $MINTO_DIR/conda_env --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A"
```

The `dependencies.smk` smk script downloads and installs the necessary conda environments in the directory specified in `dependencies.yaml` (in this case `/server/apps/MIntO/conda_env`).
> You can add `--dry-run -p` to the snakemake command line for a **dry run** showing the commands that would be run, but without actually doing anything.

### 3.3. Enabling the use of GPUs for VAMB (vamb.yaml)

For generating metagenome-assembled genomes (MAGs), MIntO uses [VAMB](https://github.com/RasmussenLab/vamb) (Nissen *et al*, Nature biotech 2021), which is among the best MAG-generation tools out there. By default, MIntO uses a conda environment for the non-GPU version of VAMB, thus it will run without GPU (`VAMB_GPU: no` in `mags_generation.yaml` configuration file). If you are using a computer with GPU, please check [this file](https://github.com/arumugamlab/MIntO/blob/main/envs/vamb.yaml) and change it accordingly with your specifications. You may have to play with this a little bit, as driver-mismatches are common issues with getting things to work.
> Please note:
> If you have cuda 11, you can try to uncomment the lines in the `vamb.yaml`. It should work in most cases!
