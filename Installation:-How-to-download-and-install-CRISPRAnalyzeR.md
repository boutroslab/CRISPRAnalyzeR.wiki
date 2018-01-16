# How to download the CRISPRAnalyzeR

#### You can also check our [live demo](http://crispr-analyzer.dkfz.de), which you can also use to analyse your screening data.

CRISPRAnalyzeR can be downloaded as as source code and is also available for a **platform-independent installation** as pre-configured docker image.


__Please have a look at the installation tutorials below, which will assist you with the installation__


__We encourage users to obtain the pre-configured application which is described below.__


**The idea of installing CRISPRAnalyzeR is to provide a single installation within a Lab/Institute, so that everyone can access it via the web browser.  
However, you can also also install CRISPRAnalyzeR on your local machine.**

### Minimum System Requirements
CRISPRAnalyzeR is based on R Shiny and uses many different R packages and tools which are listed separately.
For a source code installation, we recommend the use of Ubuntu.


Type | Source Code Installation | Docker Container Installation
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


<img src="https://github.com/boutroslab/crispr-analyzer/blob/master/images/large_h-trans.png" width="30%">



#### Latest Version and Changelog  


```
Version 1.50 (latest)
- many fixes with mouse libraries
- improoved speed
- added new sample data for cell fittnes screen

Version 1.40
- added new library interface for pre-selection of screens
- added pre-made library re-evaluation for addgene-provide libraries
- fixed smaller bugs
- speed increase for some functions
- improved essential genes information
- added Advanced Options to skip FASTQ Quality Report, create own regular expression, use bad-quality libraries

Version 1.20
- added new user interface for data upload
- fixed many sgRNA libraries
- added Addgene sgRNA libraries for easier use
- started with BETA feature for gene essentiality
- improved overall speed

Version 1.17
- fixed BAGEL issues
- added the possibility to download all data from the DATA REVIEW tab
- improved the performance ovberall
- replaced FASTQ handling by new FASTQ and SAM parser based oN RUST -> speed increase by 6x!
- improved report
- added Visualization of GenomeCRISPR data in Hit Confirmation -> Gene Overview
- added Essential / Non-essential gene Read count in Quality Control
- added Essential/non-essential Log2 FC in Hit Calling section -> you can compare the effect to any published CRISPR screened cell line in GenomeCRISPR

OLDER VERSIONS are not available anymore.

```



## User-Interface based installation (recommended) on macOS and Windows

__Installation Tutorial__

<a href="https://www.youtube.com/watch?v=jlhpsN65-_s&t" target="_blank"><img src="https://github.com/boutroslab/crispr-analyzer/blob/master/images/CRISPRAnalyzeR_YT_kitematic.png" width="40%" alt="CRISPRAnalyzeR: How to install it using Kitematic"></a>


This installation will use a tool called Kitematic to offer a user interface to start, stop or change settings of the CRISPRAnalyzeR.  
In principal, you first install and start docker, then install and start kitematic and finally download CRISPRAnalyzeR.  

__Individual Steps__

1. __Download the Docker Installer__ for your operating system from the [Docker Website](https://www.docker.com/community-edition#/download)
2. __Install the downloaded file__
3. __Start Docker__ on your machine (e.g. by double clicking on the Docker icon on windows or Mac). 
	A small docker symbol in the taskbar will tell you that docker is ready.
	
5. __Download the [Docker Toolbox](https://www.docker.com/products/docker-toolbox)__ from the docker [website](https://www.docker.com/products/docker-toolbox)
6. __Install the Docker Toolbox__
7. __Start Kitematic__, which comes with the docker toolbox
8. __Search for CRISPRAnalyzeR__  
	  
	![Search for CRISPRAnalyzeR](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_search.png)  
	
	__ATTENTION__ In case you will see a red error message like `Could not connect to xxxx`, this is an indication that you are behind a proxy server which blocks the access!  
	If this is the case, please use a network connection without a proxy OR follow the __[Installation Procedure for Advanced Users](https://github.com/boutroslab/CRISPRAnalyzeR#command-line-installation-advanced-users)__
	
9. __Select CREATE__ to install the latest stable version of CRISPRAnalyzeR to install CRISPRAnalyzeR  
10. __OPTIONAL__ If required, you can adjust a couple of parameters, such as a proxy server.  
	All parameters are described in more detail __[below](https://github.com/boutroslab/CRISPRAnalyzeR#available-paramaters-to-start-crispranalyzer)__  
	To adjust these parameters, click on the __Settings__ tab on the upper right corner:  
	
	![CA_overview](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_overview.png)  
	
11. Hit the __START__ button to start CRISPRAnalyzeR

12. __Adjust the port__ :
	
	Before using CRISPRAnalyzeR, you need to adjust the ports by going to Settings -> Ports as illustrated below:  
	
	![CA_port1](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_ports_new.png)
	
	Then proceed by clicking on __SAVE__, which will update the software:
	
	![CA_port2](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_ports_new2.png)

13. __Copy http://localhost:8000/CRISPRAnalyzeR/ to the webbrowser__ to access CRISPRAnalyzeR.
	
	

14. __Now you successfully installed and started CRISPRAnalyzeR!__



### How to Start, Stop or Restart CRISPRAnalyzeR

Hit the __start, stop or restart__ button.  

![CA_overview](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_overview.png)



### How to adjust the CRISPRAnalyzeR settings

As mentioned [below](https://github.com/boutroslab/CRISPRAnalyzeR#available-paramaters-to-start-crispranalyzer), CRISPRAnalyzeR can be adjusted with several parameters.  
With the user-interface provided by Kitematic, you can easily adjust all parameters from the Settings section.  

Open Kitematic and click on the CRISPRAnalyzeR image - you will see a SETTING button on the top right.  

![CA_Options](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_settings.png)



#### ATTENTION: For some genome-wide screens, the available "C Stack" memory might not be sufficient to render the report. In this case, [please increase the stack limit as shown HERE](https://github.com/boutroslab/CRISPRAnalyzeR/#increasing-the-core-ulimit).


### Install specific version

1. Search for CRISPRAnalyzeR in the Kitematic UI repository
2. Click on the three dots for more options  
	
	![More options](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_moreoptions.png)  
	
3. Click on "Selected version"
4. Select the version you want  
	
	![Version](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_version.png)  
	
5. Click on the X at the bottom right
6. Click CREATE


---

## Command Line Installation (advanced users)

#### Installation Tutorial macOS
<a href="https://youtu.be/IFPojCjW0ns" target="_blank"><img src="https://github.com/boutroslab/crispr-analyzer/blob/master/images/CRISPRAnalyzeR_YT_macos.png" width="40%" alt="CRISPRAnalyzeR: How to install command line version"></a>



1. Download the Docker Installer for your operating system from the [Docker Website](https://www.docker.com/products/overview)
2. Install the downloaded file
3. Start Docker on your machine (e.g. by double clicking on the Docker icon on windows or Mac). 
   A small docker symbol in the taskbar will tell you that docker is ready.
4. Open a terminal or command line (macOS: Terminal; Windows: cmd.exe)
5. Download and run the CRISPRAnalyzeR directly from the online repository (without additional settings)
   ```
   docker run --rm -p 8000:8000 boutroslab/crispranalyzer:latest
   ```
   It is important to keep the __8000:8000__ as this tells the software how to access it via the browser.  
   By default, CRISPRAnalyzeR can be accessed by the web-browser using __http://localhost/CRISPRAnalyzeR__.
   
   If you want to run a specific version, just replace the `latest` with the specific version number
   
   ```
   docker run --rm -p 8000:8000 boutroslab/crispranalyzer:1.40
   ```
   
   All pre-configured versions are listed at the [Docker Hub](https://hub.docker.com/r/boutroslab/crispranalyzer/tags/).  
   
   #### ATTENTION: For some genome-wide screens, the available "C Stack" memory might not be sufficient to render the report. In this case, [please increase the stack limit as shown HERE](https://github.com/boutroslab/CRISPRAnalyzeR/#increasing-the-core-ulimit).

   
   
6. __Familiarize with the parameters you can use to start the CRISPRanalyzeR - they offer proxy settings or additional databases and local sgRNA re-evaluation.__

7. Access CRISPRAnalyzeR using your web-browser - __http://localhost/CRISPRAnalyzeR__

#### ATTENTION: For some genome-wide screens, the available "C Stack" memory might not be sufficient to render the report. In this case, [please increase the stack limit as shown HERE](https://github.com/boutroslab/CRISPRAnalyzeR/#increasing-the-core-ulimit).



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
   docker run --rm -p 8000:8000 boutroslab/crispranalyzer:latest
 ```

## How to Start and Restart the CRISPRAnalyzeR

You can start and stop the CRISPRanalyzeR using docker.


---

# Available Paramaters to start CRISPRAnalyzeR

CRISPRAnalyzeR has been designed to be installed once on a machine and then accessed via a webbrowser. Therefore, you can adjust all parameters during the start of the CRISPRAnalyzeR.



Parameter | Meaning | Default Value | Accepted Values 
----------|---------|---------------|-----------------
__websockets_behind_proxy__ | use Websocket protocol | TRUE | TRUE or FALSE
__downloadlogs__ | Allow the download of LOG files | RTRUE| TRUE or FALSE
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
__Be sure to hit the save button__ after you have adjusted the settings.

![CA_Options](https://github.com/boutroslab/crispr-analyzer/blob/master/images/CA_kitematic_settings.png)


### How to use the parameters with the command line

All parameters can be set during the start by the following:

```bash
docker run --rm -e PARAMETER1 -e PARAMETER2 -e PARAMETER3 -p 8000:8000 boutroslab/crispranalyzer:latest
```

this means you always need to add `-e` in front of the parameters, e.g.:

```bash
-e websockets_behind_proxy=TRUE -e verbose_logfiles=TRUE -e bowtie_threads=4
```

e.g.

```bash
docker run --rm -e bowtie_threads=4 -e proxy_url="http://thisismyproxy.com" -e proxy_port=80 -p 8000:8000 boutroslab/crispranalyzer:latest
```
