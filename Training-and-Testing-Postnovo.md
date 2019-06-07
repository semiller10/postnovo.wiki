1. FDR-controlled peptide-spectrum matches (PSMs) are needed to cross-validate de novo sequence predictions. Postnovo recognizes FDR-controlled results in the TSV format produced by MSGF+ database search.

   **a.** MSGF+ can be run by Postnovo as part of the training or testing routine. The following command first runs DeNovoGUI (Novor and PepNovo+), then MSGF+, then the Postnovo training procedure with Novor, PepNovo+, and (pre-generated) DeepNovo de novo sequences validated against the MSGF+ PSMs. Note the `--qexactive` flag, as MSGF+ uses a special model for Q-Exactive instruments.

   `python main.py train --mgf /path/to/training_spectra.mgf --frag_method HCD --frag_resolution high --denovogui --deepnovo --ref_fasta /path/to/reference_proteins.fasta --msgf --qexactive --cpus 16`

   **b.** Postnovo training and testing requires that the scan numbers in the Postnovo-formatted MGF file (see [MGF Input File Setup](https://github.com/semiller10/postnovo/wiki/MGF-Input-File-Setup)) correspond to those in the "ScanNum" column of the database search results. If database search was run on an MGF file prior to reformatting by Postnovo `format_mgf`, the scan numbers may differ. However, the reformatted MGF file retains the old spectrum header information in the new spectrum headers, and the `--reconcile_spectrum_ids` flag can be used to reconcile this difference.

   `python main.py train --mgf /path/to/training_spectra_with_new_headers.mgf --frag_method CID --frag_resolution low --ref_fasta /path/to/reference_proteins.fasta --db_search /path/to/msgf_psms_with_old_headers.tsv --reconcile_spectrum_ids --cpus 16`

   **c.** As an alternative to running MSGF+ via Postnovo, here is an example of the standalone commands. The argument for `-inst` should be `2` for Q-Exactive instruments; for other instruments, `0` for low-res MS2 spectra and `1` for high-res MS2 spectra. The argument for `-m` should be `1` for CID and `3` for HCD.

   `java -Xmx3500M -jar /path/to/postnovo/MSGFPlus_v20190220/MSGFPlus.jar -s /path/to/training_spectra.mgf -d /path/to/reference_proteins.fasta -t 10ppm -ti -1,2 -thread 16 -m 3 -inst 1 -mod /path/to/postnovo/MSGFPlus_v20190220/MSGFPlus_Mods.txt`

   `java -Xmx3500 -cp /path/to/postnovo/MSGFPlus_v20190220/MSGFPlus.jar edu.ucsd.msjava.ui.MzIDToTsv -i /path/to/training_spectra_dir/msgf_output.mzid -showDecoy 1`

   **d.** Specific columns from the MSGF+ output are used by Postnovo. Tools other than MSGF+ can be used if the output is adapted to the following format, including identical column headers and PTM symbols (C+57.021, M+15.995) in peptide sequences.

| ScanNum | Peptide | QValue |
| ------- | ------- | ------ |
| a       | a       | a      |

2. Plots. `--make_plots` option.

   **a.** "Feature importances" are plotted for each of Postnovo's random forest models. (Postnovo produces a separate model for each de novo sequencing tool and for each combination of tools.) Two plots are produced for each model: one showing a bar for every feature, and the other simplifying the previous plot by showing a bar for each "class" of features. Feature importance is measured as the mean decrease in Gini impurity across decision trees. Error bars are one standard deviation in feature importance across decision trees.