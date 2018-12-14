<img src="https://github.com/cytoscape/cytoscape-automation/blob/master/Cytoscape_3_automation_1000.png" width="350">

[Cytoscape](http://www.cytoscape.org/) is an open source bioinformatics platform for visualizing molecular interaction networks and integrating these with expression profiles and other high throughput data sets. This wiki contains supporting documentation for Cytoscape Automation scripters and developers.

Resources are organized into categories below, leveraging R and Python libraries:
 * [RCy3 package](https://bioconductor.org/packages/release/bioc/html/RCy3.html)
 * [py2cytoscape utility](https://py2cytoscape.readthedocs.io/en/latest/)

For tutorial examples, check out the **[collection of tutorial presentations and protocols](https://github.com/cytoscape/cytoscape-tutorials/wiki)**.

# Getting Started
| <img src="https://github.com/cytoscape/cytoscape-tutorials/blob/gh-pages/assets/images/font-awesome_4-7-0_map-marker_50_0_f17605_none.png" width="40"/>[Getting Started with Automation in R](https://cytoscape.github.io/cytoscape-tutorials/presentations/modules/prep-advanced-automation/index.html#/) | 
| :--- |
| Step-wise installation instructions leading to RCy3 vignettes |

Additional recommended resources for getting started include [Understanding Automation](./Trying-Automation) and the [FAQ](https://docs.google.com/document/d/1QTrT-9ylhI4OX5DkauMo2ujLIqeg3WDUDwl77KLtfVY/edit#).

# [For Script Writers](#scripts)
| [R scripts](#r-scripts) | [Python scripts](#python-scripts) | [JavaScript](#javascript) | 
| :---: | :---: | :---: |
| ![R scripts](https://github.com/cytoscape/cytoscape-automation/blob/master/font-mfizz_2-3_script_70_0_f17605_none.png "R scripts") | ![Python scripts](https://github.com/cytoscape/cytoscape-automation/blob/master/devicons_1-8-0_python_70_0_f17605_none.png "Python scripts") | ![JavaScript](https://github.com/cytoscape/cytoscape-automation/blob/master/ionicons_2-0-1_social-javascript_70_0_f17605_none.png "JavaScript") |
| Collection of sample scripts using the [RCy3 package](https://bioconductor.org/packages/release/bioc/html/RCy3.html) | Collection of scripts using [py2cytoscape utility](https://py2cytoscape.readthedocs.io/en/latest/) | A basic sample script to automate a Cytoscape workflow using cyRest and node.js | 

# [For App Developers](#for-app-developers-1)
| [Java](#java) | [Testing](#testing) | [Best practices](#best-practices) | [Web](#web-developers) |
| :---: | :---: | :---: | :---: |
| ![Java](https://github.com/cytoscape/cytoscape-automation/blob/master/devicons_1-8-0_java_70_0_f17605_none.png "Java") | ![Testing](https://github.com/cytoscape/cytoscape-automation/blob/master/icomoon-free_2014-12-23_clipboard_70_0_f17605_none.png "Testing") | ![Best practices](https://github.com/cytoscape/cytoscape-automation/blob/master/ionicons_2-0-1_checkmark-round_70_0_f17605_none.png "Best practices") | ![Web](https://github.com/cytoscape/cytoscape-automation/blob/master/ligature-symbols_2-11-0_web_70_0_f17605_none.png "web") |
| Automation in Java App Development | Using Automation to Test your app | Best practices | How to add Automation to web page |

# Scripts
## R scripts
| [Overview of RCy3](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Overview-of-RCy3.html) | 
| :--- |
| An R Markdown Vignette introducing RCy3 |

| [Importing Data](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Importing-data.html) | 
| :--- |
| An R Markdown Vignette describing data import |

| [Network functions and visualization](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Network-functions-and-visualization.html) | 
| :--- |
| Network functions and visualization |

| [Group nodes](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Group-nodes.html) | 
| :--- |
| Group nodes |

| [Custom Graphics and Labels](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Custom-Graphics.html) | 
| :--- |
| Custom Graphics and Labels |

| [Advanced cancer networks and data](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Cancer-networks-and-data.html) | 
| :--- |
| An R Markdown Vignette that encapsulates a common bioinformatics workflow |

| [Advanced human network analysis](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/advanced-human-network-analysis.R) | 
| :--- |
| Basic workflow to import and annotate human interactome data set | 

| [Advanced structure based visualization](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/advanced-structure-based-viz.R) | 
| :--- |
| Graph-Structure-Aware Visualization | 

| [Finding essential genes with CyTargetLinker](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/app-cytargetlinker-essential-genes.md) | 
| :--- |
| Finding essential genes with CyTargetLinker | 

| [idmapper vignette](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Identifier-mapping.html) | 
| :--- |
| Translate identifiers from one database to another using idmapper | 

| [KEGGscape](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/app-keggscape.md) | 
| :--- |
| Automation with KEGGscape app | 

| [Cytoscape and NDEx](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Cytoscape-and-NDEx.html) | 
| :--- |
| Cytoscape and NDEx | 

| [rWikiPathways and RCy3](https://bioconductor.org/packages/release/bioc/vignettes/rWikiPathways/inst/doc/rWikiPathways-and-RCy3.html) | 
| :--- |
| rWikiPathways and RCy3 | 

| [Basic fundamentals](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/basic-fundamentals.Rmd) | 
| :--- |
| Introduction to cyREST using R | 

| [Working with igraph](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Cytoscape-and-iGraph.html) | 
| :--- |
| Working with igraph | 

| [Working with graphNEL](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Cytoscape-and-graphNEL.html) | 
| :--- |
| Working with graphNEL | 

| [Visual Styles](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/basic-visual-styles.Rmd) | 
| :--- |
| Visual Styles | 

| [Cytoscape - R connection test](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/check-cytoscape-connection.R) | 
| :--- |
| This script will show you how to connect to Cytoscape from R using CyREST | 

| [Check library installation](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/check-library-installation.R) | 
| :--- |
| This script will load the appropriate libraries and ensure they are functional | 

| [Upgrading existing scripts](http://bioconductor.org/packages/release/bioc/vignettes/RCy3/inst/doc/Upgrading-existing-scripts.html) | 
| :--- |
| Upgrading existing scripts | 

| [Utility functions](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/utility-functions.R) | 
| :--- |
| Utility functions | 

| [Utility tests](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/utility-tests.R) | 
| :--- |
| Utility tests |

| [Using Rcy3 ](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/R/bioc2018_Rcy3_intro/230_Isserlin_RCy3_intro.Rmd) |
| :--- |
| Introduction to using [Bioconductor package RCy3](https://bioconductor.org/packages/release/bioc/html/RCy3.html) to directly communicate with Cytoscape from R. Three use cases are demonstrated including querying existing interaction databases with a set of genes to create network, creating a correlation network using aMatReader, and a basic enrichment analysis. Workshop given at [BIOC2018](http://bioc2018.bioconductor.org/). |


## Python Scripts
| [Advanced cancer networks and data](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/advanced-cancer-networks-and-data.ipynb) | 
| :--- |
| Python script representing a common bioinformatics workflow. |

| [Advanced View API](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/advanced-view-api.ipynb) |
| :--- | 
| Sample Jupyter Notebook to demonstrate how users can manipulate Cytoscape network views directly from Python code |

| [Copycat layout via CyRest](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-copycat-example.md) |
| :--- | 
| Python notebook with instructions and sample code for calling copycat layout through Cytoscape CyREST endpoints |

| [eXamine Automation Tutorial 1](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-examine-pathway.md) |
| :--- | 
| This case study demonstrates how to use the REST API of eXamine to study an annotated module in Cytoscape |

| [eXamine Automation Tutorial 2](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-examine-karate.md) |
| :--- | 
| This case study demonstrates how to use the REST API of eXamine to study a small, annotated graph in Cytoscape |

| [Automation of the PathLinker App paper Lovastatin Analysis](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-pathlinker-levostatin.md) |
| :--- | 
| Automation of the PathLinker App paper Lovastatin Analysis |

| [Use Case for "Automating the PathLinker App for Cytoscape" - F1000, 2018](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-pathlinker-simple.md) |
| :--- | 
| Use Case for "Automating the PathLinker App for Cytoscape" - F1000, 2018 |

| [Cytoscape Reactome FI Example](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/app-reactomefi-example.md) |
| :--- | 
| This example demonstrates a workflow using ReactomeFIViz CyREST API to perform a comparison pathway and network analysis for TCGA BRCA (breast invasive carcinoma) and OV (ovarian serous cystadenocarcinoma) mutation data |

| [Basic features demo](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/basic-feature-demos.ipynb) |
| :--- | 
| Basic features demo |

| [Basic fundamentals](https://github.com/cytoscape/cytoscape-automation/blob/master/for-scripters/Python/basic-fundamentals.ipynb) |
| :--- | 
| Basic fundamentals |

## JavaScript
| [JavaScript basic workflow](https://github.com/cytoscape/cytoscape-automation/tree/master/for-scripters/JavaScript/basic-workflow) | 
| :--- |
| A basic sample script to automate a Cytoscape workflow using cyRest and node.js | 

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