DeepNovo is a de novo sequencing program that can optionally be used with Postnovo. DeepNovo performs de novo sequencing with neural networks in TensorFlow. The Postnovo train_deepnovo and predict_deepnovo subcommands run DeepNovo in a Docker TensorFlow container via Singularity.  

1. The Docker container contains all of TensorFlow's dependencies, allowing it to be run on any OS. Building the container usually requires root privileges, so on a shared resource, ask your sys admin to build it for you.  

`singularity build /home/samuelmiller/tensorflow.img docker://tensorflow/tensorflow:latest`

2. Postnovo can run DeepNovo on a compute cluster using Slurm, allowing parallel execution of training/prediction tasks on different nodes. Alternatively, Postnovo can run DeepNovo serially on the present computer. Training DeepNovo at each fragment mass tolerance is much more resource intensive than predicting sequences. Running one training task on 12 CPUs takes up to 12 hours.