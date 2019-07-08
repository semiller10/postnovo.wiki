Post-processing tools such as Percolator are regularly used to refine database search PSMs. Postnovo refines de novo sequence predictions by combining the forces of multiple de novo sequencing tools and deriving new metrics for a machine learning algorithm. Postnovo increases the accuracy of de novo sequences by about an order of magnitude. Further, it predicts the accuracy of de novo sequences, allowing FDR control.

Postnovo considers the set of de novo sequence candidates for each spectrum (1 from [Novor](https://www.rapidnovor.com/download/), 20 from [PepNovo+](http://proteomics.ucsd.edu/Software/PepNovo/), 20 from a modified version of [DeepNovo](https://github.com/nh2tran/DeepNovo)), not just the top prediction. These are compared using a new, highly efficient algorithm to find consensus sequences (longest and top-ranking common subsequences), which tend to be more accurate. Consensus sequences from each combination of de novo sequencing tools plus top predictions are fed into the Postnovo predictive models (1 model for each tool and combination of tools; 7 total for 3 tools), and the reported sequence is selected by score.

The model score is predicted from a set of metrics. The new metrics introduced by Postnovo are key to the increase in predictive power. These fall into three groups.

1. Identification of potential sequence errors, which are largely mono-/dipeptide and di-/dipeptide substitutional errors common in de novo sequencing due to missing and low-intensity fragments.

2. Comparison of de novo sequences generated at different fragment mass tolerances. The critical observation was that sequences resilient to reparameterization are more likely than sequences sensitive to reparameterization.

3. Comparison of de novo sequences from different precursor spectra that represent the same peptide species. The  consistency of a sequence within a spectrum cluster is correlated with accuracy. Postnovo relies on the state-of-the-art spectrum clustering tool, [MaRaCluster](https://github.com/statisticalbiotechnology/maracluster), for this analysis.

The Postnovo framework is flexible, facilitating the future addition of other tools such as [Peaks](http://www.bioinfor.com/peaks-studio/) for further improvements in de novo sequence accuracy.