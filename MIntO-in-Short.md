# MIntO in short
MIntO (Microbiome Integrated Meta-Omics) is a highly versatile pipeline that use `conda` environments and `snakemake` to run several tools and scripts. 


## Understanding MIntO workflow
You can see MIntO as a pipeline that is built along the way: 
> only when a step is finished without errors, the user can launch the next step and will find the config file

At the end of each step in fact, in the `working_dir/omics`  (that the user specified at the beginning) a new configuration file (`yaml`)  file will appear. 
The configuration file should be completed by the user with the correct parameters and required paths and then launched using `snakemake`. 

The configuration files are found in the `omics` that you are working on. 
Only the last configuration file, for the data integration `data_integration.yaml` will be put in the `working_dir` folder, since it uses both metagenomics and metatranscriptomics outputs from the previous runs. 

---
**PRECIOUS TIP:**
Having separate `yaml` files for running `snakemake` is useful, if, for example,  the user has already done the quality control, they can just start from the `assembly` or `mapping` . 
**So depending on what the user wants to do, MIntO can be used in different ways!** 



## An example without real data 

> We are writing this part before having a tutorial :)

You are all set up and MIntO is working in your computer (so you have already been here: installation&dependencies ;) ). 
And MIntO, for example,  has been downloaded here: `/mypath/MIntO`

You have downloaded 3 metagenomes from a sloth intestine, for simplicity `metagenome1` , `metagenome2` `metagenome3`:

    /mypath/metagenome/metagenome1/metagenome1.1.fastq.gz
    /mypath/metagenome/metagenome1/metagenome1.2.fastq.gz
    /mypath/metagenome/metagenome2/metagenome2.1.fastq.gz
    /mypath/metagenome/metagenome2/metagenome2.2.fastq.gz
    /mypath/metagenome/metagenome3/metagenome3.1.fastq.gz
    /mypath/metagenome/metagenome3/metagenome3.2.fastq.gz
   
   And their respective metatranscriptomes:
   
    /mypath/metatranscriptome/metatranscriptome1/metatranscriptome1.1.fastq.gz
    /mypath/metatranscriptome/metatranscriptome1/metatranscriptome1.2.fastq.gz
    /mypath/metatranscriptome/metatranscriptome2/metatranscriptome2.1.fastq.gz
    /mypath/metatranscriptome/metatranscriptome2/metatranscriptome2.2.fastq.gz
    /mypath/metatranscriptome/metatranscriptome3/metatranscriptome3.1.fastq.gz
    /mypath/metatranscriptome/metatranscriptome3/metatranscriptome3.2.fastq.gz
   
   **To Remember:**

> MIntO uses the `.` as separator in the reads! So be careful about your reads in input :) 

The organisation of the folder for the reads should be:

    metagenomes
	    metagenome1
		    metagenome1.1.fastq.gz metagenome1.2.fastq.gz
	    metagenome2
		    metagenome2.1.fastq.gz metagenome2.2.fastq.gz
		metagenome3
			metagenome3.1.fastq.gz metagenome3.2.fastq.gz
		

You want to run MIntO  with MAGs coming from these metagenomes. Let's go! 


### STEP1: Launching  QC1
QC1 stands for Quality Control 1,  here the reads are trimmed by their quality! 
Read more about this step  and the parameters here!

We have to change the file `/mypath/MIntO/data/QC1.yaml` with our data. 
We will take a look about the `# General parameters` and `ILLUMINA` section, please find out more about the other parameters here.

For the **metagenomes**:

    # General parameters
    PROJECT: sloth # a significant name for you
    working_dir: /mypath/sloth # where do you want to put MIntO outputs and folders
    omics: metaG # we are working with metaG
    local_dir: /mypath/local # this is useful if for example working on file is faster in a specific location, the analysis will be performed there and then moved to {working_dir}. If you have no idea about what I am talking about, local_dir can be indentical of working_dir :) 
    minto_dir: /mypath/MIntO # this is where you have installed MIntO
    raw_reads_dir: /mypath/metagenome # the folder where you collected all the subfolder with the reads
    [...]
    ILLUMINA:
    - metagenome1 # the folder with the reads for metagenome1 
    - metagenome2 # the folder with the reads for metagenome2 
    - memtagenome3 # the folder with the reads for metagenom3 (etc) 

   For the **metatranscriptomes**:

    # General parameters
    PROJECT: sloth # a significant name for you
    working_dir: /mypath/sloth # where do you want to put MIntO outputs and folders
    omics: metaT # we are working with metaT! 
    local_dir: /mypath/local # same explanation as before
    minto_dir: /mypath/MIntO # this is where you have installed MIntO 
    raw_reads_dir: /mypath/metatranscriptome # the folder where you collected all the subfolder with the reads [...]
    ILLUMINA: 
    - metatranscriptome1 # the folder with the reads for metagenome1 - 
    - metatranscriptome2 # the folder with the reads for metagenome2 
    - metatranscriptome3 # the folder with the reads for metagenom3 (etc)

The `smk`  for **metagenomics** can be then launched with:

    snakemake --snakefile /mypath/MIntO/smk/QC_1.smk  --configfile /mypath/MIntO/data/QC_1.yaml --use-singularity --use-conda --conda-prefix /mypath/tmp_conda --cluster "qsub -pe smp {threads} -l h_vmem={resources.mem}G -N {name} -cwd" --latency-wait 60 --jobs 25
  
  You can have a better look to how to launch MIntO with different cluster here. 
  In the example we used a cluster with `qsub`, but please take also a look to [snakemake  documentation](https://snakemake.readthedocs.io/en/stable/executing/cluster.html).

For **metatranscriptomics**, we just have to run the code with the configfile for metatranscriptomics :) 


### STEP2: Launching  QC2
This step will perform another quality check by read length and by deleting the host sequences.
For metaG it will perform also a taxonomic label while for metaT the ribosomal RNA will be depleted.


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