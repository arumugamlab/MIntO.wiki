Welcome to the FAQ section for MIntO, a modular and scalable pipeline for metagenomic and metatranscriptomic
data integration. This resource aims to address common queries, offering insights into using MIntO effectively,
whether you're new to bioinformatics or an experienced programmer. Here, you'll find answers to typical challenges,
guidance on configuration, and tips for customizing the pipeline to suit your research needs.

---

# Can I skip your QC steps (`QC_1.smk` and `QC_2.smk`) and go straight to assembling the metagenomes (`assembly.smk`) to build MAGs? <a name="skip_qc_mag"></a>

Yes, you can start with error-correction of your short-read data followed by assembly. Here is how to achieve that.

### For metaG data:

#### 1. Prepare your data <a href="skip_qc_mag_step1"></a>

1. Go to your project directory
1. Create the directory `metaG/4-hostfree`
1. Inside `metaG/4-hostfree`, place each sample in its own directory using the sample-id as the directory name
1. Place the gzipped paired end fastq files with `.1.fq.gz` and `.2.fq.gz` extensions

Your directories could look like this:
```
metaG/4-hostfree/CD136:
run_aa.1.fq.gz  run_aa.2.fq.gz  run_ab.1.fq.gz  run_ab.2.fq.gz

metaG/4-hostfree/CD138:
run_aa.1.fq.gz  run_aa.2.fq.gz  run_ab.1.fq.gz  run_ab.2.fq.gz  run_ac.1.fq.gz  run_ac.2.fq.gz

metaG/4-hostfree/CD140:
CD140.1.fq.gz  CD140.2.fq.gz

metaG/4-hostfree/CD142:
run1.1.fq.gz  run1.2.fq.gz
```
#### 2. Prepare your assembly config

1. Copy the example [`assembly.yaml`](https://raw.githubusercontent.com/arumugamlab/MIntO/main/configuration/assembly.yaml) file from [MIntO](https://raw.githubusercontent.com/arumugamlab/MIntO/main/configuration/assembly.yaml)
1. Update the `# General settings` section at the top to reflect your project and directory structure
1. Update `MAIN_factor` to be your main factor of interest (must be present in the metadata file)
1. Update the `ILLUMINA:` section with a list of your sample names - put the names within single quotes like so:
```
ILLUMINA:
- 'CD136'
- 'CD138'
- 'CD140'
- 'CD142'
- 'CD146'
- 'CD237'
- 'CD238'
- 'CD240'
- 'CD242'
- 'CD244'
```

#### 3. Enable or disable co-assembly

If you want to include co-assemblies in building MAGs, then enable it and define them as you wish using our grammar like this:
```
enable_COASSEMBLY: yes
COASSEMBLY:
  Full: CD136+CD138+CD140+CD142+CD146+CD237+CD238+CD240+CD242+CD244
  'CD1': CD136+CD138+CD140+CD142+CD146
  'CD2': CD237+CD238+CD240+CD242+CD244
  'SCL2': CD140+CD142+CD138+CD146
  'SCL4': CD237+CD240+CD238+CD242
```
Remove or comment these lines that ignore co-assemblies during MAG-building:
```
# EXCLUDE_ASSEMBLY_TYPES:
# - illumina_coas
```

#### 4. Run assembly step
You can now run `assembly.smk` with your `yaml` file.

### For metaT data:

Same as [above](#skip_qc_mag), except that in [Step 1](#skip_qc_mag_step1) you should place the `.fq.gz` files in the directory `metaT/5-1-sortmerna`

---

# Can I also skip error-correction in `assembly.smk` and really go straight to assembling the metagenomes to build MAGs?

Yes, you can also do that, even though we wouldn't recommend that. But if you insist, you do the same as [above](#skip_qc_mag), 
except that in [Step 1](#skip_qc_mag_step1) you should place the sample directories with `.fq.gz` files inside the directory `metaG/5-corrected-runs` or `metaT/5-corrected-runs` (for metaG or metaT, respectively).

---

# I already have MAGs and high-quality reads. Can I skip your QC steps and MAG-building, but go straight to profiling samples against my MAGs? <a name="skip_qc_refgenome"></a>

Yes, you can skip MAG-building and use your own MAGs for profiling. It will still require annotating your MAGs taxonomically (using **GTDB** or **phylophlan**) and functionally (using **eggNOG**, **kofamscan**, or **dbCAN**) using `gene_annotation.smk`. After that you can profile using `gene_abundance.smk` and `data_integration.smk`. Here is how to achieve that.

### For metaG data:

#### 1. Prepare your data <a name="skip_qc_refgenome_step1"></a>

1. Go to your project directory
1. Create the directory `metaG/4-hostfree`
1. Inside `metaG/4-hostfree`, place each sample in its own directory using the sample-id as the directory name
1. Place the gzipped paired end fastq files with `.1.fq.gz` and `.2.fq.gz` extensions

Your directories could look like this:
```
metaG/4-hostfree/CD136:
run_aa.1.fq.gz  run_aa.2.fq.gz  run_ab.1.fq.gz  run_ab.2.fq.gz

metaG/4-hostfree/CD138:
run_aa.1.fq.gz  run_aa.2.fq.gz  run_ab.1.fq.gz  run_ab.2.fq.gz  run_ac.1.fq.gz  run_ac.2.fq.gz

metaG/4-hostfree/CD140:
CD140.1.fq.gz  CD140.2.fq.gz

metaG/4-hostfree/CD142:
run1.1.fq.gz  run1.2.fq.gz
```

#### 2. Prepare your MAGs

Place your MAGs in a single directory, with each MAG in a `.fna` file.

#### 3. Prepare your mapping configuration

Even though you have created MAGs, we would use the **refgenome** mode of MIntO instead of the **MAG**
mode. This is to avoid creating complicated directory structures. Let us just pretend that your MAGs
are the reference genomes we will use in **refgenome** mode.

1. Copy the example [`mapping.yaml`](https://raw.githubusercontent.com/arumugamlab/MIntO/main/configuration/mapping.yaml) file from [MIntO](https://raw.githubusercontent.com/arumugamlab/MIntO/main/configuration/mapping.yaml)
1. Update the `# General settings` section at the top to reflect your project and directory structure
1. Update `MAIN_factor` to be your main factor of interest (must be present in the metadata file)
1. Update `MINTO_MODE` to be `refgenome`
1. Update `PATH_reference` to be the directory from step 2
1. Update `alignment_identity`, depending on how you derep'ed your MAGs. For our 99% derep procedure, we set `alignment_identity : 97`.
1. Update the `ILLUMINA:` section with a list of your sample names - put the names within single quotes like so:
```
ILLUMINA:
- 'CD136'
- 'CD138'
- 'CD140'
- 'CD142'
- 'CD146'
- 'CD237'
- 'CD238'
- 'CD240'
- 'CD242'
- 'CD244'
```

#### 4. Run gene annotation and read mapping steps to get MAG abundances

You can now run `gene_annotation.smk` with your `mapping.yaml` file. That will taxonomically and functionally annotate your 
MAGs. Then you can run `gene_abundance.smk` with the same `mapping.yaml` file, which will map reads and quantify your 
MAGs. Outputs in these files give you mapping-based genome relative abundances after normalizing for genome (MAG) length:
```
output/9-mapping-profiles/refgenome/metaG.phylophlan.SGB.Jun23.p97.tsv
output/9-mapping-profiles/refgenome/metaG.gtdb.r220.p97.tsv
```
Rows are genomes and columns are samples. Plus columns at the end of the table are taxonomic annotation of the genomes. 
The first line reports relative abundance of `Unknown` genomes. This number tells you how representative or incomplete 
your MAG set is for that sample.

This step also makes gene abundances normalized by two different ways, after first normalizing for gene length: marker-gene normalization (MG) and transcripts-per-million-reads normalization (TPM). These can be found here:
```
metaG/9-mapping-profiles/refgenome/gene_abundances.p97.MG.tsv
metaG/9-mapping-profiles/refgenome/gene_abundances.p97.TPM.tsv
```
These files list each gene in the MAG set and list their abundance in each sample (rows are genes; columns are samples).

#### 5. Get function profiles

You can now run `data_integration.smk` with the `data_integration.yaml` file created at the previous step in your project directory (one level up from `metaG` or `metaT` directory. That will use the function annotations and profile all your samples. For example, eggNOG OG abundances after MG normalization will be found in:
```
output/data_integration/refgenome/metaG.gene_abundances.p97.MG/FA.eggNOG.OGs.tsv
```
and a corresponding `phyloseq` object is written out in `.qs` format at:
```
output/data_integration/refgenome/metaG.gene_abundances.p97.MG/phyloseq_obj/FA.eggNOG.OGs.qs
```

Corresponding files after TPM normalization will be in this directory:
```
output/data_integration/refgenome/metaG.gene_abundances.p97.TPM/
```

### For metaT data:

Same as [above](#skip_qc_refgenome), except that in [Step 1](#skip_qc_refgenome_step1) you should place the `.fq.gz` files in the directory `metaT/5-1-sortmerna`

---
