[[Home]] > [[PDBe-KB Annotations]] > **P2rank**

# P2rank

This page provides a description of the annotations provided by this [PDBe-KB Consortium Member](https://www.ebi.ac.uk/pdbe/pdbe-kb/partners). These annotations are available via [public FTP](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/), from the [PDBe graph database](https://www.ebi.ac.uk/pdbe/pdbe-kb/schema), the [PDBe graph API](https://www.ebi.ac.uk/pdbe/graph-api/pdbe_doc/), and on the [PDBe-KB aggregated views of proteins](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins).

***

## Basic Information

### What is the FTP URL of the provided annotations (JSON format)?
[ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/P2rank/](ftp://ftp.ebi.ac.uk/pub/databases/pdbe-kb/annotations/P2rank/)

### What is the URL of the data resource/software? 
[https://www.p2rank.cz](https://www.p2rank.cz)

### Who is the owner of the data resource/software?
Charles University

### What are the annotations provided?
Predicted protein-ligand binding sites.

### How regularly are these annotations updated?
Monthly

***

## Description of the data


### Is there a "raw_score" provided? How to interpret it? Does it have a value range? Does it have a unit?
The raw score of the residue is a non-negative value calculated from predicted "ligandability" scores of neighboring points on the solvent accessible surface.  The only valid interpretation is that residues with higher scores should have a higher chance to be ligand binding.

### Is there a "confidence_score" provided? How to interpret it? Does it have a value range?
Our algorithm by design does not produce true confidence score/levels that are orthogonal to the raw score. Instead, in the 'confidence score' field we provide calibrated probability-like score P that has values from the range [0,1]. It is transformed from raw score by a non-linear monotonous transformer that was calibrated on a large dataset (HOLO4K). The interpretation is close to the statement: ""probability that residue with the given score is true (binding) residue (based on the observations on the calibration dataset)"", however, it should not be considered a true probability in the mathematical sense.
It should be noted that P2Rank is a pocket centric method and pockets are calculated from aggregating points on the solvent-accessible surface, bypassing residues completely. Consequently, scores/""probabilities"" associated with the whole pockets are more meaningful. Residue scores are calculated post-hoc (after pocket prediction) and are not inherited from pockets. For example, there can be a residue with a low score that is part of a pocket with a high score.
"

### Is there a "confidence_level" provided? How is it decided?
The confidence levels are set arbitrary so that reasonable number of true active sites reaches high confidence threshold.

### Are there benchmarking datasets? Are they available publicly? If yes, what is the URL?
The method was benchmarked on multiple datasets, mainly the COACH [1,2] and HOLO4K datasets: 
[https://github.com/rdk/p2rank-datasets](https://github.com/rdk/p2rank-datasets)

### How are these annotations collected/generated?
The method of annotation is based on supervised machine learning. We use a model which is able to determine for a point on the solvent accessible surface (SAS) which physicochemical and structural features are associated with ligand binding. To label an yet unseen protein, P2Rank generates SAS points, uses the model to obtain ligandability score, filters out points with low score and clusters the rest to form the resulting pockets. Finally, residues are labeled as binding if they are parts of the predicted pocket.

