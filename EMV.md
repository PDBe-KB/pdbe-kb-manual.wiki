[[Home]] > [[PDBe-KB Annotations]] > **EMV**

# cryo-Electron Microscopy Validations Service (EMVS)

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
Not yet available

### What is the URL of the data resource/software? 
[https://3dbionotes.cnb.csic.es/emv/](https://3dbionotes.cnb.csic.es/emv/)

### Who is the owner of the data resource/software?
Jose Maria Carazo

### What are the annotations provided?
Different quality and validation scores about cryo-Electron Microscopy maps and their corresponding atomic models.

### How regularly are these annotations updated?
Weekly

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
Every method used to validate the volumes result in a different range of values and most are unitless (a dimensionless quantity).

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
No

### Is there a "confidence_level" provided? How is it decided?
No

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
No

### How are these annotations collected/generated?
We apply different validation methods, currently: DeepRes, MonoRes, LocalRes, Map-Q, Fsc-Q to the cryo-EM volume maps and their corresponding atomic models.

