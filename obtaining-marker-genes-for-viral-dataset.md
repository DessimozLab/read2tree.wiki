



The benefit of using read2tree is that you don't need to do genome assembly and gene annotation for your samples, as we only need their sequencing reads.  However, we need the marker genes of related species. as the second input of read2tree. Here we describe how to infer that for viral dataset. For eukaryote and prokaryote, check this [out]((https://github.com/DessimozLab/read2tree/wiki/obtaining-marker-genes).

If you are working on corona virus, you can easily use [this resource](https://corona.omabrowser.org/oma/export_markers) based on [this instruction](https://github.com/DessimozLab/read2tree/wiki/obtaining-marker-genes).


However, when you are working with other viral datasets and want to infer phylogeny using the sequencing reads of your samples, you need some closely relate strains/species as reference gene markers. Here we describe how to do so:


###  Step 1) Downloading the proteomes/cDNA of references.


First we need to download a set of proteomes and their CNDA from [NCBI refSeq](https://www.ncbi.nlm.nih.gov/refseq/) for your clade of interest.

As an example, we consider three reference species: Bovine orthopneumovirus, Murine orthopneumovirus and Human orthopneumovirus. 

```
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Murine_orthopneumovirus/all_assembly_versions/GCA_000857565.1_ViralProj15251/GCA_000857565.1_ViralProj15251_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Murine_orthopneumovirus/all_assembly_versions/GCA_000857565.1_ViralProj15251/GCA_000857565.1_ViralProj15251_translated_cds.faa.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Human_orthopneumovirus/all_assembly_versions/GCA_003266525.1_ASM326652v1/GCA_003266525.1_ASM326652v1_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Human_orthopneumovirus/all_assembly_versions/GCA_003266525.1_ASM326652v1/GCA_003266525.1_ASM326652v1_translated_cds.faa.gz
wget  https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Bovine_orthopneumovirus/all_assembly_versions/GCA_000849305.1_ViralProj14697/GCA_000849305.1_ViralProj14697_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Bovine_orthopneumovirus/all_assembly_versions/GCA_000849305.1_ViralProj14697/GCA_000849305.1_ViralProj14697_translated_cds.faa.gz
```

###  Step 1) Infer orthologous groups (gene markers) using OMA standalone.
You can follow the description [here](https://omabrowser.org/standalone/). But in a nutshell:

```

```


 then use [OMA standalone] (https://omabrowser.org/standalone/) to infer the set of marker genes. 



 Once you have the marker genes, you can use the sequencing reads of your samples to infer the species tree all together using read2tree.