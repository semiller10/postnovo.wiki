1. FDR-controlled peptide-spectrum matches (PSMs) are needed to cross-validate de novo sequence predictions in `train` and `test` modes. Postnovo recognizes FDR-controlled results in the TSV format produced by MSGF+ database search.

   **a.** MSGF+ can be run by Postnovo as part of the training or testing routine. The following command first runs DeNovoGUI (Novor and PepNovo+), then MSGF+, then the Postnovo training procedure with Novor, PepNovo+, and (pre-generated) DeepNovo de novo sequences validated against the MSGF+ PSMs. Note the `--qexactive` flag in the example, as MSGF+ uses a special model for Q-Exactive instruments.

   `python main.py train --mgf /path/to/training_spectra.mgf --frag_method HCD --frag_resolution high --denovogui --deepnovo --ref_fasta reference_proteins.fasta --msgf --qexactive --cpus 16`

   **b.** Postnovo training and testing requires that the scan numbers in the Postnovo-formatted MGF file (see [MGF Input File Setup](https://github.com/semiller10/postnovo/wiki/MGF-Input-File-Setup)) correspond to those in the "ScanNum" column of the database search results. If database search was run on an MGF file prior to reformatting by Postnovo `format_mgf`, the scan numbers may differ. However, the reformatted MGF file retains the old spectrum header information in the new spectrum headers, and the `--reconcile_spectrum_ids` flag can be used to reconcile this difference.

   `python main.py train --mgf /path/to/training_spectra_with_new_headers.mgf --frag_method CID --frag_resolution low --ref_fasta reference_proteins.fasta --db_search msgf_psms_with_old_headers.tsv --reconcile_spectrum_ids --cpus 16`

   **c.** As an alternative to running MSGF+ via Postnovo, here is an example of the standalone commands for generating the TSV output. The argument for `-inst` should be `2` for Q-Exactive instruments; for other instruments, `0` for low-res MS2 spectra and `1` for high-res MS2 spectra. The argument for `-m` should be `1` for CID and `3` for HCD.

   `java -Xmx3500M -jar /path/to/postnovo/MSGFPlus_v20190220/MSGFPlus.jar -s /path/to/training_spectra.mgf -d /path/to/reference_proteins.fasta -t 10ppm -ti -1,2 -thread 16 -m 3 -inst 1 -mod /path/to/postnovo/MSGFPlus_v20190220/MSGFPlus_Mods.txt`

   `java -Xmx3500 -cp /path/to/postnovo/MSGFPlus_v20190220/MSGFPlus.jar edu.ucsd.msjava.ui.MzIDToTsv -i /path/to/training_spectra_dir/msgf_output.mzid -showDecoy 1`

   **d.** Specific columns from the MSGF+ output are used by Postnovo. Tools other than MSGF+ can be used if the output is adapted to the following format, including identical column headers and PTM symbols (C+57.021, M+15.995) in peptide sequences and "XXX_" preceding protein IDs from the decoy database. `SpecEValue` is the metric used to rank PSMs in the determination of FDR, and other database search algorithms' scoring metrics provide equivalent information.

   | ScanNum | Peptide | Protein | SpecEValue |
   | ------- | ------- | ------ | ---------- |
   | 1       | EDC+57.021ISK | P68371;P07437 | 1.35E-30 |
   | 2       | ATEPLIWK | XXX_P35632 | 0.063 |

2. Training data is stored in the directory, `postnovo/train/`. Currently, there are separate models for low- and high-resolution fragmentation spectra in `postnovo/train/low/` and `/postnovo/train/high/`. The random forest models are stored in binary files, such as `Novor.rf.pkl` and `Novor-PepNovo-DeepNovo.rf.pkl`. (Postnovo produces a separate random forest for each de novo sequencing tool and for each combination of tools.) Underlying tables used to train the random forests are stored for each dataset, such as `Hsapiens.low.tsv` and `Ecoli.low.tsv`. A record of the datasets in the current model is stored in `train_record.tsv`.

   **a.** To remove datasets from the model before retraining, delete the lines of `train_record.tsv` corresponding to the datasets, and remove the TSV files from the model directory.

   **b.** Plots showing the relative importance of different features in the random forest models can be produced. Here is an example of a Postnovo training command with the `--plot_feature_importance` flag, pre-generated DeNovoGUI and 1% FDR-screened MSGF+ database search results, and a MaRaCluster file named `MaRaCluster.clusters_p2.tsv` in the directory of the MGF file.

   `python main.py train --mgf /path/to/training_spectra.mgf --frag_method CID --frag_resolution low --filename training_spectra --deepnovo --ref_fasta reference_proteins.fasta --db_search msgf_psms.0.01.tsv --fdr_cutoff 1 --cpus 16 --plot_feature_importance`

   Two plots are produced for each model: one showing a bar for every feature, and the other simplifying the previous plot by showing a bar for each "class" of features. Feature importance is measured as the mean decrease in Gini impurity across decision trees. Error bars are one standard deviation in feature importance across decision trees.

   **c.** "Leave-one-out" trials evaluate the accuracy and generalizability of Postnovo models. Say three datasets, A, B, and C, are used to train the model. The model can instead be trained with two of the three datasets and evaluated with the third dataset that is left out. The procedure would repeated three times, leaving each of A, B, and C out. The following example shows how to automate leave-one-out trials with all training datasets, including the new one being added with the command. In the output directory, `leave_one_out` generates plots of predicted versus actual sequence prediction correctness, both for the final Postnovo model result and the constituent models contributing to that result.

   `python main.py train --mgf /path/to/training_spectra.mgf --frag_method CID --frag_resolution low --filename training_spectra --deepnovo --ref_fasta reference_proteins.fasta --db_search msgf_psms.0.01.tsv --fdr_cutoff 1 --cpus 16 --leave_one_out`