[[Home]] > **Superposition**

# Superposition documentation

A weekly process generates superposed UniProt segments for the whole PDB archive. These superpositions are made available on the [aggregated views of proteins](https://pdbe-kb.org/proteins), where clustered, superposed PDB chains can be displayed using the interactive 3D molecular viewer, [Mol*](https://github.com/PDBeurope/pdbe-molstar/wiki).

This page describes the process of superposing and clustering the PDB chains and provides examples of the data visualisation.

## Background

### What is a segment?

A segment is a UniProt sequence region that maps to one or more overlapping PDB structural chains. Each segment has ‘start’ and ‘end’ values based on its UniProt sequence numbering. A segment can be discontinuous, as a PDB chain can map to discontinuous regions of a UniProt sequence. To illustrate visually, the image below highlights three different segments of a protein.

![segment explanation](https://www.ebi.ac.uk/pdbe/pdbe-kb/static/docs/superposition/sup_1.jpg)
#### Above: A ProtVista component showing three different segments in a protein.

### How are segments derived?
Segments are derived by computing a pairwise dissimilarity matrix of overlaps between PDB chains. The score for each pair of PDB chains is denoted by 1-Jaccard_score, where Jaccard score is the number of common residues divided by the number of residues in the union of the two chains. PDB chains are then clustered into a hierarchical tree and collated into segments based on a cutoff score.

### What is a cluster?
A cluster is a collection of individual chains within each segment that, upon structural alignment, fits within an acceptable range of a similarity score. In other words, clusters are groups of protein chains predicted to be in the same conformational state, based on model coordinates

Similarity scores are computed by calculating the CA distance between each residue per chain in the segment, creating a matrix of distances. For example, if a segment has 5 chains, each with exactly 150 residues, 5 CA distance matrices (CDMs) of dimension 150*150 are produced. Chain-chain comparisons are made by computing the absolute difference between elements in the two chains' CDMs, creating a distance-difference matrix (DDM). Finally, we compute a score by summating the upper triangle of each unique DDM. To account for possible gaps in the DDMs, caused by a lack of residue coordinates, these scores are multiplied by a value between 0-1, where 1 represents the absence of any gaps. In summary, low scores represent chains with high structural similarity.

To cater for the potential difference in protein chain length within a segment, the Q-score (a geometrical measure of structural similarity) was chosen as it considers both alignment length and RMSD value when measuring the alignment results ([Krissinel & Henrick, 2004](https://journals.iucr.org/d/issues/2004/12/01/ba5056/index.html)). Q-score is a more objective indicator of the quality of alignment than RMSD and N align alone. The Q-score varies between 0 (for completely dissimilar structures) and 1 (identical structures).

### How are clusters derived?
All structural chains within a segment were aligned in 3D space using [GESAMT](https://www.ccp4.ac.uk/html/gesamt.html). Since 19th September 2022, GESAMT is only used for superimposing chains and is not required for clustering. The average-linkage clustering algorithm (UPGMA) is used to cluster the scores for each pair of chains in the segment. A fixed cutoff value of 70 % of the parent node's score (e.g. cutoff for segment with parent node at 2100 Angstroms is 1470 Angstroms) is applied to separate the chains into clusters.

## Example
A good example to illustrate structural clusters is protein P21980 (link), which has a single segment mapped to 19 different PDB chains.

![example of mapped structures](https://www.ebi.ac.uk/pdbe/pdbe-kb/static/docs/superposition/sup_2.jpg)
#### Above: Some of the structures mapped to P21980 contain unobserved regions (the grey gaps between the blue regions). Due to the clustering of overlapping regions into a segment, all of the chains for this protein fall into one segment.

The PDB chains were structurally aligned using GESAMT and the pairwise CA distance-based similarity were used to cluster the chains, illustrated by this dendrogram:

<img src="http://ftp.ebi.ac.uk/pub/databases/pdbe-kb/superposition/P/P21980/segment1_dendogram.png" alt="dendrogram example" width="500"/>

#### Above: A dendrogram showing the clustering for protein P21980

At the time of writing, this example shows that the segment can be clustered into two conformations, one containing four chains (green in Image 3), and another containing 15 (red in Image 3). This simply denotes that these two clusters are divergent enough based on the CA distance-based similarity scores between contained chains. 

Each week, the clustering results are updated if newly deposited structures (or revised models) are published to the PDB. This can sometimes change the clustering results if new structure are considerably different in structure, potentially illuminating new states to the protein's conformational landscape!

## Clusters seen on Mol*
The 3D viewer (Mol*) on PDBe-KB protein page shows the superposition per cluster. Each cluster has one representative chain, chosen based on the model quality, resolution, observed residues ratio and UniProt sequence coverage.

![cluster example](https://www.ebi.ac.uk/pdbe/pdbe-kb/static/docs/superposition/sup_4.jpg)

![clusters in Mol*](https://www.ebi.ac.uk/pdbe/pdbe-kb/static/docs/superposition/sup_5.jpg)
#### Above: Clusters as seen on Mol*. The 3D viewer shows the superposition of representatives of each cluster on the first page load.