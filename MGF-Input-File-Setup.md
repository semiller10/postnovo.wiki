The de novo sequencing tools used by Postnovo require MGF input files. A specific MGF header format is necessary for these tools and Postnovo. Following these steps will best guarantee proper formatting -- these steps have been tested with RAW files.

1. Use the ProteoWizard `msconvert` tool to convert the RAW file to an mzML file, with peak picking and charge state prediction (important if charges are not provided). Vendor file conversion only works on Windows.  

   `msconvert.exe sample.raw --mgf --filter "peakPicking" --filter "zeroSamples removeExtra" --filter "chargeStatePredictor" --filter "titleMaker File: ""<SourcePath>""";" SpectrumID: ""<Index>""";" scans: ""<ScanNumber>""" --outfile sample.mgf`  

2. Use the Postnovo `format_mgf` subcommand to finish formatting the MGF files. Scan "numbers" will be changed to integers from 1 to N in the output MGF, as non-numeric and duplicate scan numbers cannot be used by some of the tools. A file called `scan_table.<sample>.reformat.tsv` is produced to show the mapping of the new to the old scan numbers.  
Postnovo will first confirm that the minimum necessary information is in the spectrum header:  

   BEGIN IONS  
   TITLE=File: <SourcePath>; SpectrumID: <Index>; Scans: <Scan>  
   PEPMASS=<M/Z>  
   CHARGE=<Charge>  
   RTINSECONDS=<RT>  

    a. Multiple MGF files can be merged with `format_mgf`. `scan_table.<sample>.reformat.tsv` not only maps the new to the old scan numbers, but also to the original MGF files.  

   `python __init__.py format_mgf --mgfs sample1.mgf sample2.mgf sample3.mgf`  

    b. A number of spectra can be randomly subsampled, here 50,000:  

   `python __init__.py format_mgf --mgfs sample1.mgf sample2.mgf --subsample 50000`

    c. Additional information must be provided to produce an MGF file for DeepNovo prediction or training, as the MGF file must have an additional "SEQ" header line. For prediction, this SEQ will be a placeholder, whereas for training, this SEQ must be a high-confidence database search PSM.  

   This is an example command to produce an MGF file for DeepNovo prediction:  

   `python __init__.py format_mgf --mgfs sample1.mgf sample2.mgf sample3.mgf --deepnovo`  
    
    For DeepNovo training, a tab-separated file of high-confidence database search results must be provided. The first column contains the scan number in the corresponding MGF input file, and the second column contains the peptide sequence, with any PTM symbols having the MSGF+ mass difference format with two decimal places, e.g., C(+57.02).  

    | Scan | Peptide |
    |:---:|:---:|
    | F1:242 | NTISEAGDKLEQADKDTVTK |
    | F1:391 | QVM(+15.99)KSFNWYK |
    | ... | ... |

    This is an example command to produce an MGF file for DeepNovo training:  

   `python __init__.py format_mgf --mgfs sample1.mgf sample2.mgf --deepnovo --db_searches sample1.psm.tsv sample2.psm.tsv`