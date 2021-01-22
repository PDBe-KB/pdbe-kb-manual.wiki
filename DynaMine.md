[[Home]] > [[PDBe-KB Annotations]] > **DynaMine**

# DynaMine

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/DynaMine/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/DynaMine/)

### What is the URL of the data resource/software? 
[http://www.dynamine.ibsquare.be/](http://www.dynamine.ibsquare.be/)

### Who is the owner of the data resource/software?
Wim Vranken

### What are the annotations provided?
Sequence-based predictions of protein flexibility

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
The per-residue values are between 1.0 and 0.0 for globular proteins. Values above 0.80 indicate that this residue is highly likely to be rigid (in a well-defined conformation), values below 0.69 that this residue is highly likely to be flexible (highly dynamic, many conformations). Values between 0.80 and 0.69 indicate that the behaviour of this residue is highly context-dependent - it will be rigid in some environments (e.g. when encountering the right binding partner or when a well-defined intraprotein secondary structure element is present), flexible in others.

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
No, there is as yet no confidence score.

### Is there a "confidence_level" provided? How is it decided?
No, there is as yet no confidence level.

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
The benchmark set consists of per-residue S2 order parameters for the backbone NH, as estimated from NMR chemical shift data using the Random Coil Index (RCI) software. I can make these available. 

### How are these annotations collected/generated?
The benchmark is generated from the BioMagResBank, and contains only proteins studied by solution NMR within certain environmental parameters (e.g. pH between 5.0-7.0) and with sufficient chemical shift data for 1H, 15N and 13C atoms available.

