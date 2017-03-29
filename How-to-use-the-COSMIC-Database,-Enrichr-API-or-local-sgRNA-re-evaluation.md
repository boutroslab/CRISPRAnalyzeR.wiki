## How to use the COSMIC Database and Enrichr API

### COSMIC (Catalogue Of Somatic Mutations In Cancer)

__Please note: COSMIC Database access only works in the commmand line installation.__

The COSMIC database can be found [here](https://cancer.sanger.ac.uk/cosmic).
By default, we do not provide the COSMIC database due to licensing compatibility.
In case you want to use the COSMIC database, please proceed as follows.

- Visit the [COSMIC Database Website](https://cancer.sanger.ac.uk/cosmic)
- If you aim for a commercial use, please see the [COSMIC Licensing Information Page](https://cancer.sanger.ac.uk/cosmic/license)
- Head to the [COSMIC download section](https://cancer.sanger.ac.uk/cosmic/download)
- Download the __COSMIC Mutation Data__ database file
- Extract the CosmicMutantExport.tsv.gz file to the __a database__ folder _*DATABASEFOLDER*_ that you can define on your own
- Tell CRISPRAnalyzeR during the start that you have an external folder with your database files using the -v parameter __-v *DATABASEFOLDER*:/srv/shiny-server/CRISPRAnalyzeR/database__ and that you would like to have the COSMIC database included via the parameter __-e COSMIC_database="CosmicMutantExport.tsv"__

Please replace  _*DATABASEFOLDER*_ byt the full path to the directory where you have placed the CosmicMutantExport.tsv!

  ```bash
  docker run --rm -v *DATABASEFOLDER*:/srv/shiny-server/CRISPRAnalyzeR/database -e COSMIC_database="CosmicMutantExport.tsv" -p 80:3838 boutroslab/crispranalyzer:latest
  ```

*Please note that the COSMIC database is loaded during the analysis procedure and requires 1 GB of RAM.*

### Enrichr API
[Enrichr](http://amp.pharm.mssm.edu/Enrichr/) offers API access for a gene set analysis.
By default, CRISPRAnalyzeR has the Enrichr API access ENABLED.
You can DISBALE the Enrichr API access during the start by setting the paratemer __-e disable_EnrichR=TRUE__
```bash
 docker run --rm -e disable_EnrichR=TRUE -p 80:3838 boutroslab/crispranalyzer:latest
```

Please not that you require a license for commercial use.
A license can be obtained by contacting [the Mount Sinai Technology Development](http://www.ip.mountsinai.org/).

More information can be found at the [Enrichr Help Page](http://amp.pharm.mssm.edu/Enrichr/help#terms).

---

## How to perform local sgRNA Re-evaluation

__Please note: local sgRNA re-evaluation is only supported in the command line installation, not in the Kitematic installation__

CRISPRAnalyzeR re-evaluated your sgRNAs during the analysis process. By default, this is done by sending the sgRNAs to www.e-crisp.org and downloading the files again.
However, you can also perform a local re-evaluation of your sgRNAs!

You can download the human reference genome (or mus musculus) and tell CRISPRAnalyzeR to perform the re-evaulation locally on your computer. For this, you require at least 60GB of disk space and a pretty fast computer.

__Step 1: Download the reference genome__  
Download the reference genome you need
* [Homo Sapiens](http://www.dkfz.de/signaling/crispr-downloads/DATABASES/homo_sapiens.tar.gz)
* [Mus Musculus](http://www.dkfz.de/signaling/crispr-downloads/DATABASES/mus_musculus.tar.gz)
* [Danio Rerio](http://www.dkfz.de/signaling/crispr-downloads/DATABASES/danio_rerio.tar.gz)

__Step 2: Extract the files to a folder (*DATABASEFOLDER*) of your desire__
Extract the downloaded file using gunzip (macOS/Linux) or Zip (Windows) to a _*DATABASEFOLDER*_ of your desire.
Please note that you need to know the exact path to the _*DATABASEFOLDER*_!
e.g. /home/user1/databases  
__If you have already setup the COSMIC Database, please make sure you extract the file into that same folder.__

Please note: The folder structure MUST be kept, when you extract the file into
e.g. __/home/user1/databases__  
this is your _*DATABASEFOLDER*_  

it will create a folder structure like that:  
e.g. **/home/user1/databases/**_data/scripts/crispr_databases/homo_sapiens_


__Step 3: start CRISPRAnalyzeR and tell it where you files are__
Using the command line, start CRISPRAnalyzeR and provide the database path _*DATABASEPATH*_ - so that CRISPRAnalyzeR know where to look for your data. 

__Please note: if you have setup the COSMIC database already, just extract the files in the same folder and you do not need to do anything in addition__


Again, replace _*DATABASEFOLDER*_ with your absolute path.  

```bash
docker run --rm -v *DATABASEFOLDER*:/srv/shiny-server/CRISPRAnalyzeR/database -p 80:3838 boutroslab/crispranalyzer:latest
```

