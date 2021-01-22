[[Home]] > [[PDBe-KB Annotations]] > **MolMeDB**

# MolMeDB

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
Not yet available

### What is the URL of the data resource/software? 
[https://molmedb.upol.cz/](https://molmedb.upol.cz/)

### Who is the owner of the data resource/software?
Karel Berka

### What are the annotations provided?
membrane-drugs interaction data about for small molecules - e.g. ligands

### How regularly are these annotations updated?
Monthly

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
yes - logPerm for permeability measurements, logK for partition coefficients, Ki for inhibition constants (in case of transporters), ... 

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
in some cases, where we were able to gather it, we do provide standard error range

### Is there a "confidence_level" provided? How is it decided?
not yet, but it is planned

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
not provided

### How are these annotations collected/generated?
some data are calculated by either QM or MD simulations, or experimental data are taken from literature. 

