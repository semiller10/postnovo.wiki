To test the Postnovo random forest model with reference data or train the model with new or supplemental reference data, Postnovo needs database search files. Postnovo recognizes database search results in the tsv format produced by MSGF+. Postnovo also needs the fasta-formatted reference proteome used in the database search, as de novo sequence predictions are also compared to this reference. Postnovo expects the database search output and the fasta file to have the following naming convention:  

   `<dataset name>.<reference name>.tsv`  
   `<reference name>.fasta`  

Here are template commands for MSGF+ and Postnovo, for a high resolution dataset:  

1. `java -Xmx16g -jar MSGFPlus.jar -s /path/to/dataset.mgf -d /path/to/reference.fasta -t 10ppm -m 3 -ti -1,2 -tda 1 -mod /path/to/modfile.txt -o /path/to/dataset.mzid`  

2. `java -Xmx16g -cp MSGFPlus.jar edu.ucsd.msjava.ui.MzIDToTsv -i /path/to/dataset.mzid -showDecoy 1`  

3. `python -m postnovo.__init__ test --iodir /path/to --frag_method HCD --frag_resolution high --denovogui --mgf dataset.mgf --db_search dataset.ref.tsv --ref_fasta ref.fasta --cpus 32`  

Postnovo determines FDR q-values from decoy matches and retains PSMs meeting a 1% FDR threshold. These selected PSMs are written to `/path/to/dataset.ref.0.01.tsv`.