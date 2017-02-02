
#### Please check our [live demo](http://crispr-analyzer.dkfz.de), which you can also use to analyse your screening data.

You can get the CRISPRAnalyzeR suite as source code or as a ready-to-use Docker Container.

---

__Scroll down for the download options.__ 

__Please also check the minimum system requirements and licensing information.__

---

**The idea of installing CRISPRAnalyzeR is to provide a single installation within a Lab/Institute, so that everyone can access it via the web browser.  
However, you can also also install CRISPRAnalyzeR on your local machine only.**

### Minimum System Requirements
CRISPRAnalyzeR is based on R Shiny-Server and uses many different R packages and tools.
For a source code installation, we recommend the use of Ubuntu.

 | Source Code Installation | Docker Container Installation
----|---|----
Operating System|Ubuntu|Any supported OS by Docker
CPU|Dual Core (Quad Core recommended)| Dual Core (Quad Core recommended)
RAM|8 GB| 8GB
HDD|512 GB (SSD recommended)| 512 GB (SSD recommended)
Additional Software Packages | **See list below!** | All included in container


### Licenses
CRISPRAnalyzeR is published under the GPL-2 license and is **free for non-commercial use only**.
While CRISPRAnalyzeR does not require an additional license for commercial use itself, some included tools strictly require additional licensing.  
**Please note that Highcharts, the COSMIC database and the Enrichr API access require additional licensing for commercial use**.

__Highcharts Licensing Options__
https://shop.highsoft.com/

__COSMIC Licensing Options__
https://cancer.sanger.ac.uk/cosmic/license

__ENRICHR Licensing Options__
http://www.ip.mountsinai.org/


__It is your responsibility to obtain all required licenses in case of commercial usage!__


## Source Code

### Additional Required Software

Software | Version | Link 
---------|---------|------
Bowtie2 | 2.29 | http://bowtie-bio.sourceforge.net/bowtie2/index.shtml
CRISPR ReEvaluation Tool | Latest | https://github.com/boutroslab/Supplemental-Material
PERL | 5 | https://www.perl.org/
Python | 2.7.11 | https://www.python.org/ 
Python Scipy | latest | https://www.scipy.org/

# How to Install CRISPRAnalyzeR using the provided Docker Container

<img src="https://github.com/boutroslab/crispr-analyzer/blob/master/images/large_h-trans.png" width="30%">

CRISPRAnalyzeR is available for a **platform-independent installation** as a so called Docker container.

CRISPRAnalyzeR re-evaluates every sgRNA during the analysis process. Thus, it needs to map each sgRNA against the reference genome.  
This can be performed locally (does not require a fast internet connection) or via e-crisp.org (requires fast internet >10 mbit).

By default, CRISPRAnalyzeR uses e-crisp.org to re-evaluate your sgrRNAs

You can install the CRISPRAnalyzeR by two ways:
1. Directly run the latest version from the online resource
2. Download and install CRISPRAnalyzeR on your machine before running it

__Please have a look at the installation tutorials below, which will assist you with the installation__

## Run and install directly from online resource (recommended)

1. Download the Docker Installer for your operating system from the [Docker Website](https://www.docker.com/products/overview)
2. Install the downloaded file
3. Start Docker on your machine (e.g. by double clicking on the Docker icon on windows or Mac). 
   A small docker symbol in the taskbar will tell you that docker is ready.
4. Open a terminal or command line (macOS: Terminal; Windows: cmd.exe)
4. Download and run the CRISPRAnalyzeR directly from the online repository (without additional settings)
   ```
   docker run --rm -p 3838:3838 boutroslab/crispranalyzer:latest
   ```
   It is important to keep the __3838:3838__ as this tells the software how to access it via the browser.
   
   If you want to run a specific version, just replace the `latest` with the specific version number
   
   ```
   docker run --rm -p 3838:3838 boutroslab/crispranalyzer:0.99
   ```

5. __Familiarize with the parameters you can use to start the CRISPRanalyzeR - they offer proxy settings or additional databases and local sgRNA re-evaluation.__

6. Access CRISPRAnalyzeR using your web-browser - __http://localhost:3838/CRISPRAnalyzeR__

## Run and install with local downloading of container file

1. Download the Docker Installer for your operating system from the [Docker Website](https://www.docker.com/products/overview)
2. Install the downloaded file
3. Start Docker on your machine (e.g. by double clicking on the Docker icon on windows or Mac). 
   A small docker symbol in the taskbar will tell you that docker is ready.
4. Open a Terminal (macOS and Linux) or Commandline (Windows) 
5. Download the CRISPRAnalyzeR docker files

  __Download the docker container__
  ```
  docker pull boutroslab/crispranalyzer:latest
  ```
   
6. Once Docker has finished with the installation, you can RUN the CRISPRAnalyzeR and provide several parameters to it.
   
   __To run CRISPRAnalyzeR with the default settings (see below)__, just type the following into your Terminal / Command Line  
   ```
   docker run --rm -p 3838:3838 boutroslab/crispranalyzer:latest
   ```
   **However, you can adjust multiple parameters when starting the CRISPRAnalyzeR!**
   
8. __Access the CRISPRAnalyzeR via your webbrowser: http://localhost:3838/CRISPRAnalyzeR__
   

---

## Available Paramaters to start CRISPRAnalyzeR

CRISPRAnalyzeR has been designed to be installed once on a machine and then accessed via a webbrowser. Therefore, you can adjust all parameters during the start of the CRISPRAnalyzeR.

Paramater | Meaning | Default Value | Accepted Values 
----------|---------|---------------|-----------------
websockets_behind_proxy | use Websocket protocol | TRUE | TRUE or FALSE
verbose_logfiles | output of log files | TRUE | TRUE or FALSE
database_path | Directory where database files are located | ./database | any path
COSMIC_database | Directory in which the COSMIC database is located | NULL | any path
disable_EnrichR | Whether to Disable the Enrichr API access | FALSE | TRUE or FALSE
EnrichR_URL | URL to the Enrichr API | http://amp.pharm.mssm.edu/Enrichr/ | Any URL
ecrispr_databasepath | Path to E-CRISP reference genomes | ./database | any path
bowtie_threads | Number of bowtie2 threads for mapping | 4 | any number
proxy_url | URL to your Proxy server | NULL | URL or NULL to inactivate
proxy_port | Proxy server Port | NULL |Port number of NULL to inactivate

### How to use the parameters

All parameter can be attach by the following:

```bash
docker run -rm -p -e PARAMETER1 -e PARAMETER2 -e PAREMETER3 3838:3838 boutroslab/crispranalyzer:latest
```

this means you always need to add `-e` in front of the parameters, e.g.:

```bash
-e websockets_behind_proxy=TRUE
-e verbose_logfiles=TRUE
-e bowtie_threads=4
```



## Installation Tutorial macOS

[![CRISPRAnalyzeR Report Preview](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CRISPRAnalyzeR_YT_macos.png)](https://youtu.be/IFPojCjW0ns)



## Installation Tutorial Windows

## Installation Tutorial Ubuntu
