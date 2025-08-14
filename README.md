# Enrichment-mapping
GO Enrichment Network Visualization

Overview
--------
This collection of Python scripts processes Gene Ontology (GO) enrichment analysis results, calculates similarity between terms based on shared genes, and visualizes them as a network graph.
It supports:
- A full GO network of all terms above a similarity threshold
- A filtered “Top N” network showing only the most significant terms

Main Steps
----------
1. Load and preprocess GO enrichment results:
   - Reads from an Excel file containing at least:
     - term_id (GO term identifier)
     - term_name (term description)
     - adjusted_p_value (statistical significance)
     - intersections (comma-separated list of genes for that term)

2. Parse and clean gene sets:
   - Removes whitespace and splits gene lists into Python lists
   - Stores each term’s gene set for later comparisons

3. Calculate term-term similarity:
   - Computes pairwise Jaccard similarity between terms
     Jaccard = |Genes_A ∩ Genes_B| / |Genes_A ∪ Genes_B|
   - Populates a similarity matrix for all term pairs

4. Build a network graph:
   - Nodes represent GO terms
   - Node size = -log10(adjusted_p_value) (larger = more significant)
   - Edges represent term-term similarity (weight = Jaccard index)
   - Only edges above a configurable threshold are kept

5. Visualize the network:
   - Uses networkx spring layout
   - Colors nodes by significance
   - Labels nodes with term_name
   - Saves full network plot as PDF

6. Filter for Top N terms:
   - Extracts the most significant N terms (e.g., Top 20)
   - Builds and visualizes a subgraph with only those terms
   - Edge thickness scaled by similarity weight
   - Adds a colorbar for p-values and a legend for similarity values
   - Saves the filtered network plot as PDF

Dependencies
------------
Install the required Python libraries:
    pip install pandas numpy matplotlib networkx openpyxl

Customization
-------------
- Input data: Change the path to your GO enrichment results Excel file
- Similarity threshold: Adjust `threshold` to include more/fewer edges
- Top N filtering: Modify `.head(20)` to choose a different number of terms
- Layout: Change spring_layout parameters (e.g., k, iterations) to adjust spacing
- Colors: Replace 'viridis' with any matplotlib colormap
- Output format: Can save as PNG or SVG instead of PDF

Example Workflow
----------------
Given an Excel file with:
    term_id, term_name, adjusted_p_value, intersections
    GO:0001234, DNA binding, 1.2e-5, gene1,gene2,gene3
    GO:0005678, Protein transport, 3.5e-4, gene2,gene4
    ...

Running the script will:
1. Parse gene sets
2. Calculate Jaccard similarities
3. Create a full GO network for all terms above threshold
4. Create a Top N network with edge thickness and legend
5. Save:
    go_enrichment_network_full.pdf
    go_enrichment_network_topN.pdf
