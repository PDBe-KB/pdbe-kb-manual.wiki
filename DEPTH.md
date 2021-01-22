[[Home]] > [[PDBe-KB Annotations]] > **DEPTH**

# DEPTH

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/COSPI-Depth/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/COSPI-Depth/)

### What is the URL of the data resource/software? 
[http://cospi.iiserpune.ac.in/depth](http://cospi.iiserpune.ac.in/depth)

### Who is the owner of the data resource/software?
M.S. Madhusudhan

### What are the annotations provided?
Amino acid depths. 

### How regularly are these annotations updated?
Weekly

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
The average distance of every amino acid residue(average over all atoms) from bulk water. This score is an average of many (default 25) solvation trials and is reported in nanometres.

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
DEPTH is calculated data (as opposed to predicted) and so confidence has no utility here/

### Is there a "confidence_level" provided? How is it decided?
DEPTH is calculated data (as opposed to predicted) and so confidence has no utility here.

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
There is no benchmarking dataset as it is calculated value.

### How are these annotations collected/generated?
Our inhouse DEPTH tool is used to calculate the data from the whole PDB database. PDB files get updated every week so we need to generate data weekly

