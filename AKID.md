[[Home]] > [[PDBe-KB Annotations]] > **AKID**

# AKID

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/AKID/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/AKID/)

### What is the URL of the data resource/software? 
[http://akid.bio.uniroma2.it/](http://akid.bio.uniroma2.it/)

### Who is the owner of the data resource/software?
Manuela  Helmer Citterich

### What are the annotations provided?
Kinase domain detection and kinase-specific phosphorylations for Eukaryotic proteomes

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
Raw score is provided, it is the raw output score of the deep neural network and does not have a unit.

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
Confidence intervals for the output score are provided

### Is there a "confidence_level" provided? How is it decided?
Confidence range have been selected for maximizing different statistics.

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
Data for benchmarking is publicly available at [https://www.phosphosite.org](https://www.phosphosite.org). This data is also available as Supplementary Table in the paper associated to AKID.

### How are these annotations collected/generated?
The benchmarking dataset is composed of 6654 kinase-specific phosphorylations, publicly available, collected from PhosphoSitePlus plus an equal number of negative random kinase-target interactions.

