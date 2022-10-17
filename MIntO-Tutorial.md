## Before starting 
> MIntO has been installed and the pipeline dependencies have been downloaded at `/mypath/MIntO` (take a look at [installation&dependencies](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies)). 

For this tutorial, we are going to use a subset of 10 gut microbiome samples, matching Illumina metagenomic (**metaG**) and metatranscriptomic (**metaT**) data, to illustrate the use of MIntO. 
- **metaG** samples are composed of 7.7 million of inserts (between 628,436 and 834,494 inserts).
- **metaT** samples are composed of 11.5 million of inserts (between 466,724 and 1,602,400 inserts).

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

The subset of 10 **metaG** from the ​​Inflammatory Bowel Disease Multi’omics Database (IBDMDB) corresponds to two participants with Crohn’s disease, (`CD1` and `CD2`). 

Samples from `CD1`: CD136, CD138, CD140, CD142, CD146.

    /mypath/IBD_tutorial_raw/metaG/CD136/CD136.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD136/CD136.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD138/CD138.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD138/CD138.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD140/CD140.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD140/CD140.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD142/CD142.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD142/CD142.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD146/CD146.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD146/CD146.2.fq.gz
 
   Samples from `CD2`: CD237, CD238, CD240, CD242 and CD244.

    /mypath/IBD_tutorial_raw/metaG/CD237/CD237.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD237/CD237.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD238/CD238.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD238/CD238.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD240/CD240.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD240/CD240.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD242/CD242.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD242/CD242.2.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD244/CD244.1.fq.gz
    /mypath/IBD_tutorial_raw/metaG/CD244/CD244.2.fq.gz
   
   And their respective **metaT** for both participants:

    /mypath/IBD_tutorial_raw/metaT/CD136/CD136.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD136/CD136.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD138/CD138.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD138/CD138.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD140/CD140.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD140/CD140.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD142/CD142.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD142/CD142.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD146/CD146.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD146/CD146.2.fq.gz
 
    /mypath/IBD_tutorial_raw/metaT/CD237/CD237.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD237/CD237.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD238/CD238.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD238/CD238.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD240/CD240.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD240/CD240.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD242/CD242.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD242/CD242.2.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD244/CD244.1.fq.gz
    /mypath/IBD_tutorial_raw/metaT/CD244/CD244.2.fq.gz
   
   **To Remember:**
> MIntO expects FASTQ input files gzipped compressed with the extentions `.1.fq.gz` and `.2.fq.gz` for the forward and reverse reads, respectively!

> MIntO expects each pair of reads (`.1.fq.gz` and `.2.fq.gz`) to be grouped per sample ID in a separate directory with the corresponding sample ID name.

> MIntO expects the same sample ID in metaG and metaT reads to match the data and generate the gene and function expression profiles.

This samples have been filtered from the original ones and only include reads matching to 5 genomes:
* _Faecalibacterium prausnitzii_
* _Parabacteroides distasonis_
* _Bacteroides fragilis_
* _Ruminococcus bromii_
* _Bacteroides_uniformis_ 

Here, we are going to retrieve these MAGs from **metaG** using the _genome-based assembly-dependent_ mode. Let's go! 


## STEP1: Quality Control - Part 1
QC_1 stands for Quality Control 1, to first remove sequencing adapters and low quality bases! 

`QC_1.smk` requires the configuration file `QC_1.yaml` which has to be filled out by the user. You can find this configuration file at `/mypath/MIntO/configuration/QC_1.yaml` and the one used to run this tutorial [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/QC_1.yaml)! 

We will take a look into the `# General settings` and `# ILLUMINA` sections, please find out more about other parameters included in `QC_1.yaml` [here](https://github.com/arumugamlab/MIntO/wiki/README-file#parameters-used-in-qc_1smk-should-be-included-in-qc_1yaml).

`# General settings` for **metaG**:

    ######################
    # General settings
    ######################
    PROJECT: IBD_tutorial   # a significant name for you
    working_dir: /mypath/IBD_tutorial_output   # path where MIntO will generate the outputs and folders
    omics: metaG # we are working with metaG samples!
    local_dir: /mypath/tmp/IBD_tutorial_metaG   # Local directory on the server (where writing files is faster). The analysis will be performed there and then moved to {working_dir}. If you have no idea about what I am talking about, local_dir can be a temporal directory :) 
    minto_dir: /mypath/MIntO # path where you have installed MIntO
    METADATA: /mypath/MIntO/tutorial/metadata/tutorial_metadata.txt
    raw_reads_dir: /mypath/IBD_tutorial_raw/metaG   # location of the metaG raw reads

`# General settings` for **metaT**:

    ######################
    # General settings
    ######################
    PROJECT: IBD_tutorial
    working_dir: /mypath/IBD_tutorial_output   # Same path than the one for metaG
    omics: metaT # we are working with metaT samples! 
    local_dir: /mypath/tmp/IBD_tutorial_metaT   # This local directory is different than the one for metaG
    minto_dir: /mypath/MIntO # path where you have installed MIntO
    METADATA: /mypath/MIntO/tutorial/metadata/tutorial_metadata.txt
    raw_reads_dir: /mypath/IBD_tutorial_raw/metaT   # location of the meetaT raw reads 

> REMEMBER! Replace `/mypath/` with your path!

`#ILLUMINA` for **metaG** and **metaT**:
    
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

Once the configuration file [QC_1.yaml](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/QC_1.yaml) has been filled out, `QC_1.smk` can be launched for **metaG**:

    snakemake --snakefile /mypath/MIntO/smk/QC_1.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/MIntO/tutorial/configuration/metaG/QC_1.yaml --conda-prefix /mypath/MIntO/tmp_env 

For **metaT**, the `QC_1.smk` can be launched with the configuration file pointing to [metaT](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaT/QC_1.yaml):

    snakemake --snakefile /mypath/MIntO/smk/QC_1.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/MIntO/tutorial/configuration/metaT/QC_1.yaml --conda-prefix /mypath/MIntO/tmp_env
  
  In the example, we used slurm (`sbatch`) to launch MIntO from the cluster. You can have a better look on how to launch MIntO with different clusters in the [snakemake  documentation](https://snakemake.readthedocs.io/en/stable/executing/cluster.html).

> You can add `-np` to the snakemake command line for a **dry run**.

Once `QC_1.smk` finishes to run, MIntO generates the directory `/mypath/IBD_tutorial_output/metaG` (or `/mypath/IBD_tutorial_output/metaT`) and `QC_2.yaml` configuration file (partially filled out) to run the next step for each `omics`. [Here](https://github.com/arumugamlab/MIntO/blob/main/configuration/QC_2.yaml) you can see how `QC_2.yaml` file looks like. 

## STEP2: Quality Control - Part 2
The second part of the quality control is to remove reads that are too short and delete host-derived sequences.
> The samples from this tutorial come from human fecal metagenomes already filtered by host-derived sequences. Thus, there is no need to index  the entire human genome (build hg38) and map the reads to it. For a fast test on how this step works, we will map the reads to a [subset of the human genome](https://github.com/arumugamlab/MIntO/blob/main/tutorial/build_hg18_subset.fna) (/mypath/MIntO/tutorial/build_hg18_subset.fna).

Additionally, when **omics: metaG**, a _taxonomic profiling_ will be performed. However, when **omics: metaT**, _ribosomal RNA sequences_ will be depleted from the metaT reads.

Before running `QC_2.smk`, the user has to finish to fill out the `QC_2.yaml` file with the threads and parameters required to run `Trimmomatic` , `BWA` and specify the path to the host genome FASTA file (here we will use /mypath/MIntO/tutorial/build_hg18_subset.fna).

When **omics: metaG**, the user has to select the [taxonomic profiling](https://github.com/arumugamlab/MIntO/wiki/README-file-original#assembly-free-taxonomy-profiling-when---metag-in-working_dirmetagqc_2yaml) tool (`MetaPhlan` or `mOTUs2`). In this tutorial, the high-filtered reads are profiled by `mOTUs2` (**motus_rel**, relative abundance). Take a look at the complete `QC_2.yaml` file [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/QC_2.yaml).

Once the configuration file has been filled out for **metaG**, `QC_2.smk` can be launched: 

    snakemake --snakefile /mypath/MIntO/smk/QC_2.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/IBD_tutorial_output/metaG/QC_2.yaml --conda-prefix /mypath/MIntO/tmp_env 
   
When `omics: metaT`, the user has to specify the path to the ribosomal RNA database. 
> If the ribosomal RNA database has been downloaded using [`dependencies.smk`](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies), the database will be located at `/mypath/MIntO/data/rRNA_databases` and the databse index at `/mypath/MIntO/data/rRNA_databases/idx`. 
Take a look at the complete `QC_2.yaml` file [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaT/QC_2.yaml).
 
   **Note:**
Here, `QC_2.yaml` files are generated at `working_dir/omics` (/mypath/IBD_tutorial_output/metaG or /mypath/IBD_tutorial_output/metaT)
To launch `QC_2.smk` for metatranscriptomics, just change `--configfile /mypath/IBD_tutorial_output/metaT/QC_2.yaml`.

After the second quality control (`QC_2.smk`), the configuration file [`assmebly.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/assembly.yaml) will be ONLY generated in the `/mypath/IBD_tutorial_output/metaG` directory. 

## STEP3: Assembly and binning preparation (ONLY FOR METAG)
This step assembles `metaG` reads into contigs and prepares them for the next step, which is the recovery of Metagenomic Assembled Genomes (MAGs). This step is only required in the _genome-based assembly-dependent_ mode.

**Note:**

> The `assmebly.yaml` file **is used by two different snakemake scripts** (`assembly.smk` and `binning_preparation.smk`). 

In `assmebly.yaml` there are different fields to set up, (have a look [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/assembly.yaml)), including:

 - **MetaSPADEs** for the individual assembly of short-reads or hybrid reads
 - **MEGAHIT** for the co-assembly
 - **MetaFlye** for the individual assembly of long-reads
 
> Here, only the first two steps will be run because there are only short-reads. **MEGAHIT** is used to run the co-assembly of all reads (**Full*) and the co-assembly per participant (**CD1* and **CD2*).

 Also, **BWA** and **SAMTOOLS** parameters have to be set up to map back the reads to the assemblies (performed by `binning_preparation.smk`)

The complete `assmebly.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/assembly.yaml). You can launch `assembly.smk` using:

    snakemake --snakefile /mypath/MIntO/smk/assembly.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --use-singularity --restart-times 2 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/IBD_tutorial_output/metaG/assembly.yaml --conda-prefix /mypath/MIntO/tmp_env 

And once it has finished, launch `binning_preparation.smk`:

    snakemake --snakefile /mypath/MIntO/smk/binning_preparation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --use-singularity --restart-times 2 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/IBD_tutorial_output/metaG/assembly.yaml --conda-prefix /mypath/MIntO/tmp_env

When `binning_preparation.smk` has finished to run, the configuration file [`mags_generation.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/mags_generation.yaml) will be available at `/mypath/IBD_tutorial_output/metaG`.

### STEP4: Retrieving MAGs (ONLY FOR METAG)
This step generates MAGs using `VAMB`. The MAGs will be checked by quality with `CheckM` and clustered together with `CoverM` in order to obtain a subset of representative genomes of the community. 

> Here, we will retrieve 5 different MAGs.

In the config file [`mags_generation.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/mags_generation.yaml) the user can choose to perform:

 - **Annotation of the genomes**  with  `Prokka` 
 - **Taxonomy annotation** with `PhyloPhlAn`

**Note:**
> The following steps in the pipeline to generate the gene and functiona profiles require `Prokka` output.
> Thus, in the configuration file `mags_generation.yaml`, the parameter `RUN_PROKKA` should be set to `yes`.

The complete `mags_generation.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/mags_generation.yaml), where `Prokka` and `PhyloPhlAn` are set to `yes`.

    snakemake --snakefile /mypath/MIntO/smk/mags_generation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/IBD_tutorial_output/metaG/mags_generation.yaml --conda-prefix /mypath/MIntO/tmp_env


## STEP5: Annotation of genes and mapping
The configuration file [mapping.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/mapping.yaml) will be generated after running `QC_2.smk`. STEP4 can be skipped if the reads are mapped to reference genomes or to a gene catalog (without retrieving the MAGs). 
This configuration file can be found in both `/mypath/IBD_tutorial_output/metaG` and `/mypath/IBD_tutorial_output/metaT` directories, which is used by `gene_annotation.smk` and `gene_abundace.smk`. 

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

    snakemake --snakefile /mypath/MIntO/smk/gene_annotation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/IBD_tutorial_output/metaG/mapping.yaml --conda-prefix /mypath/MIntO/tmp_env


When running `gene_annotation.smk`, a new directory will be generated called `/mypath/IBD_tutorial_output/DB` (database), which includes the result of gene annotation using the different databases (`eggNOG`, `KEGG` and/or `dbCAN`).

`gene_abundance.smk` uses `gene_annotation.smk` outputs to map the reads to the annotated genes (`/mypath/IBD_tutorial_output/DB`) and calculates the gene (`omics: metaG`) and transcript (`omics: metaT`) abundances.

`gene_abundance.smk` should be launched two times, one with each omics:

    snakemake --snakefile /mypath/MIntO/smk/gene_abundance.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/IBD_tutorial_output/metaG/mapping.yaml --conda-prefix /mypath/MIntO/tmp_env

   **Note:**
To launch `gene_abundance.smk` for **metaT**, just change `--configfile /mypath/IBD_tutorial_output/metaT/mapping.yaml`. Take a look at the complete `mapping.yaml` file for **metaT** [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaT/mapping.yaml)

When running the _gene-catalog based assembly-free_ mode (e.g. using the IGC), the `mapping.yaml` will look like this: 
     
    # Map reads to reference
    map_reference: reference
    PATH_reference: mypath/IGC_database
    NAME_reference: IGC.faa.gz

Once `gene_abundance.smk` has finished to run, the configuration file [`data_integration.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/data_integration.yaml) will be available at `/mypath/IBD_tutorial_output/`.

## STEP6: Data integration
Finally, we arrived to the last part of MIntO... the most important! Where the data from `metaG` and `metaT` are integrated together.

The [`data_integration.yaml`](https://github.com/arumugamlab/MIntO/blob/main/configuration/data_integration.yaml) is generated at `/mypath/IBD_tutorial_output/`.

The complete `data_integration.yaml` file for this tutorial is [here](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/data_integration.yaml).
> In `data_integration.yaml`, omics has to be metaG_metaT in the `# General parameters` in order to integrate metaG and metaT results! Read more about the required parameters [here](https://github.com/arumugamlab/MIntO/wiki/README-file#parameters-used-in-integrationsmk-should-be-included-in-data_integrationyaml).

You can run `data_integration.smk` like this:

    snakemake --snakefile /mypath/MIntO/smk/data_integration.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile /mypath/IBD_tutorial_output/data_integration.yaml --conda-prefix /mypath/MIntO/tmp_env

   **Note:**
This step has to be run once!

## STEP7: Visualisation and outputs
All the relevant outputs for the user will be generated in the folder `/mypath/IBD_tutorial_output/outputs`:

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
After running MIntO, remember to delete the local directories (`/mypath/tmp/IBD_tutorial_metaG`, `/mypath/tmp/IBD_tutorial_metaT` and `/mypath/tmp/IBD_tutorial_integration`)

