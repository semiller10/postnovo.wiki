The Postnovo `test` subcommand tests the algorithm's predictive models. Testing requires that de novo sequence predictions are cross-validated against FDR-controlled peptide-spectrum matches (PSMs). Postnovo recognizes FDR-controlled results in the TSV format produced by [MSGF+](https://github.com/MSGFPlus/msgfplus) database search. Postnovo `test` can run MSGF+, which should first be downloaded by [Postnovo `setup`](https://github.com/semiller10/postnovo/wiki/Setup). MSGF+ should be run with the MGF file produced by [Postnovo `format_mgf`](https://github.com/semiller10/postnovo/wiki/MGF-Input-File-Formatting).

The `--test_plots` option produces precision-recall and precision-yield plots that evaluate model accuracy. The definitions of precision and recall are not entirely straightforward, so three methods are used to calculate classification statistics, as described in the diagrams at the bottom of the page.

1. The following command tests the Postnovo low-resolution with [a properly formatted MGF file](https://github.com/semiller10/postnovo/wiki/MGF-Input-File-Formatting)), running MSGF+ in the process (see [Training Postnovo](https://github.com/semiller10/postnovo/wiki/Training-Postnovo) for more examples), and writing plots to the directory of the MGF input.

   `python main.py test --mgf /path/to/dataset1.mgf --clusters /path/to/MaRaCluster.clusters_p2.tsv --precursor_mass_tol 20 --frag_method CID --frag_resolution low --denovogui --deepnovo --ref_fasta reference_proteins.fasta --msgf --test_plots --cpus 32`

2. The `leave_one_out` option of the [Postnovo `train` subcommand](https://github.com/semiller10/postnovo/wiki/Training-Postnovo) does thorough model testing, but produces different plots showing true vs. predicted accuracy of predictions.

![Classification Statistics Diagram 1](https://semiller10.github.io/images/Postnovo_Wiki/classification_statistics_diagrams_1.png)

![Classification Statistics Diagram 2](https://semiller10.github.io/images/Postnovo_Wiki/classification_statistics_diagrams_1.png)