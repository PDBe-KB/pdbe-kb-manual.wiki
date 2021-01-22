[[Home]] > [[PDBe-KB Annotations]] > **EFoldMine**

# EFoldMine

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/DynaMine/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/DynaMine/) (Note: both DynaMine and EFoldMine annotations are in the same JSON files)

### What is the URL of the data resource/software? 
[http://bio2byte.be/disomine/](http://bio2byte.be/disomine/)

### Who is the owner of the data resource/software?
Wim Vranken

### What are the annotations provided?
Sequence-based predictions of the residues that start to fold independently in proteins

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
The per-residue scores are between 0.0 (highly unlikely to be early folding) and 1.0 (highly likely to be early folding). The cutoff value that gives optimal classification between non-early folding and early folding is 0.169.

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
No confidence score is available, but the score itself is probabilistic

### Is there a "confidence_level" provided? How is it decided?
No confidence level is available

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
The benchmark data comes from the Start2Fold database; they are available at [http://bio2byte.be/start2fold/](http://bio2byte.be/start2fold/)

### How are these annotations collected/generated?
The data was extracted from literature based on NMR Hydrogen-Deuterium eXchange (HDX) experiments, see the Start2Fold database

