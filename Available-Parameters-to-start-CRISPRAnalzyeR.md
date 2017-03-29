# Available Paramaters to start CRISPRAnalyzeR

CRISPRAnalyzeR has been designed to be installed once on a machine and then accessed via a webbrowser. Therefore, you can adjust all parameters during the start of the CRISPRAnalyzeR.



Parameter | Meaning | Default Value | Accepted Values 
----------|---------|---------------|-----------------
__websockets_behind_proxy__ | use Websocket protocol | TRUE | TRUE or FALSE
__verbose_logfiles__ | output of log files | TRUE | TRUE or FALSE
__COSMIC_database__ | Filename of the COSMIC Mutant database (CosmicMutantExport.tsv) | NULL | CosmicMutantExport.tsv
__EnrichR__ | Whether to enable or disable the Enrichr API access | TRUE | TRUE or FALSE
__EnrichR_URL__ | URL to the Enrichr API | http://amp.pharm.mssm.edu/Enrichr/ | Any URL
__max_upload__ | Maximum size of uploaded files in Megabytes | 4096 | any number  
__bowtie_threads__ | Number of bowtie2 threads for mapping | 2 | any number, must be equal or smaller the number of CPU cores
__proxy_url__ | URL to your Proxy server | NULL | URL or NULL to inactivate
__proxy_port__ | Proxy server Port | NULL |Port number of NULL to inactivate

## How to use the parameters with the recommended Kitematic installation

In Kitematic, just go to the settings tab and adjust the options.  
Be sure to hit the save button and start/restart CRISPRAnalyzeR.

![CA_Options](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_settings.png)


### How to use the parameters with the command line

All parameters can be set during the start by the following:

```bash
docker run --rm -e PARAMETER1 -e PARAMETER2 -e PARAMETER3 -p 80:3838 boutroslab/crispranalyzer:latest
```

this means you always need to add `-e` in front of the parameters, e.g.:

```bash
-e websockets_behind_proxy=TRUE -e verbose_logfiles=TRUE -e bowtie_threads=4
```

e.g.

```bash
docker run --rm -e bowtie_threads=4 -e proxy_url="http://thisismyproxy.com" -e proxy_port=80 -p 80:3838 boutroslab/crispranalyzer:latest
```
