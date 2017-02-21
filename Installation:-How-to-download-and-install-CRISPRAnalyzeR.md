# How to download the CRISPRAnalyzeR

#### You can also check our [live demo](http://crispr-analyzer.dkfz.de), which you can also use to analyse your screening data.

CRISPRAnalyzeR can be downloaded as a pre-configured app (using Docker) or as source code.

__We encourage users to obtain the pre-configured application which is described below.__

---

__Scroll down for the download options.__ 

__See the minimum system requirements and licensing information.__

---

**The idea of installing CRISPRAnalyzeR is to provide a single installation within a Lab/Institute, so that everyone can access it via the web browser.  
However, you can also also install CRISPRAnalyzeR on your local machine.**

### Minimum System Requirements
CRISPRAnalyzeR is based on R Shiny and uses many different R packages and tools which are listed separately.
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

While CRISPRAnalyzeR does not require an additional license for commercial use itself, _some included tools strictly require additional licensing_.  
**Please note that Highcharts, the COSMIC database and the Enrichr API access require additional licensing for commercial use**.  
**The authors of this application are not responsible for licensing or license issues - please contact the corresponding companies directly.**.

__Highcharts Licensing Options__
https://shop.highsoft.com/  
Please also have a look here: https://github.com/jbkunst/highcharter/issues/254#issuecomment-277253126

__COSMIC Licensing Options__
https://cancer.sanger.ac.uk/cosmic/license

__ENRICHR Licensing Options__
http://www.ip.mountsinai.org/


__It is your responsibility to obtain all required licenses in case of commercial usage!__

---

# How to Install CRISPRAnalyzeR using the provided Docker Container

<img src="https://github.com/boutroslab/crispr-analyzer/blob/master/images/large_h-trans.png" width="30%">

CRISPRAnalyzeR is available for a **platform-independent installation** as a so called Docker container.


You can install the CRISPRAnalyzeR by two ways:
1. Directly run the latest version from the online resource
2. Download and install CRISPRAnalyzeR on your machine before running it

__Please have a look at the installation tutorials below, which will assist you with the installation__

## Run and install directly from online resource

1. Download the Docker Installer for your operating system from the [Docker Website](https://www.docker.com/products/overview)
2. Install the downloaded file
3. Start Docker on your machine (e.g. by double clicking on the Docker icon on windows or Mac). 
   A small docker symbol in the taskbar will tell you that docker is ready.
4. Open a terminal or command line (macOS: Terminal; Windows: cmd.exe)
4. Download and run the CRISPRAnalyzeR directly from the online repository (without additional settings)
   ```
   docker run --rm -p 80:3838 boutroslab/crispranalyzer:latest
   ```
   It is important to keep the __80:3838__ as this tells the software how to access it via the browser.  
   By default, CRISPRAnalyzeR can be accessed by the web-browser using __http://localhost/CRISPRAnalyzeR__.
   
   If you want to run a specific version, just replace the `latest` with the specific version number
   
   ```
   docker run --rm -p 80:3838 boutroslab/crispranalyzer:1.08
   ```
   
   All pre-configured versions are listed at the [Docker Hub](https://hub.docker.com/r/boutroslab/crispranalyzer/tags/).  
   
   
5. __Familiarize with the parameters you can use to start the CRISPRanalyzeR - they offer proxy settings or additional databases and local sgRNA re-evaluation.__

6. Access CRISPRAnalyzeR using your web-browser - __http://localhost/CRISPRAnalyzeR__


CRISPRAnalyzeR re-evaluates every sgRNA during the analysis process. Thus, it needs to map each sgRNA against the reference genome.  
This can be performed locally (does not require a fast internet connection) or via e-crisp.org (requires fast internet connection >10 mbit).

By default, CRISPRAnalyzeR uses e-crisp.org to re-evaluate your sgRNAs. If you want to perform local sgRNA re-evaluation, please see below.


## Update CRISPRAnalyzeR to the latest version

In case you would like to update CRISPRAnalyzer to the latest version, just type

```
  docker pull boutroslab/crispranalyzer:latest
```

to download the latest version and then run it as described above:

 ```
   docker run --rm -p 80:3838 boutroslab/crispranalyzer:latest
 ```

## How to Start and Restart the CRISPRAnalyzeR

You can start and stop the CRISPRanalyzeR using docker.

---

## Available Paramaters to start CRISPRAnalyzeR

CRISPRAnalyzeR has been designed to be installed once on a machine and then accessed via a webbrowser. Therefore, you can adjust all parameters during the start of the CRISPRAnalyzeR.

Parameter | Meaning | Default Value | Accepted Values 
----------|---------|---------------|-----------------
__websockets_behind_proxy__ | use Websocket protocol | TRUE | TRUE or FALSE
__verbose_logfiles__ | output of log files | TRUE | TRUE or FALSE
__COSMIC_database__ | Filename of the COSMIC Mutant database (CosmicMutantExport.tsv) | NULL | CosmicMutantExport.tsv
__disable_EnrichR__ | Whether to Disable the Enrichr API access | FALSE | TRUE or FALSE
__EnrichR_URL__ | URL to the Enrichr API | http://amp.pharm.mssm.edu/Enrichr/ | Any URL
__bowtie_threads__ | Number of bowtie2 threads for mapping | 2 | any number, must be equal or smaller the number of CPU cores
__proxy_url__ | URL to your Proxy server | NULL | URL or NULL to inactivate
__proxy_port__ | Proxy server Port | NULL |Port number of NULL to inactivate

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


## Installation Tutorial macOS
<a href="https://youtu.be/IFPojCjW0ns" target="_blank"><img src="https://github.com/boutroslab/crispr-analyzer/blob/master/images/CRISPRAnalyzeR_YT_macos.png" width="30%" alt="CRISPRAnalyzeR Report Preview"></a>




## Installation Tutorial Windows

## Installation Tutorial Ubuntu


---

# Source Code

More information will be here soon.

### Additional Required Software

Software | Version | Link 
---------|---------|------
Bowtie2 | 2.29 | http://bowtie-bio.sourceforge.net/bowtie2/index.shtml
CRISPR ReEvaluation Tool | Latest | https://github.com/boutroslab/Supplemental-Material
PERL | 5 | https://www.perl.org/
Python | 2.7.11 | https://www.python.org/ 
Python Scipy | latest | https://www.scipy.org/

---
