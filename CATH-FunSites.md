[[Home]] > [[PDBe-KB Annotations]] > **CATH-FunSites**

# CATH-FunSites

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/cath-funsites/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/cath-funsites/)

### What is the URL of the data resource/software? 
[http://www.cathdb.info/](http://www.cathdb.info/)

### Who is the owner of the data resource/software?
Prof. Christine Orengo

### What are the annotations provided?
Predicted functional sites based on highly conserved residues in CATH functional families

### How regularly are these annotations updated?
Annually

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
"Each residue is associated with a scorecons value [1]. Scorecons is used to determine the information content of each MSA according to the diversity of positions (DOPs) score, which also provides the degree of conservation of each position in the alignment. Each column in an MSA has a conservation score calculated between 0 (i.e. completely unconserved) and 1 (i.e. completely conserved).

[1] Valdar W.S.J.. Scoring residue conservation. Proteins. 2002; 48:227–241."

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
For the functional site prediction, the scorecons value is provided which ranges between 0 and 1. The higher the value greater is the probability of the residue to be conserved and hence functionally important. 

### Is there a "confidence_level" provided? How is it decided?
None

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
[https://github.com/UCL/cath-funsite-predictor](https://github.com/UCL/cath-funsite-predictor)

### How are these annotations collected/generated?
"CATH provides protein domain data in 4 classification - class, architecture, topology and homologous superfamily. Each superfamily is also broken down into FunFams based on functional similarity using the GeMMA (Genome Modelling and Model Annotation) algorithm [2] and FunFHMMer [3]. GeMMA is an agglomerative hierarchical clustering algorithm which iteratively groups sets of domains based on the similarity of their sequence profiles to create a tree of hierarchical relationships. This is followed by using FunFHMMER to optimally partition the resulting superfamily clustering tree. The method uses conservation patterns within and between cluster sequence alignments such as specificity-determining positions in order to decide the optimal cut of the superfamily tree to distinguish between clusters that are likely to share the same function and vice-versa.
The functional sites are predicted for each of the FunFam using high scorecons value.

[2] Lee D.A., Rentzsch R., Orengo C.. GeMMA: functional subfamily classification within superfamilies of predicted protein structural domains. Nucleic Acids Res. 2010; 38:720–737.
[3] Das S., Lee D., Sillitoe I., Dawson N.L., Lees J.G., Orengo C.A.. Functional classification of CATH superfamilies: a domain-based approach for protein function annotation. Bioinformatics. 2015; 31:3460–3467."

