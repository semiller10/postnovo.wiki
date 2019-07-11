The de novo sequencing tools used by Postnovo require MGF input files. A specific MGF spectrum header format is needed for these tools and Postnovo. Proper formatting is best ensured by following these steps.

1. Use the [ProteoWizard](http://proteowizard.sourceforge.net/) `msconvert` tool to convert the RAW file to an MGF file. Vendor file conversion only works on Windows.

   `msconvert YOUR_FILE.raw --mgf --filter "titleMaker Run: <RunId>, Index: <Index>, Scan: <ScanNumber>"`

   For peak picking and removal of zero intensity peaks, additional filters are needed.

   `msconvert YOUR_FILE.raw --mgf --filter "peakPicking vendor" --filter "zeroSamples removeExtra" --filter "titleMaker Run: <RunId>, Index: <Index>, Scan: <ScanNumber>"`

2. Use the Postnovo `format_mgf` subcommand to make the MGF file compatible with de novo sequencing tools. In the MGF output of `format_mgf`, spectrum indices and scan IDs are changed to integers from 1 to N, as non-numeric and duplicate IDs do not work with some of the tools. Information on the old IDs is preserved in the TITLE line of new MGF spectrum headers.

   **a.** Multiple input MGF files can be merged into a single output file.

   `python main.py format_mgf --mgfs /path/to/sample1.mgf /path/to/sample2.mgf /path/to/sample3.mgf --out /path/to/reformatted_samples.mgf`

   **b.** Spectra can be randomly subsampled from the input.

   `python main.py format_mgf --mgfs /path/to/sample1.mgf /path/to/sample2.mgf --subsample 10000 --out /path/to/reformatted_samples.mgf`

   **c.** By default, atypical spectra with a very low precursor mass (below 200 Da) are removed to avoid problems with [Novor](https://www.rapidnovor.com/download/). This cutoff can be changed; to retain all spectra regardless of precursor mass, use a value of 0:

   `python main.py format_mgf --mgfs /path/to/sample.mgf --remove_low_mass 0 --out /path/to/reformatted_sample.mgf`

   **d.** Training [DeepNovo](https://github.com/nh2tran/DeepNovo) with one's own datasets requires a "correct" (FDR-controlled) peptide sequence for each spectrum. `format_mgf` can use [MSGF+](https://github.com/MSGFPlus/msgfplus) TSV-formatted database search results to create MGF files properly formatted for DeepNovo training.

   `python main.py format_mgf --mgfs /path/to/sample.mgf --db_searches /path/to/sample1.db.tsv --out /path/to/reformatted_sample.mgf`

   **e.** Here are example MSGF+ commands to produce the needed TSV file.

   `java -Xmx16g -jar /path/to/postnovo/MSGFPlus/MSGFPlus.jar -s /path/to/sample.mgf -d /path/to/db.fasta -t 10ppm -m 3 -ti -1,2 -tda 1 -mod /path/to/mods.txt -o /path/to/sample.db.mzid`

   `java -Xmx16g -cp /path/to/postnovo/MSGFPlus/MSGFPlus.jar edu.ucsd.msjava.ui.MzIDToTsv -i /path/to/sample.db.mzid -showDecoy 1`

   **f.** Postnovo `format_mgf` can also filter the database search results to a specified FDR. Here is an example filtering to an FDR of 0.1% across all input spectra and then subsampling up to 10,000 FDR-controlled spectra.

   `python main.py format_mgf --mgfs /path/to/sample1.mgf /path/to/sample2.mgf --db_searches /path/to/sample1.db.tsv /path/to/sample2.db.tsv --screen_fdr 0.001 --subsample 10000 --out reformatted_samples.mgf`