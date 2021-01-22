[[Home]] > [[PDBe-KB Annotations]] > **canSAR**

# canSAR

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/canSAR/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/canSAR/)

### What is the URL of the data resource/software? 
[https://cansarblack.icr.ac.uk/](https://cansarblack.icr.ac.uk/)

### Who is the owner of the data resource/software?
‪Bissan Al-Lazikani 

### What are the annotations provided?
structure-based ligand-ability assessment

### How regularly are these annotations updated?
Quarterly

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
0/1 score provided. 0 not ligandable cavity. 1 ligandable cavity

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
None

### Is there a "confidence_level" provided? How is it decided?
None

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
None

### How are these annotations collected/generated?
We collect structures from PDB every week. We split them in a single chain. We detect a max of 10 pockets for each chain. We calculate ~30 physicochemical properties on every single cavity. A machine learning approach is then used to classify cavities as ligand able or not.

