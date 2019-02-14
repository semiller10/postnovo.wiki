[DeepNovo](https://github.com/nh2tran/DeepNovo) is a powerful de novo sequencing tool that can optionally be used with Postnovo. DeepNovo finds sequences using neural networks in TensorFlow.

1. Certain large files must be downloaded to run DeepNovo.

   a. DeepNovo requires a TensorFlow Singularity image. Superuser privileges may be required to build the Singularity image (contact your sysadmin). In Singularity versions starting with v.2.4, import and build the Docker TensorFlow image with the following command:

   `singularity build tensorflow.simg docker://tensorflow/tensorflow:latest`

   In Singularity versions prior to v.2.4, two commands are needed. The `size` argument allocates space for the container, in MB.

   `singularity create --size 4000 tensorflow.simg`
   `singularity import tensorflow.simg docker://tensorflow/tensorflow:latest`

   b. knapsack.py should be placed in the folder, "postnovo/deepnovo/".

   https://drive.google.com/open?id=1N_CQPQlSbAW_fShocE9gMB1oFUjcZKOY

   c. Default DeepNovo models for low and high resolution data can be downloaded. Folders for low and/or high resolution data should placed in "postnovo/deepnovo/" as needed:

   https://drive.google.com/open?id=15YKHqa-JMK46UT6Rj4Tp8_hwlCNqUehn

2. The spectra used to create the default models were randomly subsampled from the yeast datasets employed in the [DeepNovo paper](https://www.pnas.org/content/pnas/suppl/2017/07/17/1705691114.DCSupplemental/pnas.201705691SI.pdf). Peptide sequences were assigned using MSGF+ (1% FDR). Although the deamidation of N and Q were allowed in the database search, spectra assigned peptide sequences with these PTMs were excluded from the DeepNovo training data, as other de novo programs used by Postnovo only allow the common C and M PTMs.

   a. Full low-resolution dataset, from [Hebert et al.](http://www.mcponline.org/content/13/1/339.long):

   https://chorusproject.org/anonymous/download/experiment/-8823069691100997209

   b. Full high-resolution dataset, from [PXD003868](http://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD003868):

   ftp://ftp.pride.ebi.ac.uk/pride/data/archive/2016/12/PXD003868/BY_04_1.raw

   c. Low-resolution spectra were subsampled and split into training (100,000 spectra), validation (18,000), and testing (2,000) files:

   https://drive.google.com/open?id=1P0My9WR6L5E7VPUHGr6R48bIFxgTKOCq

   d. High-resolution spectra were subsampled and split into into training (40,000 spectra), validation (9,000), and testing (1,000) files. Fewer high-res than low-res spectra were sampled to ensure that training didn't take too long in either case.

   https://drive.google.com/open?id=1lgcLOUHQxBqWlF0YTyRbIKNpCFoct6XQ

DeepNovo is a high quality de novo sequencing program that can optionally be used with Postnovo. DeepNovo performs de novo sequencing with neural networks in TensorFlow.  

Certain files must be manually downloaded and placed in the appropriate directory.  
`knapsack.py` is required to run DeepNovo and should be placed in `postnovo/deepnovo/`.  
LINK  
High resolution yeast data (including a training dataset of 50,000 spectra) should be placed in `postnovo/deepnovo/data.training/`.  
LINK  
Low resolution yeast data (including a training dataset of 100,000 spectra) should be placed in `postnovo/deepnovo/data.training/`.  
LINK  

Remember to use `postnovo format_mgf` to reformat MGF input files for DeepNovo (see [MGF Input File Setup](https://github.com/semiller10/postnovo/wiki/MGF-Input-File-Setup)).  

The Postnovo `train_deepnovo` and `predict_deepnovo` subcommands run DeepNovo in a Docker TensorFlow container via Singularity.  

1. The Docker container contains all of TensorFlow's dependencies, allowing it to be run on any OS. Building the container usually requires root privileges, so on a shared resource, ask your sys admin to build it for you.  

   `singularity build /home/samuelmiller/tensorflow.img docker://tensorflow/tensorflow:latest`  

2. Postnovo can run DeepNovo on a compute cluster using Slurm, allowing parallel execution of training/prediction tasks on different nodes. Postnovo creates an sbatch script for each job. Alternatively, Postnovo can run DeepNovo serially on the present computer. Training DeepNovo at each fragment mass tolerance is much more resource intensive than predicting sequences. Running one training task on 12 CPUs takes up to 12 hours. Training creates DeepNovo directories for each fragment mass tolerance within the Postnovo directory.

   Here is an example of training with the default set of high mass tolerances (0.01, 0.03, 0.05, 0.1, 0.5 Da) on a cluster partition with 64 GB of memory per node. Higher resolutions require more memory, since resolution corresponds to the size of the array representing the spectrum. 0.01 Da requires >32 GB; 0.03 and 0.05 Da require 16-32 GB; and 0.1-0.7 Da require <16 GB.  

   `python main.py train_deepnovo --frag_resolution high --tensorflow tensorflow.img --slurm --partition ivyb --cpu 20 --mem MaxMemPerNode --time_limit 36`  

   Here is another example of training with the default set of low mass tolerances (0.2, 0.3, 0.4, 0.5, 0.6, 0.7 Da), now using 16 GB of memory.  

   `python main.py train_deepnovo --frag_resolution low --tensorflow tensorflow.img --slurm --partition ivyb --cpu 20 --mem 16 --time_limit 36`  

   Postnovo can also run DeepNovo at selected mass tolerances.  

   `python main.py train_deepnovo --frag_mass_tols 0.03 0.05 --tensorflow tensorflow.img --slurm --partition ivyb --cpu 20 --mem 32 --time_limit 36`  

3. Running DeepNovo from a directory outside the scope of the Docker container requires additional options. If the container is built in `/home/samuelmiller/` but Postnovo and its DeepNovo subdirectories are located in `/project/`, then the container will not automatically see directories in `project` -- the external directories must be mapped to the container as "bind mounts." (According to Singularity docs, bind paths may not always be enabled by the sys admin.) The names of the bind source and destination directories must be the same, e.g., `/home/samuelmiller/postnovo/` and `/project/postnovo/`. Postnovo requires that the user specify a directory called `postnovo` within the container's scope, corresponding to the `postnovo` source directory, and properly named DeepNovo subdirectories will be automatically created as bind points within the `postnovo` destination directory for each DeepNovo job.  

   For example, if the user is running Postnovo from `/project/postnovo/`:  

   `python main.py train_deepnovo --frag_resolution high --tensorflow /home/samuelmiller/tensorflow.img --slurm --bind_destination /home/samuelmiller/postnovo/ --partition ivyb --cpu 20 --mem MaxMemPerNode --time_limit 36`