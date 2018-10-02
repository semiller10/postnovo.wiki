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