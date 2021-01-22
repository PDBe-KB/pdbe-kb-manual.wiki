[[Home]] > [[PDBe-KB Annotations]] > **Missense3D**

# Missense3D

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/Missense3D/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/Missense3D/)

### What is the URL of the data resource/software? 
[http://www.sbg.bio.ic.ac.uk/~missense3d/](http://www.sbg.bio.ic.ac.uk/~missense3d/)

### Who is the owner of the data resource/software?
Prof Michael Sternberg & Dr Alessia David 

### What are the annotations provided?
Missense3D provides a prediction of the effect of an amino acid substitution on the 3D protein structure, e.g. steric clash or disruption of a salt bridge 

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
Missense3D provides only qualitatively predictions. An amino acid is, therefore, predicted either benign or damaging

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
None

### Is there a "confidence_level" provided? How is it decided?
None

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
Missense3D was benchmarked using two large datasets of experimental structures  (606 and 855 PDBs) and on a dataset of 1,052 3Dmodels. All data and results are available at [http://www.sbg.bio.ic.ac.uk/~missense3d/dataset.html](http://www.sbg.bio.ic.ac.uk/~missense3d/dataset.html)

### How are these annotations collected/generated?
"The experimental structures used to derive predictions are obtained from PDB. If multiple 3D structures are available, the one with the lowest resolution is chosen for the analysis. For each amino acid substitution, Missense3D builds a 3D mutant structure and compares this with the wild type structure. The software evaluates if one or more of the following structural features is introduced by the amino acid change: breakage of a disulphide bond, hydrogen bond or salt bridge, introduction of a proline or a hydrophilic residue or a charge in a buried amino acid, steric clash, charge switch or loss of charge in a buried residue, introduction of a residue with disallowed phi/psi angles, or change in secondary structure. 
If one or more of these features is detected, the variant is predicted to be damaging. "

