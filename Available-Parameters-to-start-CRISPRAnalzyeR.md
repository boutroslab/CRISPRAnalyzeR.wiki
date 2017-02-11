CRISPRAnalyzeR can be started with several parameters to adapt to user needs.
This includes proxy settings, external COSMIC database or the number of threads for parallel computing.

__Please note:__  
by default, CRISPRAnalyzeR uses the DEFAULT values below, even if you do not pass any parameter!

# Available Parameters

Parameter | Meaning | Default Value | Accepted Values 
----------|---------|---------------|-----------------
__proxy_url__ | URL to your Proxy server | NULL | URL or NULL to inactivate
__proxy_port__ | Proxy server Port | NULL |Port number of NULL to inactivate
__websockets_behind_proxy__ | use Websocket protocol | TRUE | TRUE or FALSE
__verbose_logfiles__ | output of log files | TRUE | TRUE or FALSE
__COSMIC_database__ | Directory in which the COSMIC database is located | NULL | any path
__disable_EnrichR__ | Whether to Disable the Enrichr API access | FALSE | TRUE or FALSE
__EnrichR_URL__ | URL to the Enrichr API | http://amp.pharm.mssm.edu/Enrichr/ | Any URL
__ecrispr_databasepath__ | Path to E-CRISP reference genomes | ./database | any path
__bowtie_threads__ | Number of bowtie2 threads for mapping | 2 | any number, must be equal or smaller the number of CPU cores


### How to use the parameters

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