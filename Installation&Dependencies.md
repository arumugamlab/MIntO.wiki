In order to use MIntO, you have to prepare all the necessary dependencies and to download the databases that the pipeline uses. 

# Preliminary step 
You can clone MIntO repository in your computer. This can be easily done with:

    git clone https://github.com/arumugamlab/MIntO.git


# Dependencies

MIntO has two dependencies: `Conda` and `FetchMGs`.

## FetchMGs installation 
FetchMGs can be downloaded and installed following the instruction at https://github.com/motu-tool/fetchMGs.

## Anaconda installation
Anaconda can be downloaded and installed following [these instructions](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html).

> Please note: 
> - We tested out pipeline on a 64-bit Linux system using Anaconda3. 
> - In order to download and install Anaconda, there should be a minimum of 3 GB disk space on your disk.
> - After installing conda, please close the console for the changes to be active. You might have to open a new terminal.


## Snakemake installation
Snakemake can be downloaded and installed using `Conda`, following [these instructions](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html).

## Samtools installation
Samtools (http://www.htslib.org/download/) can be downloaded and installed using `Conda`, following [these instructions] (https://anaconda.org/bioconda/samtools)

# Download Databases

## Automatic download (suggested!)
MIntO uses several databases that can be downloaded using the smk script `dependencies.smk` and the configuration file `dependencies.yaml`. 
> Check the [dependencies.smk](https://github.com/arumugamlab/MIntO/blob/main/smk/dependencies.smk) and the [dependencies.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/dependencies.yaml) files.

The `dependencies.smk` smk script downloads and installs the necessary environments to run all the pipeline in the directory specified in `dependencies.yaml` (in this case `/mypath/MIntO/tmp_env`). In addition, the user has to specify the number of threads and GB per threads to use when downloading the databases and indexing the rRNA database. 

**Note that MIntO runs [VAMB](https://github.com/RasmussenLab/vamb) without GPU by default. To use VAMB with GPU, please modify the environment `vamb.yaml` following the [instructions](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies#vamb-environment-vambyaml).**

> We benchmarked MIntO using a 64-bit Linux server with 2x AMD EPYC 7742 64-Core processors and 2TB of memory. When restricting snakemake to use 10GB of memory and 96 CPUs, the running time was 160 minutes.

> Our recommendation is to use a 64-bit linux server with at least 8 CPUs and 64 GB RAM. More CPUs and memory will result in shorter execution in real time.

The snakemake file can be launched like this:

    snakemake --snakefile MIntO/smk/dependencies.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60  --jobs 4 --configfile <PathToMIntO>/MIntO/configuration/dependencies.yaml --conda-prefix /mypath/MIntO/tmp_env

> You can add `-np` to the snakemake command line for a **dry run**.


### VAMB environment (vamb.yaml)
As explained before, `dependencies.smk` installs the necessary conda environments. 
By default, MIntO uses a conda environment for VAMB without GPU specification, thus it will run without GPU (`VAMB_GPU: no` in `mags_generation.yaml` configuration file). 
If you are using a computer with GPU, please check [this file](https://github.com/arumugamlab/MIntO/blob/main/envs/vamb.yaml) and change it accordingly with your specifications :blush:.


> Please note: 
> If you have cuda 11, you can try to uncomment the lines in the `vamb.yaml`. It should work! 
    


## Manual download 

The user can also download the required databases manually.

**SortMeRNA**  database should be downloaded before running `QC_2.smk` . 

**EggNOG**, **KOfam** and **dbCAN** should be downloaded before running `gene_annotation.smk`.




### SortMeRNA

SortMeRNA databases can be downloaded [here](https://github.com/biocore/sortmerna/tree/master/data/rRNA_databases).
 
### EggNOG
[EggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper/) is used to download the eggNOG database. 
The user should:

 1. Download `emapperdb` using `download_eggnog_data.py` into the folder `MIntO/data/eggnog_data/data`. The python scrript is available [here](https://github.com/eggnogdb/eggnog-mapper/).
 2. Create a conda environment that will be used to download the eggNOG database `conda create env MIntO/envs/py38_env.yml --name`
 3. Activate the environment and download the database `conda activate  
python3 download_eggnog_data.py --data_dir MIntO/data/eggnog_data/data/ -P -M -f`

### KOfam 
[KOfamScan](https://github.com/takaram/kofam_scan) is used to download the KOfam database. 

The user should:

 1. Download KOfam database from ftp://ftp.genome.jp/pub/db/kofam/ and decompress it.
 2. Copy the HMMs profiles in the `profiles` directory into `MIntO/data/kofam_db/profiles` 
 3. Copy the `ko_list` file to `MIntO/data/kofam_db`

### dbCAN
[run_dbCAN](https://github.com/linnabrown/run_dbcan) tool is used to download the dbCAN database.

 1. The user should follow [these instructions](https://github.com/linnabrown/run_dbcan) to install the database. 
 2. The generated files should be then copied to `MIntO/data/dbCAN_db`
