



The benefit of using read2tree is that you don't need to do genome assembly and gene annotation for your samples, as we only need their sequencing reads.  However, we need the marker genes of related species as the second input of read2tree. 


For eukaryotes and prokaryotes, such input is available on OMA browser, check this [instruction](https://github.com/DessimozLab/read2tree/wiki/obtaining-marker-genes). 


If you are working with corona virus, you can use [this link](https://corona.omabrowser.org/oma/export_markers) to download marker genes in addition to downloading the cdna fasta file (1MB) [from here](https://corona.omabrowser.org/All/viruses.cdna.fa.gz) and unzip it. Once you have the marker genes as proteome and cnda, you can use the sequencing reads of your samples to infer the species tree all together using read2tree using the argument `--standalone_path marker_genes --dna_reference  viruses.cdna.fa` . 



However, when you are working with other viral datasets and want to infer phylogeny using the sequencing reads of your samples, you need some closely related strains/species as reference gene markers. Here we describe how to do so:


###  Step 1) Downloading the proteomes/cDNA of references.

First we need to download a set of proteomes and their CDNA from [NCBI refSeq](https://www.ncbi.nlm.nih.gov/refseq/) for your clade of interest.


### important
**This procedure assume that ** each record in  input fasta files in amino acid and nucleotide (`faa` and `fna`) sequences follow a pattern of 
```
>lcl|xx*xxx_cds_xx*xxx
>lcl|xx*xxx_prot_xx*xxx
```
If you have other format, please contact us; we would be happy to make the pipeline more general 



As an example, consider you want to study Human orthopneumovirus and we include two outgroup reference species: Murine orthopneumovirus and Bovine orthopneumovirus. We found the link to their CDS and cDNA from NCBI. We can download them using the following


```
mkdir input_faa_fna; cd input_faa_fna
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/857/565/GCA_000857565.1_ViralProj15251/GCA_000857565.1_ViralProj15251_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/857/565/GCA_000857565.1_ViralProj15251/GCA_000857565.1_ViralProj15251_translated_cds.faa.gz


wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/003/266/525/GCA_003266525.1_ASM326652v1/GCA_003266525.1_ASM326652v1_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/003/266/525/GCA_003266525.1_ASM326652v1/GCA_003266525.1_ASM326652v1_translated_cds.faa.gz


wget  https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/849/305/GCA_000849305.1_ViralProj14697/GCA_000849305.1_ViralProj14697_cds_from_genomic.fna.gz
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/849/305/GCA_000849305.1_ViralProj14697/GCA_000849305.1_ViralProj14697_translated_cds.faa.gz


gunzip -k *a.gz
```

Instead of downloading both fna and faa, you could download only the fna files and use the following:

```
input="${accession}_cds.fna"
output="${accession}_cds.faa"
python read2tree/archive/scripts/protein_converter.py $input $output
```



###  Step 2) cleaning up the record name of each sequence

Here we use a python code (available in our github repo `read2tree/archive/scripts/clean_fasta_cdna_cds.py`) to clean the downloaded fasta files:


```
cd ..
mkdir DB
python clean_fasta_cdna_cds.py input_faa_fna DB input_faa_fna/all_cdna_out.fa 
```
`data` include all the fna and faa files.  The `DB` folder is an empty folder which is the output. `input_faa_fna/all_cdna_out.fa` is another output containing all the genomic sequences. 

The reason to run this code is that the fasta records contain `[ value ]` and under score `_` which should be removed. Besides, we expect to have a five-letter code for each species name in fasta file names and also the beginning of each fasta record. Each fasta record for cds and translated_cds are in the format of  ` lcl|AF092942.1_cds_AAC96301.1_1` and  `lcl|AF092942.1_prot_AAC96301.1_1`. 

The output log should be like this
```
there are 3 faa files, and the first file has 11 sequences in it.
there are 3 fna files, and the first file has 11 sequences in it.
Edited protein records are written to the folder DB/
Edited cdna records are written to the file input_faa_fna/all_cdna_out.fa
```


The python code create a tsv file showing the new five-letter code assigned to each species.
```
$ cat ../input_faa_fna/five_letter_species.tsv 
GCA_003266525.1_ASM326652v1_translated_cds	s0000
GCA_000857565.1_ViralProj15251_translated_cds	s0001
GCA_000849305.1_ViralProj14697_translated_cds	s0002
```

Alternatively when you want to define the five-letter code yourself, you could provide such file as input of `clean_fasta_cdna_cds.py` as the last argument. When no five-letter code file  is mentioned, it creates such file in `input_faa_fna` folder.



See here what is inside files:

``` 
$ head -n 2 GCA_000849305.1_ViralProj14697_cds_from_genomic.fna 
>lcl|AF092942.1_cds_AAC96301.1_1 [gene=NS1] [protein=nonstructural protein 1] [protein_id=AAC96301.1] [location=99..509] [gbkey=CDS]
ATGGGCAGTGAAACATTGAGTGTAATTCAAGTCAGATTAAGGAATATATATGATAATGATAAAGTAGCATTGCTTAAAAT
$ head -n 2 GCA_000849305.1_ViralProj14697_translated_cds.faa 
>lcl|AF092942.1_prot_AAC96301.1_1 [gene=NS1] [protein=nonstructural protein 1] [protein_id=AAC96301.1] [location=99..509] [gbkey=CDS]
MGSETLSVIQVRLRNIYDNDKVALLKITCHTNRLILLTHTLAKSVIHTIKLSGIVFIHIITSSDYCPTSDIINSANFTSM

$ head -n2 DB/s0002.fa 
>s0002|AF092942.1.AAC96301.1.1
MGSETLSVIQVRLRNIYDNDKVALLKITCHTNRLILLTHTLAKSVIHTIKLSGIVFIHII

$ head -n2 all_cdna_out.fa 
>s0002|AF092942.1.AAC96301.1.1
ATGGGCAGTGAAACATTGAGTGTAATTCAAGTCAGATTAAGGAATATATATGATAATGAT
```

You can see the difference that only the first part of the record ID is kept and `_` or `[` is removed.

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
which creates a file named ` parameters.drw`.  Now edit this file and uncomment the line 19-132 and 167  (remove # in the beginning of the lines)
```

WriteOutput_HOGFasta := false;
WriteOutput_Paralogs := false; 
WriteOutput_PhyleticProfileHOG := false;
WriteOutput_PhyleticProfileOG := false;

OutgroupSpecies := 'none';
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


```
$  head -n 10 myWorkingDir/Output/OrthologousGroupsFasta/OG8.fa
>s0000|KY674984.1.ARB07898.1.1 [s0000]
MGCNSLSMIKVRLQNLFDNDEVALLKITCYTDKLILLTNALAKATIHTIKLNGIVFIHVITSSEVCPDNNIVVKSNFTTM
PILQNGGYIWELIELTHCSQLNGLIDDNCEIKFSKRLSDSVMTDYMNQISDLLGLDLHS

>s0002|AF092942.1.AAC96301.1.1 [s0002]
MGSETLSVIQVRLRNIYDNDKVALLKITCHTNRLILLTHTLAKSVIHTIKLSGIVFIHIITSSDYCPTSDIINSANFTSM
PILQNGGYIWELMELTHCFQTNGLIDDNCEITFSKRLSDSELAKYSNQLSTLLGLN

```


### Step 4) read2treee


Now you can run the first step of read2tree
```
cp -r  myWorkingDir/Output/OrthologousGroupsFasta marker_genes 
```
In real case, there might be tens of thousands gene markers. Instead of copying all of them, you can select top 100-500 OGs, simply based on their file size as a rough measure of species completeness. 



Now we have these `marker_genes` a folder of `.fa` files and their cdna together `input_faa_fna/all_cdna_out.fa`.

Then, you can run read2tree to parse the gene markers. 

```
read2tree  --standalone_path  marker_genes  --output_path output --reference --dna_reference  input_faa_fna/all_cdna_out.fa  

```
Perfect! You are ready to use read2tree with your sequencing reads!

```
read2tree --standalone_path marker_genes/ --output_path output  --reads sample_1.fastq --tree --dna_reference  input_faa_fna/all_cdna_out.fa
```