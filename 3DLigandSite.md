[[Home]] > [[PDBe-KB Annotations]] > **3DLigandSite**

# 3DLigandSite

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/3DLigandSite/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/3DLigandSite/)

### What is the URL of the data resource/software? 
[http://www.sbg.bio.ic.ac.uk/~3dligandsite/](http://www.sbg.bio.ic.ac.uk/~3dligandsite/)

### Who is the owner of the data resource/software?
Mark Wass

### What are the annotations provided?
predicted binding site residues

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
The raw score is a probability value that a given position is a ligand-binding site

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
None

### Is there a "confidence_level" provided? How is it decided?
Only high confidence annotations are deposited

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
We have previously benchmarked on existing publicly available datasets including CASP targets

### How are these annotations collected/generated?
3DLigandSite is a structure-based method for predicting small molecule binding sites in proteins. Users submit a protein sequence, the 3D structure of the protein is initially modelled using Phyre2. This structural model is used to identify related structures in the protein databank that have ligands bound to them. These are used as a template to predict binding sites in the query protein

