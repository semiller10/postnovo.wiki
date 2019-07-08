Postnovo's `setup` subcommand downloads and sets up associated tools and files, including [DeNovoGUI](http://compomics.github.io/projects/denovogui.html) (which contains the de novo sequencing tools, [Novor](https://www.rapidnovor.com/download/) and [PepNovo+](http://proteomics.ucsd.edu/Software/PepNovo/)); pre-trained low- and high-resolution models for [DeepNovo](https://github.com/nh2tran/DeepNovo), the underlying training spectra, and a large file required to run DeepNovo; pre-trained low- and high-resolution Postnovo models and their underlying training spectra; and MSGF+, the default database search tool used for Postnovo and DeepNovo training and testing.

1. The list of files that have not been downloaded or that have been updated since last download is displayed with the following command.

   `python main.py setup --check_updates`

2. Each download is controlled by a different flag, and multiple flags can be used in a single command.

   **a.** Download and set up DeNovoGUI, MSGF+, the DeepNovo low- and high-resolution models, and the Postnovo low- and high-resolution models.

   `python main.py setup --denovogui --msgf --deepnovo_low --deepnovo_high --postnovo_low --postnovo_high`

   **b.** Download the MGF files of spectra used to train the DeepNovo low- and high-resolution models and the Postnovo low- and high-resolution models. The MGF files are placed in the `postnovo/DeepNovo`, `postnovo/train/low`, and `postnovo/train/high` directories.

   `python main.py setup --deepnovo_low_spectra --deepnovo_high_spectra --postnovo_low_spectra --postnovo_high_spectra`