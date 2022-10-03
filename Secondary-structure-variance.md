Secondary structure variance in PDBe-KB
==

## Summary
The PDBe-KB aggregated views of proteins pages show the observed secondary structure variance per PDB residues for a specific protein of interest.

### Example page
[https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins/P62995/structures](https://www.ebi.ac.uk/pdbe/pdbe-kb/proteins/P62995/structures)

![image](https://user-images.githubusercontent.com/24314338/193550937-502d6c7c-66d5-4b3b-83f1-de34e6eac7f4.png)

## Background
The display of protein secondary structure data along a 1D sequence helps to show the structural context for protein sequences. However, this has routinely only shown discrete secondary structure for an individual protein structure. The OverProt software [1], developed by Adam Midlik and colleagues from the [Svobodová group at CEITEC](https://www.ceitec.cz/doc-rndr-radka-svobodova-ph-d/u17518), collates the secondary structure information for a population of protein structures to give the secondary structure variance.

PDBe-KB team members worked with Adam Midlik to implement the logic of the OverProt software on all PDB entries, generating secondary structure variance for each UniProt accession. Our process calculates the relative frequency of alpha-helices, beta-strands and loop regions for each observed amino acid. 

## Data display

The secondary structure variation data can be accessed on the structure page of the PDBe-KB aggregated views of proteins, displayed on the ‘secondary structure variation’ track in the ProtVista sequence viewer:

![image](https://user-images.githubusercontent.com/24314338/193552872-2103d4cb-8d86-48e2-b717-6b9d30fb93f1.png)

The secondary structure variation track displays separate rows for each of the helices (pink), strands (yellow) and loop regions (grey). This track can be expanded by clicking on the blue label on the left-hand side, displaying the three secondary structure rows as separate tracks. The intensity of the colour at each position is relative to the frequency of that secondary structure for that specific position in the protein sequence. This can therefore highlight regions that always exhibit the same secondary structure and other areas that may have a different secondary structure in other structures. Clicking on a coloured box shows a tooltip with the actual frequency values:

![image](https://user-images.githubusercontent.com/24314338/193554449-f7aa6d99-456c-418f-a94d-59bd9bcdf486.png)

## Data access

The secondary structure variation data can be directly accessed programmatically using two API endpoints. These endpoints contain all the data in JSON responses that are necessary for displaying the annotations. Both endpoints are keyed on a UniProt accession

### Secondary structure variance data
This API endpoint returns a JSON response that is simpler and easier to parse.

For example: [https://wwwdev.ebi.ac.uk/pdbe/aggregated-api/uniprot/secondary_structures/variation/P62995](https://wwwdev.ebi.ac.uk/pdbe/aggregated-api/uniprot/secondary_structures/variation/P62995)

### Secondary structure variance data in ProtVista format
The API endpoint returns a JSON response formatted in a way that makes it possible to directly render and display the annotations in PDB ProtVista.

For example: [https://wwwdev.ebi.ac.uk/pdbe/aggregated-api/uniprot/secondary_structures/protvista/variation/P62995](https://wwwdev.ebi.ac.uk/pdbe/aggregated-api/uniprot/secondary_structures/protvista/variation/P62995)

### License

The data provided is freely available for academic and commercial use under Creative Commons Attribution 4.0 (CC-BY 4.0) license terms.

### Contributors
* [Sreenath Nair](https://github.com/sreenathnair) - Implementation
* [Mandar Deshpande](https://github.com/mandarsd) - Implementation
* [Mihaly Varadi](https://github.com/mvaradi) - Management

### References

1. [OverProt: secondary structure consensus for protein families; A Midlik et al.; Bioinformatics, Volume 38, Issue 14, 15 July 2022, Pages 3648–3650](https://academic.oup.com/bioinformatics/article-abstract/38/14/3648/6604272?redirectedFrom=fulltext)