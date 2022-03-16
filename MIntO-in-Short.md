## Understanding MIntO workflow
MIntO (Microbiome Integrated Meta-Omics) is a highly versatile pipeline that uses `conda` environments, `singularity` containers and `snakemake` to run a combination of custom scripts and external softwares for the seven steps of the analysis: 

1. Quality control and pre-processing (QC_1.smk and QC_2.smk) 
2. Assembly-free taxonomy profiling (QC_2.smk)
3. Recovery of MAGs and taxonomic annotation (assembly.smk, binning_preparation.smk and mags_generation.smk) 
only run in _genome-based assembly-dependent_ mode
4. Gene prediction and functional annotation (gene_annotation.smk)
only run in _genome-based_ modes
5. Alignment and normalization (gene_abundance.smk)
a. _genome-based_ mode: recovered MAG or publicly available genomes
b. _gene-based_ mode: gene catalog
6. Integration: Gene and functional profiling (integration.smk)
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

You are all set up and MIntO has been installed in your computer at `/mypath/MIntO` (you have already read installation&dependencies ;) ). 

> For this tutorial, we are going to use a subset of 10 gut microbiome samples, matching Illumina metagenomic and metatranscriptomic data, to illustrate the use of MIntO. 

We benchmarked MIntO using a 64-bit Linux system with 2x AMD EPYC 7742 64-Core processors and 2 TB of memory. When restricting snakemake to use XX of memory and 96 CPUs, the running time was as follows (5 hours in total):

- QC_1.smk - 2 minutes
- QC_2.smk - 20 minutes
- assembly.smk - 30 minutes
- binning_preparation.smk - 7 minutes
- mags_generation.smk - 180 minutes
- gene_annotation.smk - 15 minutes
- gene_abundance.smk - 7 minutes
- integration.smk - 4 minutes

The subset of 10 metagenomes from the ​​Inflammatory Bowel Disease Multi’omics Database (IBDMDB) correspond to two participants with Crohn’s disease, (`CD1` and `CD2`). 
   The samples for participant `CD1` are: CD136, CD138, CD140, CD142, CD146.
    /mypath/metagenome/CD136/CD136.1.fq.gz
    /mypath/metagenome/CD136/CD136.2.fq.gz
    /mypath/metagenome/CD138/CD138.1.fq.gz
    /mypath/metagenome/CD138/CD138.2.fq.gz
    /mypath/metagenome/CD140/CD140.1.fq.gz
    /mypath/metagenome/CD140/CD140.2.fq.gz
    /mypath/metagenome/CD142/CD142.1.fq.gz
    /mypath/metagenome/CD142/CD142.2.fq.gz
    /mypath/metagenome/CD146/CD146.1.fq.gz
    /mypath/metagenome/CD146/CD146.2.fq.gz
 
   The samples for participant `CD2` are: CD237, CD238, CD240, CD242 and CD244.
    /mypath/metagenome/CD237/CD237.1.fq.gz
    /mypath/metagenome/CD237/CD237.2.fq.gz
    /mypath/metagenome/CD238/CD238.1.fq.gz
    /mypath/metagenome/CD238/CD238.2.fq.gz
    /mypath/metagenome/CD240/CD240.1.fq.gz
    /mypath/metagenome/CD240/CD240.2.fq.gz
    /mypath/metagenome/CD242/CD242.1.fq.gz
    /mypath/metagenome/CD242/CD242.2.fq.gz
    /mypath/metagenome/CD244/CD244.1.fq.gz
    /mypath/metagenome/CD244/CD244.2.fq.gz
   
   And their respective metatranscriptomes for both participants:

    /mypath/metatranscriptome/CD136/CD136.1.fq.gz
    /mypath/metatranscriptome/CD136/CD136.2.fq.gz
    /mypath/metatranscriptome/CD138/CD138.1.fq.gz
    /mypath/metatranscriptome/CD138/CD138.2.fq.gz
    /mypath/metatranscriptome/CD140/CD140.1.fq.gz
    /mypath/metatranscriptome/CD140/CD140.2.fq.gz
    /mypath/metatranscriptome/CD142/CD142.1.fq.gz
    /mypath/metatranscriptome/CD142/CD142.2.fq.gz
    /mypath/metatranscriptome/CD146/CD146.1.fq.gz
    /mypath/metatranscriptome/CD146/CD146.2.fq.gz

    /mypath/metatranscriptome/CD237/CD237.1.fq.gz
    /mypath/metatranscriptome/CD237/CD237.2.fq.gz
    /mypath/metatranscriptome/CD238/CD238.1.fq.gz
    /mypath/metatranscriptome/CD238/CD238.2.fq.gz
    /mypath/metatranscriptome/CD240/CD240.1.fq.gz
    /mypath/metatranscriptome/CD240/CD240.2.fq.gz
    /mypath/metatranscriptome/CD242/CD242.1.fq.gz
    /mypath/metatranscriptome/CD242/CD242.2.fq.gz
    /mypath/metatranscriptome/CD244/CD244.1.fq.gz
    /mypath/metatranscriptome/CD244/CD244.2.fq.gz
   
   **To Remember:**

> MIntO expects each pair of reads should be grouped per sample ID in a separate directory with the corresponding sample ID name.
> MIntO expects FASTQ input files gzipped compressed with the extentions `.1.fq.gz` and `.2.fq.gz` for the forward and reverse reads, respectively!
> MIntO expects the same sample ID in metaG and metaT reads to match the data and generate the gene and function expression profiles.

You want to run MIntO with MAGs coming from these metagenomes. Let's go! 


### STEP1: QC_1
QC_1 stands for Quality Control 1, to first remove sequencing adapters and low quality bases! 

`QC_1.smk` requires the configuration file `QC_1.yaml` which has to be filled out by the user. You can find this configuration file at `/mypath/MIntO/data/QC1.yaml` and the ones used to run this tutorial here! 

We will take a look into the `# General settings` and `ILLUMINA` sections, please find out more about other parameters included in `QC_1.yaml` here.

`# General settings` for the **metagenomes**:

    ######################
    # General settings
    ######################
    PROJECT: MIntO_tutorial # a significant name for you
    working_dir: /mypath/tutorial # path where MIntO will generate the outputs and folders
    omics: metaG # we are working with metaG
    local_dir: /mypath/local # this is useful if for example working on file is faster in a specific location, the analysis will be performed there and then moved to {working_dir}. If you have no idea about what I am talking about, local_dir can be a temporal directory :) 
    minto_dir: /mypath/MIntO # path where you have installed MIntO
    raw_reads_dir: /mypath/metagenome # location of the raw reads for the metagenomes 
   
`# General settings` for the **metatranscriptomes**:

    ######################
    # General settings
    ######################
    PROJECT: MIntO_tutorial # a significant name for you
    working_dir: /mypath/tutorial # path where MIntO will generate the outputs and folders
    omics: metaT # we are working with metaT! 
    local_dir: /mypath/local
    minto_dir: /mypath/MIntO # path where you have installed MIntO 
    raw_reads_dir: /mypath/metatranscriptome # location of the raw reads for the metatranscriptomes 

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

Once the configurations file have been filled out, `QC_1.smk` can be then launched for **metagenomics** with:

    snakemake --snakefile /mypath/MIntO/smk/QC_1.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A --partition=urgent" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 10 --configfile /mypath/MIntO_tutorial/configuration/QC_1_metaG.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env 

For **metatranscriptomics**, the `QC_1.smk`can be then launched with the configfile for metatranscriptomics:

    snakemake --snakefile /mypath/MIntO/smk/QC_1.smk --quiet --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A --partition=urgent" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 10 --configfile /mypath/MIntO_tutorial/configuration/QC_1_metaT.yaml --conda-prefix /mypath/MIntO_tutorial/tmp_env
  
  You can have a better look to how to launch MIntO with different cluster here. 
  In the example we used a cluster with `sbatch`, but please take also a look to [snakemake  documentation](https://snakemake.readthedocs.io/en/stable/executing/cluster.html).

> You can add -np to the snakemake command line for a dry run

### STEP2: Launching  QC_2
The second part of the quality control is to remove reads that are too short and delete host-derived sequences.
Additionally, when `omics` is metaG, it will perform a taxonomic profiling. However, when `omics` is metaT, ribosomal RNA sequences will be depleted.


When QC1 ends with not error, you will see appearing in `/mypath/sloth/metaG` (or `/mypath/sloth/metaT` ) a new config file, `QC_2.yaml` (to see how it looks like have a look [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/QC_2.yaml)) . 

Here you have to just to complete the files with the threads and parameters you want for `trimmomatic` , `BWA` and which program you would like to do the taxonomic profiling (`MetaPhlan` or `mOTUs` ) if  you are using metaG. 
You also have to specify the host genome path and the ribosomal RNA database.

These parameters are specific for this step, you do not have to change anything else, in fact most of parameters are coming from `QC_1.yaml`

    snakemake --snakefile /mypath/MIntO/smk/QC_2.smk --configfile /mypath/sloth/metaG/QC_2.yaml  --cluster "qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd" --latency-wait 30 --jobs  --use-conda --conda-prefix /tmp
   
   **Note:**
Here the `configfile` is in the `working_dir` and not anymore in `MIntO` folder :) 
Of course, to launch this step for metatranscriptomics, just change `--configfile /mypath/sloth/metaT/QC_2.yaml`.

The `QC_2.yaml` file for MetaT can be slightly different from the one in MetaG, since you can remove the ribosomal RNA there. 

### STEP3: Assembly and binning preparation (ONLY FOR METAG)
After the second quality control, in the `metaG` folder you will see appearing `assemblies.yaml` . 
This is config file permits to perform the assemblies of the reads in contigs and to prepare them for the next step, which is generating Metagenomic Assembled Genomes (MAGs), of course only if you want :)

**Remember:**

> The `assmeblies.yaml` **is used by two different snakemake files** (`assembly.smk` and `binning_preparation.smk`),  so at the end of this step you will not see appearing another config file, you just have to run the same config with the next `.smk` file! 

In `assemblies.yaml` there are different parameters you can set (have a look [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/assemblies.yaml)). Since there you have to decide how to run:

 - **MetaSPADEs** for individual assembly of short-reads or hybrid reads
 - **MEGAHIT** for the co-assembly
 - **MetaFlye** for the individual assembly of long-reads
 
 And also the **BWA** and **SAMTOOLS** parameters to map back the reads on the assemblies (this is the step done by `binning_preparation.smk`)

You can launch `assembly.smk` with:

    snakemake --snakefile /mypath/MIntO/smk/assembly.smk --configfile /mypath/sloth/metaG/assemblies.yaml  --cluster "qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd" --latency-wait 30 --jobs --use-conda --conda-prefix /tmp --use-singularity --keep-going --restart-times 1

And once it is finished without errors, launch `binning_preparation.smk`:

    snakemake --snakefile /mypath/MIntO/smk/binning_preparation.smk  --configfile /mypath/sloth/metaG/assemblies.yaml --cluster "qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd" --latency-wait 30 --jobs  --use-conda --conda-prefix /tmp --use-singularity --keep-going --restart-times 1


### STEP4: Retrieving MAGs (ONLY FOR METAG)

Once `binning_preparation.smk` is finished, the new config file `mags_generation.yaml` will be available at `/mypah/sloth/metaG`.

This step generated MAGs using `Vamb` . The MAGs will be then quality checked with `CheckM`  and clustered together with `CoverM`  in order to obtain a subset of genomes representative of the community. 

In the config file `mags_generation.yaml` the user can also choose if performing:

 - **Annotation of the genomes**  with  `Prokka` 
 - **Taxonomy annotation** with `PhyloPhlAn`

**Note:**
> If you want to do the data integration with the MAGs you retrieved from MIntO, you must run the annotation of these genomes :) 
> So in the configuration file [mags_generation.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/mag_generation.yaml) the parameter `RUN_PROKKA` should be set to `yes`

    snakemake --snakefile /mypath/MIntO/smk/mags_generation.smk -configfile /mypath/sloth/metaG/mags_generation.yaml  --cluster "qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd" --latency-wait 30 --jobs - --use-conda --conda-prefix /tmp


### STEP5: Annotation of genes and mapping
The file [mapping.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/mapping.yaml) will be generated once `QC_2.smk` finished without problem, since you can also choose to map your reference genomes or a gene catalog without generating any specific MAGs from the pipeline. 
This file can be found in both metaT and metaG folder, 
   
It is used by `gene_annotation.smk` and `gene_abundace.smk`. 

You have to run `gene_annotation.smk` only if you are using MIntO with genomes (`genome-based modes`). In fact this snakemake file is useful to annotate the genes from the genomes (the retrieved MAGs or the reference given) using different database. 

If you are using a set of genomes of your choice, it will be better to annotate them with `Prokka` or being able to have for them the `.fna` (the actual nucleotide sequence of the genome), `.faa` (the amino acid sequences of protein-coding genes) and the `.gff` (the genome features).
Also, they should be organise with a structure identical to the one that `MIntO` generates when run `mags_generation.yaml`. 

For example, if you have downloaded two genomes in a folder called `mypath/genomes_database`

    genomes_database
	    genome1
		    genome1.fna genome1.faa [possible others files .gff, .fnn, etc]
		genome2
			genome.fna genome2.faa [possible others files .gff, .fnn, etc]


In the `mapping.yaml` with the MAGs generated by MIntO, we will have:

    # Map reads to reference
    map_reference: MAG
    PATH_reference: 
 
 If, indeed, we decide to  use the reference genomes, 
     
    # Map reads to reference
    map_reference: reference
    PATH_reference: mypath/genomes_database

`gene_annotation.smk` can be launched as

    snakemake --snakefile /mypath/MIntO/smk/gene_annotation.smk --quiet --cluster “qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd” --latency-wait 30 --jobs --configfile mypath/sloth/metaG/mapping.yaml --use-conda --conda-prefix /tmp
    
Once `gene_annotation.smk` finished, you will find a new folder called `DB` (database) in `/mypath/sloth`, this folder contains the result of gene annotation using the different databases (kofam, eggnog and kegg) that will be used by  `gene_abundace.smk` launched with `metaT` and `metaG` data (in fact the genes are always the same!) 

`gene_abundance.smk` use `gene_annotation.smk` outputs to map the reads on the genes and calculate their abundance in the metagenomes (and in the metatranscriptomes when launched with `omics: metaT` ).   
So `gene_abundance.smk` should be launched two times, one with `metaG` and `metaT` and it  can be launched like this:

    snakemake --snakefile /mypath/MIntO/smk/gene_abundance.smk --quiet --cluster "qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd" --latency-wait 30 --jobs <int> --configfile mypath/sloth/metaG/mapping.yaml --use-conda --conda-prefix /tmp


### STEP6: Data integration
Finally, we arrived to the last part of MIntO... the most important! Where the data from `metaT` and `metaG` are integrated together.

The `data_integration.yaml` file will appear once `gene_abundance.smk` ended. You can see how it looks like [here](https://github.com/arumugamlab/MIntO/blob/main/configuration/data_integration.yaml).

You can run it like this:

    snakemake --snakefile /mypath/MIntO/smk/integration.smk --quiet --cluster "qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd" --latency-wait 30 --jobs <int> --configfile mypath/sloth/data_integration.yaml --use-conda --conda-prefix tmp


### Outputs
All the relevant outputs for the user will be generated  in the folder `mypath/sloth/outputs` :

 - assembly-free and assembly-based taxonomic profiles 
 - gene profiles, including the gene IDs (generated by Prokka when selecting assembly-dependent mode or sequence IDs when choosing assembly-free mode) and normalised gene abundance, transcript or expression
 - function profiles per database, including the function IDs, function description and function abundance, transcript or expression normalized counts. For an easier downstream analysis of these data, phyloseq objects are generated for the taxonomic, gene and function profiles.

Inside the folder there are also plots useful to have a preliminary idea of the community analysed and to help the user for downstream analysis:

- Relative abundance of the top 15 genera from the assembly-free taxonomic profile 
- PCoA plots using the taxonomy
- PCoA using gene profiles 
- PCoA using function profiles from the different databases
- Summary of genes and features per function database that are expressed in the data.