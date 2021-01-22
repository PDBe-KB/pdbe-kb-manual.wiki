[[Home]] > [[PDBe-KB Annotations]] > **KinCore**

# KinCore

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
Not yet available

### What is the URL of the data resource/software? 
[http://dunbrack.fccc.edu/kincore/](http://dunbrack.fccc.edu/kincore/)

### Who is the owner of the data resource/software?
Prof. Roland Dunbrack

### What are the annotations provided?
Conformational annotations for protein kinase structures

### How regularly are these annotations updated?
Monthly

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
None

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
None

### Is there a "confidence_level" provided? How is it decided?
None

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
There is no benchmarking in the context of this work.

### How are these annotations collected/generated?
The protein kinase structures from PDB are labelled based on the conformation of DFGmotif residues. There are two kinds of labels provided  - Spatial label (based on the location of DFG-Phe residue) and Dihedral label (based on conformations of backbone and side-chain dihedrals of DFGmotif residues). The conformation is identified by a distance cutoff criteria from pre-computed cluster centroids. Overall, there are three spatial labels subdivided into a total of eight dihedral labels. The method is described in the article: https://www.pnas.org/content/116/14/6818.abstract

