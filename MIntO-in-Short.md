## Understanding MIntO workflow
MIntO (Microbiome Integrated Meta-Omics) is a highly versatile pipeline that uses `conda` environments, `singularity` containers and `snakemake` to run a combination of custom scripts and external softwares for the seven steps of the analysis: 

1. Quality control and pre-processing (`QC_1.smk` and `QC_2.smk`) 
2. Assembly-free taxonomy profiling (`QC_2.smk`)
3. Recovery of MAGs and taxonomic annotation (`assembly.smk`, `binning_preparation.smk` and `mags_generation.smk`) 
      only run in _genome-based assembly-dependent_ mode
4. Gene prediction and functional annotation (`gene_annotation.smk`)
      only run in _genome-based_ modes
5. Alignment and normalization (`gene_abundance.smk`)
      a. _genome-based_ mode: recovered MAG or publicly available genomes
      b. _gene-based_ mode: gene catalog
6. Integration: Gene and functional profiling (`data_integration.smk`)
      _Assembly-dependent_ or _assembly-free_ modes
7. Visualization and reporting

You can see MIntO as a pipeline that is built along the way: 
> only when a step is finished without errors, the user can fill out the required configuration file to launch the next step.

MIntO requires a configuration file as an input which includes several parameters used in each step by `snakemake` (i.e. number of available threads, memory). 
Each configuration file is generated when running the previous `snakemake` script. The configuration file should be partially filled out by the user with the correct parameters and required paths.

The configuration files are generated in the generated in the `working_dir/omics` (specified by the user). Only the last configuration file `data_integration.yaml`, required to run `data_integration.smk` will be created in the `working_dir` folder, because it uses both metagenomics and metatranscriptomics outputs from the previous runs. 

---
**PRECIOUS TIP:**
Having separate `yaml` files and `snakemake` scripts for running the pipeline is useful. For example, when the user already has high-quality reads, `assembly`, `mapping` or `gene abundance` can be directly launched, skipping the first steps of the pipeline. 
**Depending on user's preference and available data, MIntO can be used in different ways!** 



## Example 

You are all set up and MIntO has been installed in your computer at `/mypath/MIntO` (you have already read [installation&dependencies](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies)). 

> For this tutorial, we are going to use a subset of 10 gut microbiome samples, matching Illumina metagenomic and metatranscriptomic data, to illustrate the use of MIntO. 

We benchmarked MIntO using a 64-bit Linux system with 2x AMD EPYC 7742 64-Core processors and 2 TB of memory. When restricting snakemake to use XX of memory and 96 CPUs, the running time was as follows (5 hours in total):

- QC_1.smk - 4 minutes
- QC_2.smk - 20 minutes
- assembly.smk - 30 minutes
- binning_preparation.smk - 7 minutes
- mags_generation.smk - 180 minutes
- gene_annotation.smk - 15 minutes
- gene_abundance.smk - 7 minutes
- integration.smk - 5 minutes

The subset of 10 metagenomes from the ​​Inflammatory Bowel Disease Multi’omics Database (IBDMDB) correspond to two participants with Crohn’s disease, (`CD1` and `CD2`). 
   The samples for participant `CD1` are: CD136, CD138, CD140, CD142, CD146.

    /mypath/tutorial_raw/metaG/CD136/CD136.1.fq.gz
    /mypath/tutorial_raw/metaG/CD136/CD136.2.fq.gz
    /mypath/tutorial_raw/metaG/CD138/CD138.1.fq.gz
    /mypath/tutorial_raw/metaG/CD138/CD138.2.fq.gz
    /mypath/tutorial_raw/metaG/CD140/CD140.1.fq.gz
    /mypath/tutorial_raw/metaG/CD140/CD140.2.fq.gz
    /mypath/tutorial_raw/metaG/CD142/CD142.1.fq.gz
    /mypath/tutorial_raw/metaG/CD142/CD142.2.fq.gz
    /mypath/tutorial_raw/metaG/CD146/CD146.1.fq.gz
    /mypath/tutorial_raw/metaG/CD146/CD146.2.fq.gz
 
   The samples for participant `CD2` are: CD237, CD238, CD240, CD242 and CD244.

    /mypath/tutorial_raw/metaG/CD237/CD237.1.fq.gz
    /mypath/tutorial_raw/metaG/CD237/CD237.2.fq.gz
    /mypath/tutorial_raw/metaG/CD238/CD238.1.fq.gz
    /mypath/tutorial_raw/metaG/CD238/CD238.2.fq.gz
    /mypath/tutorial_raw/metaG/CD240/CD240.1.fq.gz
    /mypath/tutorial_raw/metaG/CD240/CD240.2.fq.gz
    /mypath/tutorial_raw/metaG/CD242/CD242.1.fq.gz
    /mypath/tutorial_raw/metaG/CD242/CD242.2.fq.gz
    /mypath/tutorial_raw/metaG/CD244/CD244.1.fq.gz
    /mypath/tutorial_raw/metaG/CD244/CD244.2.fq.gz
   
   And their respective metatranscriptomes for both participants:

    /mypath/tutorial_raw/metaT/CD136/CD136.1.fq.gz
    /mypath/tutorial_raw/metaT/CD136/CD136.2.fq.gz
    /mypath/tutorial_raw/metaT/CD138/CD138.1.fq.gz
    /mypath/tutorial_raw/metaT/CD138/CD138.2.fq.gz
    /mypath/tutorial_raw/metaT/CD140/CD140.1.fq.gz
    /mypath/tutorial_raw/metaT/CD140/CD140.2.fq.gz
    /mypath/tutorial_raw/metaT/CD142/CD142.1.fq.gz
    /mypath/tutorial_raw/metaT/CD142/CD142.2.fq.gz
    /mypath/tutorial_raw/metaT/CD146/CD146.1.fq.gz
    /mypath/tutorial_raw/metaT/CD146/CD146.2.fq.gz
 
    /mypath/tutorial_raw/metaT/CD237/CD237.1.fq.gz
    /mypath/tutorial_raw/metaT/CD237/CD237.2.fq.gz
    /mypath/tutorial_raw/metaT/CD238/CD238.1.fq.gz
    /mypath/tutorial_raw/metaT/CD238/CD238.2.fq.gz
    /mypath/tutorial_raw/metaT/CD240/CD240.1.fq.gz
    /mypath/tutorial_raw/metaT/CD240/CD240.2.fq.gz
    /mypath/tutorial_raw/metaT/CD242/CD242.1.fq.gz
    /mypath/tutorial_raw/metaT/CD242/CD242.2.fq.gz
    /mypath/tutorial_raw/metaT/CD244/CD244.1.fq.gz
    /mypath/tutorial_raw/metaT/CD244/CD244.2.fq.gz
   
   **To Remember:**

> MIntO expects each pair of reads should be grouped per sample ID in a separate directory with the corresponding sample ID name.
> MIntO expects FASTQ input files gzipped compressed with the extentions `.1.fq.gz` and `.2.fq.gz` for the forward and reverse reads, respectively!
> MIntO expects the same sample ID in metaG and metaT reads to match the data and generate the gene and function expression profiles.

You want to run MIntO with MAGs coming from these metagenomes. Let's go! 


### STEP1: QC_1
QC_1 stands for Quality Control 1, to first remove sequencing adapters and low quality bases! 

`QC_1.smk` requires the configuration file `QC_1.yaml` which has to be filled out by the user. You can find this configuration file at `/mypath/MIntO/data/QC1.yaml` and the one used to run this tutorial [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaG/QC_1.yaml)! 

We will take a look into the `# General settings` and `ILLUMINA` sections, please find out more about other parameters included in `QC_1.yaml` here.

`# General settings` for the **metagenomes**:

    ######################
    # General settings
    ######################
    PROJECT: MIntO_tutorial # a significant name for you
    working_dir: /mypath/MIntO_tutorial_output # path where MIntO will generate the outputs and folders
    omics: metaG # we are working with metaG
    local_dir: /mypath/tmp/MIntO_tutorial_metaG # this is useful if for example working on file is faster in a specific location, the analysis will be performed there and then moved to {working_dir}. If you have no idea about what I am talking about, local_dir can be a temporal directory :) 
    minto_dir: /mypath/MIntO # path where you have installed MIntO
    raw_reads_dir: /mypath/tutorial_raw/metaG # location of the raw reads for the metagenomes 
   
`# General settings` for the **metatranscriptomes**:

    ######################
    # General settings
    ######################
    PROJECT: MIntO_tutorial # a significant name for you
    working_dir: /mypath/MIntO_tutorial_output # path where MIntO will generate the outputs and folders
    omics: metaT # we are working with metaT! 
    local_dir: /mypath/tmp/MIntO_tutorial_metaT
    minto_dir: /mypath/MIntO # path where you have installed MIntO 
    raw_reads_dir: /mypath/tutorial_raw/metaT # location of the raw reads for the metatranscriptomes 

`ILLUMINA` for **metagenomes** and **metatranscriptomes**:
    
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

Once the [configuration file](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaG/QC_1.yaml) have been filled out, `QC_1.smk` can be then launched for **metagenomics** with:

    snakemake --snakefile /mypath/MIntO/smk/QC_1.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/MIntO_tutorial/configuration/QC_1_metaG.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env 

For **metatranscriptomics**, the `QC_1.smk` can be then launched with the configuration file for [metatranscriptomics](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaT/QC_1.yaml):

    snakemake --snakefile /mypath/MIntO/smk/QC_1.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/MIntO_tutorial/configuration/QC_1_metaT.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env
  
  You can have a better look to how to launch MIntO with different cluster here. 
  In the example we used a cluster with `sbatch`, but please take also a look to [snakemake  documentation](https://snakemake.readthedocs.io/en/stable/executing/cluster.html).

> You can add -np to the snakemake command line for a dry run

After `QC_1.smk` finishes to run, MIntO generates `/mypath/tutorial/metaG` (or `/mypath/tutorial/metaT`) and `QC_2.yaml` config file (partially filled out) to run the next step for each `omics`. Here you can see how it looks like [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/QC_2.yaml)). 

### STEP2: Launching  QC_2
The second part of the quality control is to remove reads that are too short and delete host-derived sequences.
Additionally, when `omics` is metaG, it will perform a taxonomic profiling. However, when `omics` is metaT, ribosomal RNA sequences will be depleted.

The user has to finish to fill put the `QC_2.yaml` file with the threads and parameters required to run `Trimmomatic` , `BWA` and specify the path to the host genome FASTA file.
When `omics` is metaG, the user has to select the software to generate the taxonomic profiling (`MetaPhlan` or `mOTUs2`). In this tutorial we selected `mOTUs2` and the complete `QC_2.yaml` file is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaG/QC_2.yaml).

Once the configurations file have been filled out, `QC_2.smk` can be then launched for **metagenomics** with: 

    snakemake --snakefile /mypath/MIntO/smk/QC_2.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/tutorial/metaG/QC_2.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env 
   
When `omics` is [metaT](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaT/QC_2.yaml), the user has to specify the path to the ribosomal RNA database. If the ribosomal RNA database has been downloaded using `dependencies.smk` **(add link)**, the database will be located at `/mypath/MIntO/data/rRNA_databases` and its index at `/mypath/MIntO/data/rRNA_databases/idx`
 
   **Note:**
Here the `QC_2.yaml` is in the `working_dir/omics`
To launch `QC_2.smk` for metatranscriptomics, just change `--configfile /mypath/tutorial/metaT/QC_2.yaml`.

After the second quality control (`QC_2.smk`), the configuration file [`assmebly.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/assmebly.yaml) will be ONLY generated in the `/mypath/tutorial/metaG` directory. 

### STEP3: Assembly and binning preparation (ONLY FOR METAG)
This step assembles the reads into contigs and prepares them for the next step, which is generating Metagenomic Assembled Genomes (MAGs). This step is only required in the _genome-based assembly-dependent_ mode.

**Remember:**

> The `assmebly.yaml` file **is used by two different snakemake scripts** (`assembly.smk` and `binning_preparation.smk`). 

In `assmebly.yaml` there are different fields to set up, (have a look [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/assemblies.yaml)), including:

 - **MetaSPADEs** for individual assembly of short-reads or hybrid reads
 - **MEGAHIT** for the co-assembly
 - **MetaFlye** for the individual assembly of long-reads
 
 Also, **BWA** and **SAMTOOLS** parameters to map back the reads on the assemblies (performed by `binning_preparation.smk`)

The complete `assmebly.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaG/assmebly.yaml)

You can launch `assembly.smk` using:

    snakemake --snakefile /mypath/MIntO/smk/assembly.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --use-singularity --restart-times 2 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/tutorial/metaG/assembly.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env 

And once it is finished without errors, launch `binning_preparation.smk`:

    snakemake --snakefile /mypath/MIntO/smk/binning_preparation.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --use-singularity --restart-times 2 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/tutorial/metaG/assembly.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env

Once `binning_preparation.smk` is finished, the configuration file [`mags_generation.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/mags_generation.yaml) will be available at `/mypath/tutorial/metaG`.

### STEP4: Retrieving MAGs (ONLY FOR METAG)
This step generates MAGs using `VAMB`. The MAGs will be checked by quality with `CheckM` and clustered together with `CoverM` in order to obtain a subset of representative genomes of the community. 

In the config file [`mags_generation.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/mags_generation.yaml) the user can also choose if performing:

 - **Annotation of the genomes**  with  `Prokka` 
 - **Taxonomy annotation** with `PhyloPhlAn`

**Note:**
> The following steps require `Prokka` output 
> In the configuration file `mags_generation.yaml` the parameter `RUN_PROKKA` should be set to `yes`

The complete `mags_generation.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaG/mags_generation.yaml), where `Prokka` and `PhyloPhlAn` are run.

    snakemake --snakefile /mypath/MIntO/smk/mags_generation.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/tutorial/metaG/mags_generation.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env


### STEP5: Annotation of genes and mapping
The configuration file [mapping.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/mapping.yaml) will be generated once running `QC_2.smk`, because the reads can be mapped to reference genomes or a gene catalog without retrieving the MAGs. 
This configuration file can be found in both `/mypath/tutorial/metaG` and `/mypath/tutorial/metaT` directories, which is used by `gene_annotation.smk` and `gene_abundace.smk`. 

The `gene_annotation.smk` script can be launched if genomes are used as reference (ONLY in _genome-based_ mode). In fact, this step is useful to annotate the genes from the genomes (the retrieved MAGs or the reference genomes) using different databases: eggNOG, KEGG and dbCAN. 

If you are using a set of reference genomes, the user should provide genomes as FASTA files `.fna`, genome features as GFF files `.gff`, and amino acid sequences of protein-coding genes as FASTA files `.faa`. Also, the reference genomes should be organise with a structure identical to the one that `MIntO` generates when running `mags_generation.yaml`. 

For example, the files distribution for two reference genomes downloaded in `mypath/genomes_database`:

    genomes_database
        genome1
            genome1.fna genome1.faa genome1.gff
        genome2
            genome2.fna genome2.faa genome2.gff

The `mapping.yaml` when running the _genome-based assembly-free_ mode will look like this: 
     
    # Map reads to reference
    map_reference: reference_genome
    PATH_reference: mypath/genomes_database
    NAME_reference:

In this tutorial, we are running _genome-based assembly-dependent_ mode, using the retrieved MAGs from the metagenomes:

    # Map reads to reference
    map_reference: MAG
    PATH_reference: 
    NAME_reference:

In addition, the user can choose which databases use for the annotation: `eggNOG`, `KEGG` and/or `dbCAN`. The complete `mapping.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaG/mapping.yaml), where `dbCAN` and `eggNOG` annotations are run.

`gene_annotation.smk` can be launched as:

    snakemake --snakefile /mypath/MIntO/smk/gene_annotation.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/tutorial/metaG/mapping.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env


When running `gene_annotation.smk`, a new directory will be generated called `/mypath/tutorial/DB` (database), which includes the result of gene annotation using the different databases (`eggNOG`, `KEGG` and/or `dbCAN`).

`gene_abundance.smk` uses `gene_annotation.smk` outputs to map the reads on the annotated genes (`/mypath/tutorial/DB`) and calculates the gene (`omics: metaG`) and transcript (`omics: metaT`) abundances.

`gene_abundance.smk` should be launched two times, one with `metaG` and `metaT` and it can be launched like this:

    snakemake --snakefile /mypath/MIntO/smk/gene_abundance.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/tutorial/metaG/mapping.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env

   **Note:**
To launch `gene_abundance.smk` for [metatranscriptomics](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/metaT/mapping.yaml), just change `--configfile /mypath/tutorial/metaT/mapping.yaml`.

When running the _gene-catalog based assembly-free_ mode will look like this (i.e. using IGC): 
     
    # Map reads to reference
    map_reference: reference
    PATH_reference: mypath/IGC_database
    NAME_reference: IGC.faa.gz

Once `gene_abundance.smk` has finished, the configuration file [`data_integration.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/data_integration.yaml) will be available at `/mypath/tutorial/`.

### STEP6: Data integration
Finally, we arrived to the last part of MIntO... the most important! Where the data from `metaG` and `metaT` are integrated together.

The `data_integration.yaml` is generated at `/mypath/tutorial/`. You can see how it looks like [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/data_integration.yaml).

The complete `data_integration.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_config/data_integration.yaml)

You can run `data_integration.smk` like this:
    snakemake --snakefile /mypath/MIntO/smk/data_integration.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/tutorial/data_integration.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env

### STEP7: Visualization and outputs
All the relevant outputs for the user will be generated  in the folder `/mypath/tutorial/outputs`:

 - [assembly-free](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_plots/motus_rel.Top15genera.png) and assembly-based taxonomic profiles 
 - gene profiles, including the gene IDs (generated by Prokka when selecting assembly-dependent mode or sequence IDs when choosing assembly-free mode) and normalised gene abundance, transcript or [expression](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_plots/GE.PCoA-bray.png)
 - function profiles per database, including the function IDs, function description and function abundance, transcript or [expression](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_plots/FE.dbCAN.enzclass.PCoA-bray.png) normalized counts. For an easier downstream analysis of these data, phyloseq objects are generated for the taxonomic, gene and function profiles.

Inside the folder there are also plots useful to have a preliminary idea of the community analysed and to help the user for downstream analysis:

- [Relative abundance of the top 15 genera from the assembly-free taxonomic profile](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_plots/motus_rel.Top15genera.png) 
- PCoA plots using the taxonomy
- [PCoA using gene profiles](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_plots/GE.PCoA-bray.png) 
- [PCoA using function profiles](https://github.com/arumugamlab/MIntO/blob/main/tutorial/tutorial_plots/FE.dbCAN.enzclass.PCoA-bray.png) from the different databases  
- Summary of genes and features per function database that are expressed in the data.