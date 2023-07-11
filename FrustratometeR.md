[[Home]] > [[PDBe-KB Annotations]] > **FrustratometeR**

# FrustratometeR

This page describes the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/FrustratometeR/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/FrustratometeR/)

### What is the URL of the data resource/software? 
[http://frustratometer.qb.fcen.uba.ar/](http://frustratometer.qb.fcen.uba.ar/)

### Who is the owner of the data resource/software?
Gonzalo Parra, Diego Ferreiro

### What are the annotations provided?
We provided the difference in frustration between wild type proteins and the one obtained from single point mutants models. 

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
Local frustration typically is in the -4, +4 range. The Frustration index is a Z-score (expressed in standard deviation units) between the energy of the native structure and the mean energy of 2000 decoys where the identity and/or the solvent accessibility of the targeted position are perturbed. The more negative the Frustration is, it means that the energy at a given residue is not optimal and therefore it might have functional consequences. The more positive the Frustration is, the more optimized the local energetics is and therefore that residue contributes positively to local stability. 

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
No

### Is there a "confidence_level" provided? How is it decided?
No

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
There is no benchmark dataset. The original algorithm was described and tested in the following publication: https://www.pnas.org/doi/abs/10.1073/pnas.0709915104

### How are these annotations collected/generated?
The local frustration value is calculated for the native structure. Then, a mutation is generated at the sequence level and the structure modelled with modeller. Local frustration is calculated on the modelled structure. The difference between the local frustration of the wild type residue (F_wt) and the same residue in the modelled structure (F_mut) is calculated as DeltaFrust=F_wt-Fmut