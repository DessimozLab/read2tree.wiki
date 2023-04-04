



The benefit of using read2tree is that you don't need to do genome assembly and gene annotation for your samples, as we only need their sequencing reads.  However, we need the marker genes of related species. as the second input of read2tree. Here we describe how to infer that for viral dataset. For eukaryote and prokaryote, check this [out]((https://github.com/DessimozLab/read2tree/wiki/obtaining-marker-genes).

If you are working on corona virus, you can easily use [this resource](https://corona.omabrowser.org/oma/export_markers) based on [this instruction](https://github.com/DessimozLab/read2tree/wiki/obtaining-marker-genes).


However, when you are working with other viral datasets and want to infer phylogeny using the sequencing reads of your samples, you need some closely relate strains/species as reference gene markers. Here we describe how to do so:


###  Step 1) Downloading the proteomes/cDNA of references.


First we need to download a set of proteomes and their CNDA from [NCBI refSeq](https://www.ncbi.nlm.nih.gov/refseq/) for your clade of interest.

As an example, consider you want to study Human orthopneumovirus and we include two outgroup reference species: Murine orthopneumovirus and Bovine orthopneumovirus. 


```
mkdir data; cd data
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Murine_orthopneumovirus/all_assembly_versions/GCA_000857565.1_ViralProj15251/GCA_000857565.1_ViralProj15251_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Murine_orthopneumovirus/all_assembly_versions/GCA_000857565.1_ViralProj15251/GCA_000857565.1_ViralProj15251_translated_cds.faa.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Human_orthopneumovirus/all_assembly_versions/GCA_003266525.1_ASM326652v1/GCA_003266525.1_ASM326652v1_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Human_orthopneumovirus/all_assembly_versions/GCA_003266525.1_ASM326652v1/GCA_003266525.1_ASM326652v1_translated_cds.faa.gz
wget  https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Bovine_orthopneumovirus/all_assembly_versions/GCA_000849305.1_ViralProj14697/GCA_000849305.1_ViralProj14697_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Bovine_orthopneumovirus/all_assembly_versions/GCA_000849305.1_ViralProj14697/GCA_000849305.1_ViralProj14697_translated_cds.faa.gz


gunzip -k *a.gz
```

###  Step 2) cleaning up the record name of each sequence



###  Step 3) Infer orthologous groups (gene markers) using OMA standalone.
You can follow the description [here](https://omabrowser.org/standalone/). But in a nutshell:

```
wget https://omabrowser.org/standalone/OMA.2.5.0.tgz
tar xvzf OMA.2.5.0.tgz
OMA=/PATH/TO/OMA.2.5.0/bin/oma

mkdir myWorkingDir; cd myWorkingDir
mkdir DB
```
You could also add the bin folder to your path in `~/.bashrc`.
We need to change the extension of downloaded proteomesfrom `.faa` to `.fa` 

```
for i in $(ls ../data/*.faa ); do cp  ../data/$i DB/`basename $i .faa`.fa ; done

ls DB/

GCA_000849305.1_ViralProj14697_translated_cds.fa  GCA_003266525.1_ASM326652v1_translated_cds.fa
GCA_000857565.1_ViralProj15251_translated_cds.fa
```

To make sure OMA is working properly, you can run following which prints the OMA help.
```
${OMA} -h
```
Now we need to first create the OMA parameter file
```
${OMA} -p
```
which creates a file named ` parameters.drw`.  Now edit this file and put the specie names (first part of the file) in bracket of line 164 similar to the following.
```
OutgroupSpecies := ['GCA_000857565','GCA_000849305'];
```
Now run OMA in the folder that includes `DB  parameters.drw`.
```
${OMA}
```
Then we will have OGs in `ls Output/OrthologousGroupsFasta/`
```
$ ls Output/OrthologousGroupsFasta/
OG10.fa  OG1.fa  OG2.fa  OG3.fa  OG4.fa  OG5.fa  OG6.fa  OG7.fa  OG8.fa  OG9.fa
```




 Once you have the marker genes, you can use the sequencing reads of your samples to infer the species tree all together using read2tree.