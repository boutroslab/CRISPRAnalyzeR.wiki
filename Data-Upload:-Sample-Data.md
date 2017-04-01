## Download Sample Data

CRISPRAnalyzeR comes with read count sample data that can be accessed from the help on the data upload section.

Moreover, we offer additional sample data that you can download from our website:

- Drug Resistance Screen Data from CRISPR Library Designer
- Essential Genes Screen Data using the TKOv1 library

### Drug Resistance Screen Data (12000 sgRNAs)
This data was published before in
[F. Heigwer\*, T. Zhan\*, M. Breinig, J. Winter, D. Brügemann, S. Leible, M. Boutros, CRISPR library designer (CLD): software for multispecies design of single guide RNA libraries, Genome Biol., 2016, DOI:10.1186/s13059-016-0915-2](http://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0915-2 "Access manuscript directly")

#### Download Read Count Data
You can download pre-made read count files for data analysis from [here](https://github.com/boutroslab/CRISPRAnalyzeR/tree/master/sampledata/readcount).  
These include __four__ read count text files as well as the __sgRNA library file__ in FASTA format.  

You can directly use these files with the default parameters within CRISPRAnalyzeR.  

#### Download FASTQ Sequencing Data
You can download FASTQ Sequencing files from [here](http://crispr-analyzer.dkfz.de/fasta/CRISPRAnalyzeR_NGSFASTQ_sample-data.zip).  
These include __four__ NGS raw data files in compressed fastq format as well as the __sgRNA library file__ in FASTA format.  

You can directly use these files with the default parameters within CRISPRAnalyzeR.  


### Toronto Knockout Library Data (90000 sgRNAs)

This data was published in
[Steinhart,Z. et al. (2016) Genome-wide CRISPR screens reveal a Wnt-FZD5 signaling circuit as a druggable vulnerability of RNF43-mutant pancreatic tumors. Nat. Med.](http://www.nature.com/nm/journal/vaop/ncurrent/full/nm.4219.html)

#### Download Read Count Data
You can download raw read count data including a TKO sgNRA library FASTA file from [here](https://github.com/boutroslab/CRISPRAnalyzeR/tree/master/sampledata/readcount_TKO)  

In order to use these files, you need to adjust the gene identifier from `Ensembl Gene ID `to `HGNC Symbol` in the Analysis Settings.  

---

## Pre-made sgRNA library FASTA files

CRISPRAnalyzeR offers pre-made sgRNA library files in FASTA format for use.
You can use them along with your read count (please see the format) or raw NGS sequencing files (.fastq.fz).

|Library Name |	Lab |	Pubmed ID |	Addgene |	Download |
|-------------|-----|-----------|---------|----------|
|CLD Benchmarking |	Boutros |	27013184 |	NA |	[FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_CLD_library.fasta) |
|Gecko V2	| Zhang |	25075903 |	[here](https://www.addgene.org/crispr/libraries/geckov2/)	| [A+B FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_GeckoV2_all.fasta) [A FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_GeckoV2_HGLib_A.fasta) [B FASTA](https://github.com/boutroslab/crispr-analyzer/tree/master/fasta/FASTA_GeckoV2_HGLib_B.fasta) |
|Gecko V2	MOUSE| Zhang |	25075903 |	[here](https://www.addgene.org/pooled-library/zhang-mouse-gecko-v2/)	|  [A FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_GeckoV2_MGLib_A.fasta) [B FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_GeckoV2_MGLib_B.fasta) |
|Torronto KnockOut Library (TKOv1) |	Moffat |	26627737 | [here](https://www.addgene.org/pooled-library/moffat-crispr-knockout/) |	[90K FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_TKO_90K_library.fasta) & [85K FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_TKO_85Ksupp_library.fasta) |
|Brunello	| Doench |	26780180	| [here](https://www.addgene.org/pooled-library/broadgpp-crispr-knockout/) |	[FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_brunello_library.fasta) |
|CRISPRa / CRISPRi	| Weissmann	| 25307932 | [here](https://www.addgene.org/crispr/libraries/)	|	not available yet |
|Human Lentiviral sgRNA library high cleavage activity	| Sabatini |	26472758 | [here](https://www.addgene.org/crispr/libraries/)	|	[185K FASTA](https://rawgit.com/boutroslab/CRISPRAnalyzeR/master/fasta/FASTA_Wang_v2__185K_library.fasta) |
|Human Lentiviral sgRNA sub libraries |	Sabatini |	24336569	| [here](https://www.addgene.org/crispr/libraries/) |	not available yet |

