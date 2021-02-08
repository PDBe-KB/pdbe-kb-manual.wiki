[[Home]] > [[PDBe-KB Annotations]] > **ELM**

# ELM

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
Not yet available.

### What is the URL of the data resource/software? 
[http://elm.eu.org/](http://elm.eu.org/)

### Who is the owner of the data resource/software?
Toby Gibson

### What are the annotations provided?
The resource provides information on Eukaryotic Linear Motifs (ELMs) or Short Linear Motifs (SLiMs) and is the oldest and largest collection of this data. The entries in database are organised into motif classes that fall under six categories - Cleavage (CLV), Degradation (DEG), Docking (DOC), Ligand binding (LIG), Post-translational modification (MOD) and Targeting (TRG). Each motif class can have several instances where the given motif is present. High quality manually annotated information for instances is annotated by the curators and can be accessed interactively in addition to downloading whole data in flat files.

### How regularly are these annotations updated?
Monthly

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
We do not provide any raw score as the data is manually annotated.

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
Confidence assessment is provided at three levels while curating: True Positive (TP), True Negative (TN), False Positive (FP), and Unknown (U) category. Motifs in Unknown category should be evaluated carefully.

### Is there a "confidence_level" provided? How is it decided?
The reliability assessment could be considered as confidence level. They are provided for each annotated phosphosite in the resource. The levels are decided based on the quality of available evidence as well by the curator while doing manual annotation. It is divided in three levels - Certain, Likely and Unlikely where Certain is the highest and unlikely is the lowest.

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
ELM is a high quality manually annotated resource and data from ELM is widely used for benchmarking purposes.

### How are these annotations collected/generated?
Annotators read the literature, extract evidence, assay details, methods used for the experimental characterization, interacting partners and several such aspects to provide information on the motif quality. The curation also involves analyses such as visualizing structures, perform multiples sequence alignments for the motif, assess its conservation and accessibility with several of our partner tools. Extensive detail of the annotation pipeline followed in ELM curation is provided in this reference [Methods Mol. Biol. 2141:73-102]

