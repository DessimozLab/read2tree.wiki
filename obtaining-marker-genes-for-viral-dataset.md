



The benefit of using read2tree is that you don't need to do genome assembly and gene annotation for your samples, as we only need their sequencing reads.  However, we need the marker genes of related species as the second input of read2tree. 


For eukaryotes and prokaryotes, such input is available on OMA browser, check this [instruction](https://github.com/DessimozLab/read2tree/wiki/obtaining-marker-genes). 


If you are working with corona virus, you can use [this link](https://corona.omabrowser.org/oma/export_markers) to download marker genes in addition to downloading the cdna fasta file (1MB) [from here](https://corona.omabrowser.org/All/viruses.cdna.fa.gz) and unzip it. Once you have the marker genes as proteome and cnda, you can use the sequencing reads of your samples to infer the species tree all together using read2tree using the argument `--standalone_path marker_genes --dna_reference  viruses.cdna.fa` . 



However, when you are working with other viral datasets and want to infer phylogeny using the sequencing reads of your samples, you need some closely related strains/species as reference gene markers. Here we describe how to do so:


###  Step 1) Downloading the proteomes/cDNA of references.

First we need to download a set of proteomes and their CNDA from [NCBI refSeq](https://www.ncbi.nlm.nih.gov/refseq/) for your clade of interest.

As an example, consider you want to study Human orthopneumovirus and we include two outgroup reference species: Murine orthopneumovirus and Bovine orthopneumovirus. We found the link to their CDS and cDNA from [NCBI](https://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Murine_orthopneumovirus/). We can download them using the following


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

Here we use a python code (available in our github repo `read2tree/archive/scripts/clean_fasta_cdna_cds.py`) to clean the downloaded fasta files:


```
cd ..
mkdir DB
python clean_fasta_cdna_cds.py data DB data/all_cdna_out.fa 
```
`data` include all the fna and faa files.  The `DB` folder is an empty folder which is the output. `data/all_cdna_out.fa` is another output containing all the genomic sequences. 

The reason to run this code is that the fasta records contain `[ value ]` and under score `_` which should be removed. Besides, we expect to have a five-letter code for each species name in fasta file names and also the beginning of each fasta record. Each fasta record for cds and translated_cds are in the format of  ` lcl|AF092942.1_cds_AAC96301.1_1` and  `lcl|AF092942.1_prot_AAC96301.1_1`. 

The output log should be like this
```
there are  3 faa  files, and the first file has  x sequences in it.
there are  3 fna  files, and the first file has  x sequences in it.
Edited protein records are written to the folder DB/
Edited cdna records are written to the file data/all_cdna_out.fa
```


The python code create a tsv file showing the new five-letter code assigned to each species.
```
$ cat ../data/five_letter_species.tsv 
GCA_003266525.1_ASM326652v1_translated_cds	66525
GCA_000857565.1_ViralProj15251_translated_cds	57565
GCA_000849305.1_ViralProj14697_translated_cds	49305
```

Alternatively when you want to define the five-letter code yourself, you could provide such file as input of `clean_fasta_cdna_cds.py` as the last argument. When no five-letter code file  is mentioned, it creates such file in data folder.


###  Step 3) Inferring orthologous groups (gene markers) using OMA standalone.

To infer the orthologous groups  we use OMA standalone package. You can follow the description [here](https://omabrowser.org/standalone/). But in a nutshell:

```
wget https://omabrowser.org/standalone/OMA.2.5.0.tgz
tar xvzf OMA.2.5.0.tgz
OMA=/PATH/TO/OMA.2.5.0/bin/oma

mkdir myWorkingDir; cd myWorkingDir
mv ../DB . 
```
You could also add the bin folder to your path in `~/.bashrc`.


To make sure OMA is working properly, you can run following which prints the OMA help.
```
${OMA} -h
```
Now we need to first create the OMA parameter file
```
${OMA} -p
```
which creates a file named ` parameters.drw`.  Now edit this file and put the specie names (five letter code) in bracket of line 164 similar to the following.
```
OutgroupSpecies := ['57565','49305'];
```
Now run OMA in the folder that includes `DB  parameters.drw`.
```
${OMA}
```
Then we will have OGs in `ls myWorkingDir/Output/OrthologousGroupsFasta/`
```
$ cd ..
$ ls  myWorkingDir/Output/OrthologousGroupsFasta/
OG10.fa  OG1.fa  OG2.fa  OG3.fa  OG4.fa  OG5.fa  OG6.fa  OG7.fa  OG8.fa  OG9.fa
```

Now you can run the first step of read2tree
```
cp -r  myWorkingDir/Output/OrthologousGroupsFasta marker_genes 
```
In real case, there might be tens of thousands gene markers. Instead of copying all of them, you can select top 100-500 OGs, simply based on their file size as a rough measure of species completeness. 

Then you can run read2tree to parse the gene markers. 
```
read2tree  --standalone_path  marker_genes  --output_path output --reference --dna_reference  data/all_cdna_out.fa  

```
Perfect! You are ready to use read2tree with your sequencing reads!

```
read2tree --standalone_path marker_genes/ --output_path output  --reads sample_1.fastq --tree
```