[DeepNovo](https://github.com/nh2tran/DeepNovo) is a powerful de novo sequencing tool that can optionally (and should optimally) be used in conjunction with the default DeNovoGUI tools (Novor and PepNovo+) in Postnovo. DeepNovo finds sequences using neural networks in TensorFlow.

1. Certain large files must be downloaded to run DeepNovo.

   **a.** Postnovo runs DeepNovo in a TensorFlow Singularity container. Superuser privileges may be required to build the Singularity container image (contact your sysadmin). In Singularity versions starting with v.2.4, import and build the Docker TensorFlow image with the following command.

   `singularity build tensorflow.simg docker://tensorflow/tensorflow:latest`

   In Singularity versions prior to v.2.4, the build command is not used, and the following commands can be used instead. The `size` option specifies the size of the image in MB.

   `singularity create --size 4000 tensorflow.simg`
   `singularity import tensorflow.simg docker://tensorflow/tensorflow:latest`

   **b.** Download knapsack.py and place it in the folder, "postnovo/deepnovo/".

   https://drive.google.com/open?id=1N_CQPQlSbAW_fShocE9gMB1oFUjcZKOY

   **c.** Multiple DeepNovo models are needed for low- and high-resolution spectra. "Default" models are in the low- and high-res folders at the following link. These folders should placed as needed in "postnovo/deepnovo/".

   https://drive.google.com/open?id=15YKHqa-JMK46UT6Rj4Tp8_hwlCNqUehn

2. The spectra used to create the default models were randomly subsampled from the yeast datasets employed in the [DeepNovo paper](https://www.pnas.org/content/pnas/suppl/2017/07/17/1705691114.DCSupplemental/pnas.201705691SI.pdf), in line with how models were trained in the study. Peptide sequences were assigned to spectra using MSGF+ (1% FDR). Although the deamidation of N and Q were allowed in the database search, spectra assigned peptide sequences with these PTMs were excluded from the DeepNovo training data, as other de novo programs used by Postnovo only allow the standard C and M PTMs.

   **a.** Full low-resolution dataset, from [Hebert et al.](http://www.mcponline.org/content/13/1/339.long):

   https://chorusproject.org/anonymous/download/experiment/-8823069691100997209

   **b.** Full high-resolution dataset, from [PXD003868](http://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD003868):

   ftp://ftp.pride.ebi.ac.uk/pride/data/archive/2016/12/PXD003868/BY_04_1.raw

   **c.** Low-resolution spectra were subsampled and split into training (100,000 spectra), validation (18,000), and testing (2,000) files.

   https://drive.google.com/open?id=1P0My9WR6L5E7VPUHGr6R48bIFxgTKOCq

   **d.** High-resolution spectra were subsampled and split into into training (40,000 spectra), validation (9,000), and testing (1,000) files. Fewer high-res than low-res spectra were sampled to ensure that training didn't take too long.

   https://drive.google.com/open?id=1lgcLOUHQxBqWlF0YTyRbIKNpCFoct6XQ