<img src="https://github.com/cytoscape/cytoscape-automation/blob/master/Cytoscape_3_automation_1000.png" width="350">

# Getting Started
| <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Getting Started with Automation in R](https://cytoscape.github.io/cytoscape-tutorials/presentations/modules/prep-advanced-automation/index.html#/) | 
| :--- |
| Step-wise installation instructions leading to RCy3 vignettes |

| <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Getting Started with Automation in Python](https://py4cytoscape.readthedocs.io/en/latest/tutorials/index.html) | 
| :--- |
| Basic tutorials in py4cytoscape doc. |

Additional recommended resources for getting started include [Understanding Automation](./Trying-Automation) and the [FAQ](https://docs.google.com/document/d/1QTrT-9ylhI4OX5DkauMo2ujLIqeg3WDUDwl77KLtfVY/edit#).

# [For Script Writers](#notebooks-and-scripts)
| [R notebooks and scripts](#r-notebooks-and-scripts) | [Python notebooks](#python-notebooks) | [JavaScript](#javascript) | 
| :---: | :---: | :---: |
| ![R noteboooks and scripts](https://github.com/cytoscape/cytoscape-automation/blob/master/font-mfizz_2-3_script_70_0_f17605_none.png "R notebooks and scripts") | ![Python notebooks](https://github.com/cytoscape/cytoscape-automation/blob/master/devicons_1-8-0_python_70_0_f17605_none.png "Python notebooks") | ![JavaScript](https://github.com/cytoscape/cytoscape-automation/blob/master/ionicons_2-0-1_social-javascript_70_0_f17605_none.png "JavaScript") |
| Collection of sample scripts using the [RCy3 package](https://bioconductor.org/packages/release/bioc/html/RCy3.html) | Collection of scripts using [py4cytoscape utility](https://py4cytoscape.readthedocs.io/en/latest/) | A basic sample script to automate a Cytoscape workflow using cyRest and node.js | 

# [For App Developers](#for-app-developers-1)
| [Java](#java) | [Testing](#testing) | [Best practices](#best-practices) | [Web](#web-developers) |
| :---: | :---: | :---: | :---: |
| ![Java](https://github.com/cytoscape/cytoscape-automation/blob/master/devicons_1-8-0_java_70_0_f17605_none.png "Java") | ![Testing](https://github.com/cytoscape/cytoscape-automation/blob/master/icomoon-free_2014-12-23_clipboard_70_0_f17605_none.png "Testing") | ![Best practices](https://github.com/cytoscape/cytoscape-automation/blob/master/ionicons_2-0-1_checkmark-round_70_0_f17605_none.png "Best practices") | ![Web](https://github.com/cytoscape/cytoscape-automation/blob/master/ligature-symbols_2-11-0_web_70_0_f17605_none.png "web") |
| Automation in Java App Development | Using Automation to Test your app | Best practices | How to add Automation to web page |

# Notebooks and Scripts

## Cytoscape GUI tutorials and its automation using R or Python


Tutorial | Cytoscape Desktop | R | Python |
| --- | --- | --- | --- |
|Affinity Purification-Mass Spectrometry Network Analysis| [GUI Tutorial](https://cytoscape.org/cytoscape-tutorials/protocols/AP-MS-network-analysis/#/) | [R Markdown](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/AP-MS-network-analysis.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/AP-MS-network-analysis.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/affinity-purification-mass-spectrometry.ipynb) |
|Variant Data Analysis| [GUI Tutorial](https://cytoscape.org/cytoscape-tutorials/protocols/variant-data-analysis/#/) | [R Markdown](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Cancer-networks-and-data.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/Cancer-networks-and-data.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/advanced-cancer-networks-and-data.ipynb) |
|Differentially expressed genes| [GUI Tutorial](https://cytoscape.org/cytoscape-tutorials/protocols/differentially-expressed-genes/#/) | [R Markdown](https://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Differentially-expressed-genes.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/Differentially-expressed-genes.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/differentially-expressed-genes-network-analysis.ipynb) |
|WikiPathways App| [GUI Tutorial](https://cytoscape.github.io/cytoscape-tutorials/protocols/wikipathways-app/#/) | [R Markdown](https://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/rWikiPathways-and-RCy3.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/rWikiPathways-and-RCy3.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/wikiPathways-and-py4cytoscape.ipynb) |
|Basic data visualization| [GUI Tutorial](https://cytoscape.github.io/cytoscape-tutorials/protocols/basic-data-visualization/#/) | [R Markdown](https://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/basic-data-visualization.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/basic-data-visualization.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/basic-data-visualization.ipynb) |
|Filtering by Selection| [GUI Tutorial](https://cytoscape.github.io/cytoscape-tutorials/protocols/filtering-by-selection/#/) | [R Markdown](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Filtering-Networks.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/Filtering-Networks.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/filtering-networks.ipynb) |
|Identifier mapping| [GUI Tutorial](https://cytoscape.org/cytoscape-tutorials/protocols/identifier-mapping/#/) | [R Markdown](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Identifier-mapping.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/Identifier-mapping.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/identifier-mapping.ipynb) |
|Import network from table| [GUI Tutorial](https://cytoscape.org/cytoscape-tutorials/protocols/importing-network-from-table/#/) | [R Markdown](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/ImportNetworkFromTable.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/ImportNetworkFromTable.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/importing-network-from-table.ipynb) |
|Importing data from table| [GUI Tutorial](https://cytoscape.org/cytoscape-tutorials/protocols/importing-data-from-tables/#/) | [R Markdown](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Importing-data.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/Importing-data.ipynb) | [Jupyter ](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/importing-data-from-tables.ipynb) |
|Loading networks| [GUI Tutorial](https://cytoscape.org/cytoscape-tutorials/protocols/loading-networks/#/) | [R Markdown](https://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/loading-networks.nb.html) / [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/colab/loading-networks.ipynb) | [Jupyter](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/loading-networks.ipynb) |


## R Notebooks and scripts
Visit the collection of [Cytoscape Rmd Notebooks](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/index.html) to view HTML versions or download Rmd files for local usage. Brief descriptions and links are also provided below...

### Training Vignettes
| [Overview of RCy3](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Overview-of-RCy3.nb.html) | 
| :--- |
| An R Markdown Vignette introducing RCy3 |

| [Importing Data](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Importing-data.nb.html) | 
| :--- |
| An R Markdown Vignette describing data import |

| [Network functions and visualization](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Network-functions-and-visualization.nb.html) | 
| :--- |
| Network functions and visualization |

| [Identifier Mapping](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Identifier-mapping.nb.html) | 
| :--- |
| Translate identifiers from one database to another using idmapper | 

| [Cytoscape and NDEx](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Cytoscape-and-NDEx.nb.html) | 
| :--- |
| Cytoscape and NDEx | 

| [Jupyter Bridge](https://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/jupyter-bridge-rcy3.nb.html)
| :--- |
| Jupyter Bridge basic tutorial|

### Workshops and Use Cases
| [Cytoscape Automation with RCy3 ](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/230_Isserlin_RCy3_intro.nb.html) |
| :--- |
| Introduction to using [Bioconductor package RCy3](https://bioconductor.org/packages/release/bioc/html/RCy3.html) to directly communicate with Cytoscape from R. Three use cases are demonstrated including querying existing interaction databases with a set of genes to create network, creating a correlation network using aMatReader, and a basic enrichment analysis. Workshop given at [BIOC2018](http://bioc2018.bioconductor.org/). |

| [Cancer Networks and Data](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/Cancer-networks-and-data.nb.html) | 
| :--- |
| An R Markdown Vignette that encapsulates a bioinformatics analysis of TCGA data on breast and ovarian cancer in the context of STRING networks |

| [AP-MS Network Analysis](http://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/AP-MS-network-analysis.nb.html) |
| :--- |
| Describes how to use data from an affinity purification-mass spectrometry experiment to generate relevant interaction networks, enriching the networks with information from public resources, analyzing the networks and creating effective visualizations. |

| [scNetViz: EMBL-EBI Single Cell Expression Atlas](https://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/use-case-1.nb.html)
| :--- |
| In this example, we will browse a single cell expression atlas, explore a particular dataset, perform differential expression analysis based on provided categories, generate networks from the top genes from each category, and functionally characterize and visualize the networks. |

| [scNetViz: Your Own scRNA-Seq Dataset](https://cytoscape.org/cytoscape-automation/for-scripters/R/notebooks/use-case-2.nb.html)
| :--- |
| In this example, we will import normalized scRNA-seq data and cluster assignments from local files, generate cell plots, perform differential expression analysis based on provided categories, visualize as a combined heatmap and generate networks from the top genes from each category. |


### External Links
| [Extending DEG Networks with CyTargetLinker](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/R/UseCase2/Usecase2_DEGs_Pathway_Network.Rmd) | 
| :--- |
| Extending a network of differentially expressed genes with chemical interactions from WikiPathways using the CyTargetLinker app for Cytoscape | 

| [Extending Disease Networks with CyTargetLinker](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/R/UseCase1/UseCase1_RettSyndrome_Compound_Disease_Network.Rmd) | 
| :--- |
| Extending a Rett Syndrome network with checmical interactions and disease associations using the CyTargetLinker app for Cytoscape | 

| [Pathway Analysis with WikiPathways](https://bioconductor.org/packages/release/bioc/vignettes/rWikiPathways/inst/doc/Pathway-Analysis.html) | 
| :--- |
| Covers a wide range of analytical and visualization techniques involved in a typical pathway analysis. You will be performing functional enrichment analysis on a differential gene expression dataset that compares lung cancer biopses versus normal tissue. The enrichment analysis will be performed against Gene Ontology, as an introduction to the most common type of enrichment, commonly referred to as _GO Analysis_. This will serve as the foundation for more advanced enrichment analysis against a pathway database, which is called _Pathway Analysis_. | 

## Python Notebooks

Browse the links below to view Python notebooks as rendered by GitHub...


| [Advanced Cancer Networks and Data](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/advanced-cancer-networks-and-data.ipynb) | 
| :--- |
| Python script representing a common bioinformatics workflow. |

| [Affinity Purification-mass Spectrometry Network Analysis](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/affinity-purification-mass-spectrometry.ipynb) | 
| :--- |
| This notebook describes how to use data from an affinity purification-mass spectrometry experiment to generate relevant interaction networks, enriching the networks with information from public resources, analyzing the networks and creating effective visualizations. |

| [Basic Data Visualization](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/basic-data-visualization.ipynb)
| :--- |
| Jupyter Notebook for Basic Data Visualization. |

| [Custom Graphics and Labels](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/custom-graphics-and-labels.ipynb)
| :--- |
| Jupyter Notebook for Custom Graphics and Labels. |

| [Cytoscape Ecosystem Tutorial NDEX2](https://github.com/cytoscape/cytoscape-ismb-2020/blob/master/Python/cytoscape-ecosystem-tutorial-ndex2.ipynb)
| :--- |
| The ndex2 package provides a convenient wrapper around the NDEx server API. NDEx networks are transfered in the CX (Cytoscape Exchange) format and ndex2 includes the NiceCX Python object to simplify the use of CX data. |

| [Cytoscape Ecosystem Tutorial py4cytoscape](https://github.com/cytoscape/cytoscape-ismb-2020/blob/master/Python/cytoscape-ecosystem-tutorial-py4cytoscape.ipynb)
| :--- |
| py4Cytoscape is a python package that connects python to a locally running instance of the Cytoscape desktop software via CyREST. |

| [Differentially Expressed Genes](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/differentially-expressed-genes-network-analysis.ipynb)
| :--- |
| This protocol describes a network analysis workflow in Cytoscape for a set of differentially expressed genes. Points covered: Retrieving relevant networks from public databases, Network functional enrichment analysis, Integration and visualization of experimental data, Exporting network visualizations. |

| [Filtering Networks](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/filtering-networks.ipynb)
| :--- |
| Points covered: Select a set of nodes based on node degree and attribute filters. Create a subnetwork based on selected nodes. Hide a set of nodes based on filters. |

| [Identifier Mapping](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/identifier-mapping.ipynb)
| :--- |
| This vignette will show you how to map or translate identifiers from one database (e.g., Ensembl) to another (e.g, Entrez Gene). This is a common requirement for data analysis. |

| [Importing Network From Table](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/importing-network-from-table.ipynb)
| :--- |
| In this vignette, the data table represents protein-protein interaction data from a mass-spectrometry experiment. |

| [Network Assisted Genomic Analysis](https://github.com/shfong/naga/blob/master/notebooks/tutorial.ipynb) | 
| :--- |
| Re-prioritizes significant single nucleotide polymorphisms (SNPs) to genes using network diffusion methods including random walk and heat diffusion. |

| [Network Layout](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/network-layout.ipynb) | 
| :--- |
| Cytoscape includes many automatic layout algorithms, for organizing the network visually. All available layout algorithms are listed in the Layout menu, including any layout aglorithms loaded by apps. This tutorial will describe how to apply a layout to your network, give a few examples of commonly used layout algorithms, and describe how layout algorithm parameters can be adjusted. |

| [Advanced View API](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/advanced-view-api.ipynb) |
| :--- | 
| Sample Jupyter Notebook to demonstrate how users can manipulate Cytoscape network views directly from Python code |

| [Copycat Layout via CyRest](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-copycat-example.md) |
| :--- | 
| Python notebook with instructions and sample code for calling copycat layout through Cytoscape CyREST endpoints |

| [eXamine Automation Tutorial 1](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-examine-pathway.md) |
| :--- | 
| This case study demonstrates how to use the REST API of eXamine to study an annotated module in Cytoscape |

| [eXamine Automation Tutorial 2](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-examine-karate.md) |
| :--- | 
| This case study demonstrates how to use the REST API of eXamine to study a small, annotated graph in Cytoscape |

| [Automation of the PathLinker App Paper Lovastatin Analysis](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/automation-of-the-pathLinker-app-paper-lovastatin-analysis.ipynb) |
| :--- | 
| Automation of the PathLinker App paper Lovastatin Analysis |

| [Cytoscape Reactome FI Example](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-reactomefi-example.md) |
| :--- | 
| This example demonstrates a workflow using ReactomeFIViz CyREST API to perform a comparison pathway and network analysis for TCGA BRCA (breast invasive carcinoma) and OV (ovarian serous cystadenocarcinoma) mutation data |

| [Importing Data from Tables](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/importing-data-from-tables.ipynb)
| :--- |
| Jupyter Notebook for Importing Data from Tables |

| [scNetViz: EMBL-EBI Single Cell Expression Atlas](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/scNetViz_use_case_1.ipynb)
| :--- |
| In this example, we will browse a single cell expression atlas, explore a particular dataset, perform differential expression analysis based on provided categories, generate networks from the top genes from each category, and functionally characterize and visualize the networks. |

| [scNetViz: Your Own scRNA-Seq Dataset](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/scNetViz_use_case_2.ipynb)
| :--- |
| In this example, we will import normalized scRNA-seq data and cluster assignments from local files, generate cell plots, perform differential expression analysis based on provided categories, visualize as a combined heatmap and generate networks from the top genes from each category. |

| [Saving Results](https://github.com/nrnb/gsod2019_kozo_nishida/blob/master/ipynb/Python/saving_results.ipynb)
| :--- |
| Jupyter Notebook for Saving Results |

| [WikiPathways and py4cytoscape](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/wikiPathways-and-py4cytoscape.ipynb)
| :--- |
| py4cytoscape leverages the WikiPathways API to communicate between Python and WikiPathways, allowing any pathway to be queried, interrogated and downloaded in both data and image formats.  |

| [Loading Networks](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/loading-networks.ipynb) |
| :--- | 
| Jupyter Notebook for Loading Networks |

| [Jupyter Bridge Workflow Example](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/jupyter-bridge-workflow.ipynb) |
| :--- | 
| Jupyter Notebook for Jupyter Bridge Workflow Example |

| [Jupyter Bridge Basic](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/jupyter-bridge-basic.ipynb) |
| :--- | 
| Jupyter Notebook for Jupyter Bridge Basic Tutorial |

| [WikiPathways Data Visualization Basic](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/wikipathway-data-visualization-basic.ipynb) |
| :--- | 
| WikiPathways is a database of biological pathways maintained by and for the scientific community. Each pathway model in the database is annotated with database identfiers, which can be used for computation and data visualization. This workflow describes pathway import and data visualization. |

| [WikiPathways Data Visualization Advanced](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/wikipathway-data-visualization-advanced.ipynb) |
| :--- | 
| This workflow describes how to work with multiple WikiPathways pathways in Cytoscape, specifically how to visualize multiple data points on a set of pathways of interest. This analysis assumes that we already have a list of pathways of interest. This list could come from enrichment analysis, but could also be a list of pathways of interest from prior knowledge. |

## JavaScript
[js4cytoscape](https://github.com/cytoscape/js4cytoscape): JavaScript library for calling Cytoscape Automation via CyREST


# For App Developers
## Java
### [Adding Automation to Existing Apps](./App-Developers:-Adding-Automation-to-Existing-Apps)
How to add Automation to an App you already maintain
### [Building CI Responses](./Building-CI-Responses) 
How to build CI Responses for your Automation Functions.
### [Exercising Your App](./App-Developers:-Exercising-Your-App)
How to access an app's automation features from clients, web browsers, and the Swagger UI
### [Sample Apps](./../tree/master/for-app-developers)
A collection of sample Apps that implement Cytoscape Automation

## Testing
### [Using Scripting to Test Your App](./App-Developers:-Using-Scripting-to-Test-Your-App)
How to write integration tests in a scripting language to test your App

## Best Practices
### [Cytoscape Function Best Practices](./App-Developers:-Cytoscape-Function-Best-Practices)
... to follow when implementing Cytoscape Functions via JAX-RS
### [Swagger Best Practices](./App-Developers:-Swagger-Best-Practices)
... to follow when documenting automation functions
### [Cytoscape Command Best Practices](./App-Developers:-Cytoscape-Command-Best-Practices)
... to follow when implementing Cytoscape Commands

## Web developers
### [Adding Automation to Web Pages](./App-Developers:-Adding-Automation-to-Web-Pages)
How to add Automation to web page

# Join the Community
### Sharing
Please feel free to use, share, copy or adapt any of the materials you find here. They are all implicitly published under the CC0 waiver for maximum reuse potential.

### Questions
Contact [Cytoscape Help Desk](https://groups.google.com/forum/#!forum/cytoscape-helpdesk) with any questions about Cytoscape usage. 

### Issues
To report any issues with the tutorial content, click "Issues" above and open a new issue.

```Note to repository maintainers: Please *DO NOT* move this page ... the Cytoscape Automation paper refers directly to it.```