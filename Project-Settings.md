### Project Settings

The **RABV-GLUE Core Project** is configured with key settings that optimize the handling and analysis of rabies virus (RABV) genomic data. These settings ensure the project operates efficiently and adapts to the unique characteristics of the dataset. Below is a summary of the core project settings:

-   **Ignore Nucleotide Sequence Hyphens**:\
    (`ignore-nt-sequence-hyphens = true`)\
    Hyphens (`-`) in nucleotide sequences, typically representing alignment gaps, are ignored during processing. This ensures uninterrupted analysis without interference from gaps in sequence alignments.

-   **Translate Beyond Possible Stop Codons**:\
    (`translate-beyond-possible-stop = true`)\
    Translation of nucleotide sequences continues past ambiguous codons (e.g., `NNN`) that might potentially encode a stop codon. This setting supports robust translation in datasets with incomplete or uncertain sequence data.

-   **Translate Beyond Definite Stop Codons**:\
    (`translate-beyond-definite-stop = true`)\
    Permits translation beyond known stop codons, facilitating analyses that require exploring regions downstream of stop codons, such as frameshifting or overlapping genes.

-   **Project Version**:\
    (`project-version = 0.1.15`)\
    Specifies the version of the RABV-GLUE project, providing a clear record of updates and ensuring compatibility between datasets and analyses.

* * * * *