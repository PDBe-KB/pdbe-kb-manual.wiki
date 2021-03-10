[[Home]] > [[PDBe-KB Annotations]] > **SKEMPI**

# SKEMPI2

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
Not yet available

### What is the URL of the data resource/software? 
[https://life.bsc.es/pid/skempi2/](https://life.bsc.es/pid/skempi2/)

### Who is the owner of the data resource/software?
Juan Fernández-Recio, Iain H Moal

### What are the annotations provided?
Binding free energy changes upon mutation for structurally resolved protein-protein interactions, including changes in kinetics, as well as enthalpy and entropy changes for a subset of mutations. 

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
Scores provided are: wild-type and mutant affinities (KD) (units: M), the temperature at which the experiment is performed (T) (units: K), and, when available, the association rate (⁠kon) (units: M−1s−1⁠), dissociation rate (⁠koff) (units: s−1⁠), enthalpy (⁠ΔH) (units: kcal.mol−1⁠) and entropy (⁠ΔS) (units: cal.mol−1.K−1⁠).

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
No (the data provided are experimental values directly taken from literature)

### Is there a "confidence_level" provided? How is it decided?
No (the data provided are experimental values directly taken from literature)

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
The database itself is a benchmarking dataset, since it compiles experimental values that can be used to test predictors for binding affinity changes upon mutation.

### How are these annotations collected/generated?
Each entry was found in the literature and manually vetted. To ensure quality, a number of stringent checks were applied. Firstly, we ensured that the structure and the paper reporting the affinities refer to the same protein in the same species, and that structural and affinity data matched in terms of cofactors, ancillary chains and post-translational modifications. Where the full-length protein was not used, we checked to ensure that the fragment in the crystal structure matched that for which affinities are reported. Once the checks are passed, the data is collected. For cases where multiple PDB entries are available, the higher resolution structure is chosen. Where affinities or kinetic or thermodynamic parameters are reported in different units, these are converted to the units specified above. 

