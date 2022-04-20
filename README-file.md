<h1 align="center"> MIntO </h1>
<h1 align="center"> A Modular and Scalable Pipeline for Microbiome Meta-omics Data Integration </h1>

MIntO (Microbiome Integrated Meta-Omics), a highly versatile pipeline that integrates metagenomic and metatranscriptomic data in a scalable way.
The distinctive feature of this pipeline is the computation of gene expression profile by taking into account the community turnover and gene expression variations as the underlying process that shapes the community transcript levels along the time and between conditions.
The integrated pipeline will be relevant to provide unique biochemical insights into the microbial ecology by linking functions to retrieved genomes and to examine gene expression variations. MIntO can be downloaded from https://github.com/arumugamlab/MIntO.


<p align="center"><img src="https://github.com/arumugamlab/MIntO/blob/main/images/MIntO_blu_Microbiome_integrated_meta_omics.png" height="200" /></p>

MIntO implementation and automation are achieved by Snakemake (Mölder et al. 2021):
- User-friendly framework 
- Facilitates the scalability of the pipeline by optimizing the number of parallel processes from a single-core workstations to compute clusters. 
- Docker and Conda environments to ensure version control of the different libraries 
- Modular design to enable the user to choose between three available modes based on the input data and the experiment design, including de novo assembly.

> In the three modes, the pipeline workflow includes quality control and preprocessing; assembly-free taxonomy profiling of high quality metagenomic reads by identifying phylogenetic markers; alignment and normalization; integration: gene and function profiling; and visualization and reporting. The gene prediction and functional annotation step is run using the recovered MAGs or publicly available genomes. 

## Requirements

> MIntO expects each pair of reads should be grouped per sample ID in a separate directory with the corresponding sample ID name.
> MIntO expects FASTQ input files gzipped compressed with the extentions `.1.fq.gz` and `.2.fq.gz` for the forward and reverse reads, respectively!
> MIntO expects the same sample ID in metaG and metaT reads to match the data and generate the gene and function expression profiles.
> [Here](https://github.com/arumugamlab/MIntO/wiki/MIntO-Tutorial#example) there is an example

MIntO requires a configuration file as an input which includes several parameters used in each step by the `.smk script`. Each configuration file is generated when running the previous `.smk script`, but they should be filled out by the user. Take a look into [QC_1.yaml](https://github.com/arumugamlab/MIntO/blob/main/configuration/QC_1.yaml) configuration file, which is required to run the first step with `QC_1.smk`. 

## Configuration files parameters

### General settings used in most of the steps:

| Parameters     |  Value  | Description                                                                                                                                                                               |
|-------------|---|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PROJECT     | _str_  | Name of the project.                                                                                                                                                                               |
| working_dir |  _path_ | Path where MIntO will generate the output directories and files.                                                                                                                    |
| omics       | _metaG_ or _metaT_ | Type of reads used as input. **metaG** for metagenomic reads. **metaT** for metatranscriptomic reads.                                                                                                  |
| local_dir   | _path_  | Local directory where temporary files are generated while Snakemake rules are run. These temporary files are deleted when the rule has finished.                                                    |
| minto_dir   | _path_  | Location where MIntO has been downloaded and installed.                                                                                                                                                          |
| METADATA    | _path/file_ or None | Plain text metadata file with the first 3 columns as: sample ID, conditions and sample alias. This file is used to generate the output plots. If no metadata is provided (METADATA: None), the sample IDs are used. |

### Parameters used in QC_1.smk should be included in QC_1.yaml

In the pre-processing of metaG and metaT data, the first step is the quality reads filtering. In order to keep as many sequences as possible, the raw reads are filtered first by sequencing adapters and low quality bases using **Trimmomatic**. The distribution of the cumulative reads per base position on all the trimmed by quality paired-read fastq files can be checked in:

`working_dir/output/1-trimmed/[metaG/metaT]._cumulative_read_lenght_cutoff.pdf`

| Parameters           |            Value                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|----------------------|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| raw_reads_dir        | _path_                       | Directory where the raw paired-reads are located. Each pair of reads should be grouped per sample ID in a separate directory with the corresponding sample ID name. FASTQ input files should be gzipped compressed with the _.1.fq.gz_ extension for forward reads and _.2.fq.gz_ extension for reverse reads.                                                                                                                                                                                                                                           |
| trimmomatic_adaptors | _adapters.fa_, _False_ or _Skip_ | **adapters.fa**, sequence adapters file path to be used by **Trimmomatic**. **False**, if there is no sequence adapters file, a custom script retrieves the adapters by selecting the most abundant index in the first 10,000 headers of the raw fastq files. The user should provide two files: a fasta file with the adapter sequences named as _`omics.adapters.fa.in`_ and a file with the list of headers in _`omics.adapters.fa.in`_. This file should be called _`omics.palindrome.list`_ (Replace omics by metag or metaT!). **Skip**, do not run this step if adapter sequences have already been removed. |
| perc_remaining_reads | _int_ [default: _95_]           | The _MINLEN_ parameter in **Trimmomatic** (used in QC_2.smk) is used to remove the reads that are too short. This cutoff is estimated as the maximum length above which a predefined percentage of the reads from the previous step are retained. If the estimated read length cutoff is below _50bp_, trimmomatic will use 50bp as the minimum sequence length.                                                                                                                                                                                              |
| TRIMMOMATIC_threads  | _int_                        | Number of threads used to run **Trimmomatic**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| TRIMMOMATIC_memory   | _int_                        | Number of GBs used to run **Trimmomatic** per thread.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ILLUMINA             | _list_                           | List of sample IDs. The names should match with the sample directories in the _raw_reads_dir_ parameter.                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

> [Here](https://github.com/arumugamlab/MIntO/wiki/MIntO-Tutorial#step1-quality-control---part-1) you can see how ILLUMINA list should look like and a completed [QC_1.yaml](https://github.com/arumugamlab/MIntO/blob/main/tutorial/configuration/metaG/QC_1.yaml).

`QC_1.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/QC_1.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile <PathToMIntO>/MIntO/configuration/QC_1.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 

### Parameters used in QC_2.smk should be included in QC_2.yaml
In the pre-processing of metaG and metaT data, the second step is the read length filtering. In order to keep as many sequences as possible, the raw reads are filtered by read length using **Trimmomatic** and the _MINLEN_ parameter calculated in `QC_1.smk`. 
**metaG** high-quality filtered reads can be profiled by **MetaPhlAn3** or **mOTUs2**. To explore the similarities and dissimilarities of the data, the relative abundance of the species composition is used to generate two outputs: (1) the [15 most abundant genera](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/motus_rel.Top15genera.png) across the samples, and (2) a principal-coordinate analysis (PCoA) using Bray Curtis distance generated in this directory:
`working_dir/output/6-taxa_profile/`

MIntO generates the required configuration file at `working_dir/[metaG/metaT]/QC_2.yaml`

#### Pre-processing - length reads filtering.
> Trimmomatic filters sequences by read length

| Parameters          |  Value   | Description                                                                                                                           |
|---------------------|-----|---------------------------------------------------------------------------------------------------------------------------------------|
| TRIMMOMATIC_threads | _int_ | Number of threads used by **Trimmomatic**                                                                                                 |
| TRIMMOMATIC_memory  | _int_ | Number of GBs used by **Trimmomatic** per thread                                                                                          |
| TRIMMOMATIC_minlen  | _int_ | It is automatically filled. Notice that changing this parameter will affect the already established _perc_remaining_reads_ in `QC_1.yaml` |

#### Pre-processing - host genome filtering.
>BWA maps reads to the host genome and the mapped reads are excluded from the FASTQ files by  mseqtools.

| Parameters       |   Value  | Description                           |
|------------------|-----|---------------------------------------|
| PATH_host_genome | _path_ | Path to the directory where host genome FASTA file is located.|
| NAME_host_genome  | _str_ | File name of the host genome FASTA file. |
| BWA_host_threads | _int_ | Number of threads used by **BWA**.        |
| BWA_host_memory  | _int_ | Number of GBs used by **BWA** per thread. |

#### Assembly-free taxonomy profiling. 
> When `omics: metaG`, in `working_dir/metaG/QC_2.yaml`

| Parameters   |             Value                        | Description                                                                                                                                                                                                  |
|--------------|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TAXA_threads | _int_                               | Number of threads used by the profiling tool.                                                                                                                                                                 |
| TAXA_memory  | _int_                               | Number of GBs per thread used by the profiling tool.                                                                                                                                                          |
| taxa_profile | _metaphlan_, _motus_rel_ or _motus_raw_ | High-quality filtered reads will be profiled by default with **MetaPhlAn3** (_metaphlan_). An alternative tool is **mOTUs2** in two different modes: relative abundance (_motus_rel_) or absolute abundance (_motus_raw_). |

#### Assembly-free taxonomy profiling.
> When `omics: metaT`, in `working_dir/metaT/QC_2.yaml`

| Parameters        |   Value     | Description                                                                       |
|-------------------|--------|-----------------------------------------------------------------------------------|
| sortmeRNA_threads | _int_  | Number of threads used by **sortMeRNA**.                                              |
| sortmeRNA_memory  | _int_  | Number of GBs per thread used by **sortMeRNA**.                                       |
| sortmeRNA_db      | _path_ | Location where the **SortMeRNA** rRNA database has been downloaded          |
| sortmeRNA_db_idx  | _path_ | Path to the indexed rRNA database. If the rRNA database is not indexed, point to the location where MIntO will output the indexed **SortMeRNA** rRNA database database |


`QC_2.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/QC_2.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 0 --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/<omics>/QC_2.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 


### Parameters used in assembly.smk should be included in assembly.yaml

MIntO approach to reconstruct MAGs from high-quality host-free reads exploits **metaG** _individual assembly_ of samples as well as _co-assembly_ of pre-defined sample groups followed by _binning preparation_ and _contig binning_. 

The assembly can be as input _short-reads_, _long-reads_ or a combination of both (_hybrid_).

MIntO generates the required configuration file in `working_dir/[metaG/metaT]/assembly.yaml`

#### MetaSPAdes settings.
> Individual assembly of _short-reads_ or _hybrid_ reads.

| Parameters                |         Value                   | Description                                                                                                             |
|---------------------------|----------------------------|-------------------------------------------------------------------------------------------------------------------------|
| METASPADES_qoffset        | _33_ or _64_ [default: _auto_] | PHRED quality offset in the input reads (_33_ or _64_)                                                                      |
| METASPADES_threads        | _int_                      | Number of threads used by **MetaSPADES**                                                                                    |
| METASPADES_memory         | _int_                      | Number of GBs per thread used by **MetaSPADES**                                                                             |
| METASPADES_hybrid_max_k   | _33_, _55_, _77_, _99_ or _127_    | Maximum k-mer size (must be odd and less than 128). The minimum is set to 21. Option when running hybrid assembly.      |
| METASPADES_illumina_max_k | _33_, _55_, _77_, _99_ or _127_    | Maximum k-mer size (must be odd and less than 128). The minimum is set to 21. Option when running short-reads assembly. |

##### MEGAHIT settings.
> _Co-assembly_.

| Parameters      |               Value                  | Description                                                                                                                                                                                                                                                                                                       |
|-----------------|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MEGAHIT_threads | _int_                          | Number of threads used by **MEGAHIT**. |
| MEGAHIT_memory | _int_ [default:_5_]                         | Total used memory by **MEGAHIT** is not given here but calculated to be 10G per sample in the coassembly. Default parameter is _5_ for metaG samples with 10M reads. Please make sure that there is enough RAM on the server.|
| MEGAHIT_presets |  _list_ (default:_meta-sensitive_ and _meta-large_) | List of **MEGAHIT** parameters to run per co-assembly. By default **MEGAHIT** is run with two preset parameters: _meta-sensitive_: '--min-count 1 --k-list 21,29,39,49,...,129,141', and                                        _meta-large_: '--k-min 27 --k-max 127 --k-step 10'. For more details, please check **MEGAHIT** manual. |

> **Note:** Each _MEGAHIT_presets_ parameter will be applied to each sample.			


#### MetaFlye settings.
> Individual assembly of _long-reads_.

| Parameters       |         Value                        | Description                                                                                                                                                                                                                                                                                                       |
|------------------|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| METAFLYE_presets | _str_ [default: _tres-o3000-3x: --min-overlap 3000 --iterations 3_]       | List of **Flye** parameters to run per long-read assembly. By default **Flye** is run with one parameter: 'tres-o3000-3x: --min-overlap 3000 --iterations 3'. For more details, please check **Flye** manual.                                                                                                                                           |

> **Notes:**
> 1. Each _METAFLYE_presets_ parameter will be applied to each sample. 
> 2. If _METAFLYE_presets_ is empty, **MetaFlye** won't be run.

#### Input data

| Parameters |       Value            | Description                                                                                                                                                                                                                                |
|------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| HYBRID   | _name: sample_      | **MetaSPAdes** hybrid assembly. Each nanopore sample is in the LHS, and corresponding illumina sample(s) are in RHS (delimited by '+'). Hybrid assemblies will be performed for each combination of nanopore and illumina samples. E.g.: 'N1: I3+I4'. This will result in 2 hybrid assemblies: 'N1-I3' and 'N1-I4'. 
| COASSEMBLY | _name: sample_ | Illumina samples that will be co-assembled together using **MEGAHIT**. By default, all the Illumina samples will be used. E.g.: the following definition: 'Subject1: I3+I4' will result in 1 co-assembly: 'Subject1' using I3 and I4 data. |
| NANOPORE   | _list_      | List of nanopore samples that will be assembled individually using **MetaFlye**.|
| ILLUMINA   | _list_      | List of Illumina samples that will be assembled individually using **MetaSPADES**.|

`assembly.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/assembly.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --use-singularity --restart-times 1 --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/metaG/assembly.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 

### Parameters used in binning_preparation.smk should be included in assembly.yaml

Contigs longer than 2500bp from all the combinations of assemblies in assembly.smk are combined together in preparation for binning. **metaG** reads from individual short-read metagenomes are first mapped to this set of contigs using **BWA** aligner in paired-end mode. Sequencing depth of the contigs in each sample is estimated by _jgi_summarize_bam_contig_depths_ program included in **MetaBAT2**.

#### BWA settings.
> Used to map reads back to the contigs.

| Parameters  |   Value    | Description                   |
|-------------|-------|-------------------------------|
| BWA_threads | _int_ | Number of threads used by **BWA** |

#### samtools settings - Used when sorting bam files

| Parameters              |    Value   | Description                               |
|-------------------------|-------|-------------------------------------------|
| SAMTOOLS_sort_threads   | _int_ | Number of threads used by **samtools**        |
| SAMTOOLS_sort_memory_gb | _int_ | Number of GBs per thread used by **samtools** |


`binning_preparation.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/binning_preparation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --restart-times 1 --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/metaG/assembly.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 

### Parameters used in mags_generation.smk should be included in mags_generation.yaml

> Contig binning is then performed by executing **VAMB**. 
>When it is possible, `GPU` is highly recommended in order to speed up the binning process, especially if working with a large number of samples. 
>Bins generated by **VAMB** are split into MAGs derived from individual **metaG** samples. 
> The MAGs will be checked by quality with **CheckM** and clustered together with **CoverM**.

For each genome, a score is retrieved with the formula below.
assembly score = log10(longest contig length/ # contigs) + log10(N50/L50)
genome score = completeness - 2 * contamination
final score = 0.1 * genome score + assembly score 

> Then for each cluster the genome with the highest score is chosen, generating a unique set of non-redundant MAGs which will be used in the next step.
> Taxonomy is assigned using **PhyloPhlAn3** and gene prediction with **Prokka**.

MIntO generates the required configuration file in `working_dir/metaG/mags_generation.yaml`

| Parameters           |     Value     | Description                                                                                                                                                                                          |
|----------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| BINNERS              | _str_    | The user can choose between: _vamb_256_, _vamb_384_, _vamb_512_ and _vamb_768_. default: run all of them                                                                                                     |
| VAMB_THREADS         | _int_ | The user can choose the number of threads that **VAMB** should use. If the GPU is not active, we recommend using a higher number of cores, to decrease the time of binning.|
| VAMB_memory          | _int_ | number of GB to use for the memory.|
| VAMB_GPU             | _yes_/_no_ [default: no] | if MIntO has to use the _GPU_ or not.|
| MIN_FASTA_LENGTH     | _str_ [default: _500,000_]   | Minimum length of a bin to be kept in the next steps.|
| CHECKM_THREADS       | _int_    | Threads to be used by **CheckM**|
| CHECKM_memory        | _int_    | Gb used by **CheckM**.                                                                                                                                                                       |
| CHECKM_COMPLETENESS  | int    | Only genomes with a completeness higher than this will be considered in the next steps default: 90                                                                                                   |
| CHECKM_CONTAMINATION | int    | Only genomes with a contamination lower than this will be considered default: 5                                                                                                                      |
| CLEAN_CHECKM         | _yes_/_no_ | Clean **CheckM** intermediates file.                                                                                                                                                 |
| COVERM_THREADS       | _int_    | Cores to be used by **CoverM**.                                                                                                                                                            |
| COVERM_memory        | _int_    | memory to be used by **CheckM**.|
| SCORE_METHOD         | _checkm_ | This can only be checkm at the moment!|
| RUN_PROKKA           | _yes_/_no_ | Run **Prokka** on the retrieved genomes. The following steps in the pipeline require Prokka output.|
| PROKKA_CPUS          | _int_    | Number of threads used by **Prokka**|
| PROKKA_memory        | _int_    | Number of GBs per thread used by **Prokka**|
| RUN_TAXONOMY         | _yes_/_no_ | Run taxonomy labelling of the unique set of genomes using **PhyloPhlAn3**|
| TAXONOMY_DATABASE    | _str_ [default: _SGB.Jan20_]   | Database name to download or to be used by **PhyloPhlAn3**|
| TAXONOMY_CPUS        | _int_    | Number of threads used by **PhyloPhlAn3**|
| TAXONOMY_memory      | _int_    | Number of GBs per thread used by **PhyloPhlAn3**|
| DATABASE_FOLDER      | _str_    | Path to the directory where PhyloPhlAn3 database is located, or will be downloaded. |

`mags_generation.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/mags_generation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/metaG/mags_generation.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 

### Parameters used in gene_annotation.smk should be included in mapping.yaml

> The `gene_annotation.smk` script can be launched if genomes are used as reference (ONLY in _genome-based_ mode: retrieved MAGs or the reference genomes). It combines .faa and .bed files from the given/recovered genomes followed by function annotation. There are three tools used (EggNOG-mapper, KofamScan and dbCAN2) to annotate the genes with seven different functional databases: **EggNOG** (Yin et al. 2012; Huerta-Cepas et al. 2019), **KEGG Pathways**, **Modules** and **KOs** (Kanehisa and Goto 2000), **dbCAN modules** and **enzyme** classes (Yin et al. 2012), and **Pfam** (Mistry et al. 2021).

> If `map_reference = reference_genome` (_genome-based assembly-free_ mode) the user is using publicly available genomes. The required files are genome (.fna),  amino acid sequences of protein-coding genes (.faa) and genome features (.gff) files per genome. These files should be grouped per genome in a separate directory labeled as the corresponding genome name. [Here](https://github.com/arumugamlab/MIntO/wiki/MIntO-Tutorial#step5-annotation-of-genes-and-mapping) there is an example of the files distribution.

MIntO generates the required configuration file in `working_dir/[metaG/metaT]/mapping.yaml`

| Parameters    | Value  | Description                                                                               |
|---------------|---|-------------------------------------------------------------------------------------------|
| map_reference | _MAG_ or _reference_genome_ | Select the mode that MIntO should be run depending on the input given by the user.|
| ANNOTATION | _list_ [_eggNOG_, _KEGG_ and _dbCAN_] | List the databases use to annotate the genes.|
| PATH_reference | _path_  | Point to the directory where all the publicly available genome’s directories are located if running reference_genome mode. [ONLY when `map_reference: reference_genome`] |

> This smk script uses between 5 and 9 threads and between 5 and 10 GB per thread. In addition, to performe the annotation, MIntO expects to have KEGG, eggNOG, Pfam and/or dbCAN databases in {minto_dir}/data/. Take a look at [installation&dependencies](https://github.com/arumugamlab/MIntO/wiki/Installation&Dependencies)

`gene_annotation.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/gene_annotation.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/<omics>/mapping.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 

### Parameters used in gene_abundance.smk should be included in mapping.yaml

> The high-quality filtered (host-free for metaG and host- and rRNA-free for metaT) reads are used to generate the function profiles following several steps: **metaG** and **metaT** read alignments and read count normalization.

#### BWA-MEM2 Alignment
> Alignment of **metaG** or **metaT** reads to reference.

| Parameters              |   Value  | Description|
|-------------------------|-----|------------------------------------------------------------------------------------------------------------------------------|
| map_reference    | _MAG_, _reference_genome_ or _genes_db_ | Select the mode that MIntO should be run depending on the input given by the user.|
| PATH_reference   | _path_ | Point to the directory where all the publicly available genome’s directories are located (`map_reference: reference_genome`) or point to the directory where gene catalog FASTA file is located (`map_reference: genes_db`).|
| NAME_reference | _str_ | File name of gene catalog FASTA file. MIntO will index it with same name by BWA (ONLY when `map_reference: genes_db`). |
| BWAindex_threads | _int_ | Number of threads used by **BWA** to generate the index.                                      |
| BWAindex_memory: | _int_ | Number of GBs per thread used by **BWA** to generate the index.                               |
| BWA_threads      | _int_ | Number of threads used by **BWA**.                                                            |
| BWA_memory       | _int_ | Number of GBs per thread used by **BWA**.                                                     |
| MIN_mapped_reads | _int_ | Filter the aligned reads by establishing the minimum number of mapped reads to a gene. The default value of this parameter at 0, we recommend that users set this threshold to a minimum of 10 mapped reads to a gene for metagenomes with 10 million paired-end reads. |
| ILLUMINA         | _list_ | List of Illumina samples that will be aligned individually to the reference. |

#### Alignment filtering
> Filter BWA alignments by **msamtools**.

| Parameters              |   Value  | Description|
|-------------------------|-----|------------------------------------------------------------------------------------------------------------------------------|
| msamtools_filter_length | _int_ [default: 50] | min. length of alignment.                                                                                       |
| alignment_identity      | _int_ [default: 95]| min. sequence identity of alignment, in percentage, integer between 0 and 100; requires NM field to be present. |

#### Normalization approach

| Parameters              |             | Description                                                     |
|-------------------------|-------------|-----------------------------------------------------------------|
| abundance_normalization | _TPM_ or _MG_ | Type of abundance normalization (gene abundance or transcripts): _TPM_ (Transcripts Per Kilobase Million) or _MG_ (Marker Genes) |
| fetchMGs_dir | _path_ | Point to the directory where fetchMGs.pl is located (ONLY when `map_reference: MAG` or `map_reference: reference_genome` and `abundance_normalization: MG`). When `map_reference: genes_db`, _TPM_ is only available normalization. |

`gene_abundance.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/gene_abundance.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/<omics>/mapping.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 


### Parameters used in data_integration.smk should be included in data_integration.yaml

| Parameters              |           Value                           | Description                                                                |
|-------------------------|--------------------------------------|----------------------------------------------------------------------------|
| omics       | _metaG_, _metaT_ or _metaG_metaT_| Type of reads used as input. **metaG** for metagenomic reads. **metaT** for metatranscriptomic reads. **metaG_metaT** for performing the integration of metaG and metaT reads.                                                                                                 |
| alignment_identity      | _int_  [default: 95] | min. sequence identity of alignment, in percentage, integer between 0 and 100; requires NM field to be present (**msamtools**)|
| abundance_normalization | _TPM_ or _MG_                          | Type of abundance normalization (gene abundance or transcripts): _TPM_ (Transcripts Per Kilobase Million) or _MG_ (Marker Genes)|
| map_reference           | _MAG_, _reference_genome_ or _genes_db_| Select the mode that MIntO should be run depending on the input given by the user. |
| MERGE_memory            | _int_ | Number of threads used to generate the gene and function profiles.         |
| MERGE_threads           | _int_ | Number of GBs per thread used  to generate the gene and function profiles. |
| ANNOTATION_file         | _path_ | Point to the file with gene annotations (ONLY when `map_reference: genes_db`). Columns should correspond to type of annotation and rows should correspond to gene IDs.|
| ANNOTATION_ids          | _list_ | List annotation IDs used to generate function profiles. The names should match the ANNOTATION_file column names. When `map_reference: MAG` or `map_reference: reference_genome`, this list corresponds to: 'eggNOG_OGs','KEGG_Pathway','KEGG_Module','KEGG_KO','PFAMs','dbCAN.mod' and 'dbCAN.enzclass'.|

`data_integration.smk` can be run using `snakemake`:

    snakemake --snakefile <PathToMIntO>/MIntO/smk/data_integration.smk --cluster "sbatch -J {name} --mem={resources.mem}G -c {threads} -e slurm-%x.e%A -o slurm-%x.o%A" --use-conda --keep-going --latency-wait 60 --jobs 4 --configfile <working_dir>/data_integration.yaml --conda-prefix <PathToTmpCondaEnv>/tmp 

### Visualisation and outputs
Further analyses can be done using the output files. MIntO generates three different types of table at `/working_dir/outputs`:: 
- (1) assembly-free and assembly-based taxonomic profiles
- (2) gene profiles, including the gene IDs (generated by **Prokka** when selecting assembly-dependent mode or sequence IDs when choosing assembly-free mode) and normalized gene abundance, transcript or expression
- (3) function profiles per database, including the function IDs, function description and function abundance, transcript or expression normalized counts. For an easier downstream analysis of these data, phyloseq objects are generated for the taxonomic, gene and function profiles.

MIntO also outputs several plots as preliminary results to help the user in the downstream analysis: 
- (1) [relative abundance of the top 15 genera from the assembly-free taxonomic profile](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/motus_rel.Top15genera.pdf) 
- (2) PCoA plots using the taxonomy, [gene profiles](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/GE.PCoA-bray.pdf)  or [function profiles](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/FE.dbCAN.enzclass.PCoA-bray.pdf) from the different databases.
- (3) [summary of genes and features](https://github.com/arumugamlab/MIntO/blob/main/tutorial/visualization/GE_FE_features.pdf) per function database that are expressed in the data.

> **Note:** After running MIntO, remember to delete the local directories (`local_dir`)


## Contributors

Carmen Saenz (1), Eleonora Nigro (1), Vithiagaran Gunalan (1), Manimozhiyan Arumugam (1)*

1 Novo Nordisk Foundation Center for Basic Metabolic Research, Faculty of Health and Medical Sciences, University of Copenhagen, Copenhagen, Denmark
*Correspondence: arumugam@sund.ku.dk ; Tel.: +45 35 33 75 81
