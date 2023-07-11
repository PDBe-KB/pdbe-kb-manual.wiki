# **Changelog**: Enhancement of Monomeric Protein Conformational State Clustering and Superposition

## 13th July 2023
- Improved management of UniProt accessions with numerous corresponding PDB entries, which were previously causing memory or runtime issues by serialising matrix objects (saved to disk) and storing only references to them in memory. This reduced memory usage below 1 GB for clustering.
- Implemented parallel computation for resource-intensive linear algebra operations, utilising ten threads in the production environment.
- Introduced a selective recomputation process for only new and updated PDB entries, significantly reducing runtime.
- Refactored the codebase to separate dendrogram rendering from the clustering process to tackle memory leak issues.
- Devised strategies to handle the limitations of GESAMT in superposing certain protein chains. Retry with SSM if GESAMT fails; the process continues to cluster chains into conformational states regardless of superposition success.
- Corrected mislabeled segment definitions and integrated shorter segments into larger ones when the latter entirely encompasses the former.
- Migrated the clustering repository from GitLab to GitHub, making the clustering code open source under the Apache-2.0 license.
- Introduced an instructional notebook in the repository to aid users and planned to make the clustering package available as a PyPi application.
- Upgraded the clustering process from Python3.7 to Python3.10 and enhanced logs for more insightful error reporting.

## 12th October 2022
- Shifted from the Q-score method to a new C-alpha distance-based score to determine conformational states, improving separation of structurally diverse chains between clusters. This is the GLOCON score in the new clustering process, with further details to be shared in an upcoming publication.
- Modularised the pipeline by separating the clustering process from superposition and optimised matrix storage.
- Began using updated mmCIFs for clustering and superposition, providing per-residue UniProt sequence mappings for valid chain-chain comparisons.
- Enabled the option to include UniProt's AlphaFold structure in clustering for conformational state recognition, although it is turned off by default in production.
- Developed a curated dataset of monomeric protein conformational states for benchmarking clustering improvements. This dataset is available on Kaggle and our FTP server.

## Before 17th March 2021
- Last update before the major revision to the clustering process.
