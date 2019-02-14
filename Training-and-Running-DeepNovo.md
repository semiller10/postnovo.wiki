Postnovo trains and runs de novo sequencing programs at multiple fragment mass tolerance parameterizations. These processes are done sequentially by default, or can be done in parallel on a compute cluster via Slurm.

1. "Default" DeepNovo models are available for download (see [Wiki: Installing DeepNovo](https://github.com/semiller10/postnovo/wiki/Installing-DeepNovo)), but Postnovo can be used to train new DeepNovo models as well.

   a. Postnovo sets up default DeepNovo models with the following command:

   `python main.py train_deepnovo --default`

   b. Create a properly formatted MGF file with the training spectra (see [Wiki: MGF Input File Setup](https://github.com/semiller10/postnovo/wiki/MGF-Input-File-Setup)). I have found that training takes ~12 hours with ~100,000 low-res spectra or ~50,000 high-res spectra, running training tasks in parallel with 12 CPUs per task.

   c. Here is an example of training each parameterization sequentially on a single machine. This will train at every fragment mass tolerance used for low-res data by Postnovo (0.2, 0.3, ..., 0.7 Da).

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low`

   Here is an example of training only two of the six parameterizations:

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --frag_mass_tols 0.2 0.6`

   d. Here is an example of training parallelization on a compute cluster via Slurm. The jobs run on nodes of the "bigmem" partition, each using 16 CPUs and a maximum of 48 GB of memory for up to 36 hours.

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition bigmem --cpu 16 --mem 48 --time_limit 36`

   The memory requirements of DeepNovo training vary significantly by parameterization, with 0.01 Da requiring ~48 GB, 0.03 and 0.05 Da requiring ~32 GB, and >0.05 Da requiring ~16 GB. Training tasks can be split up accordingly:

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition bigmem --cpu 16 --mem 48 --time_limit 36`

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition medmem --cpu 16 --mem 32 --time_limit 36`

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition lowmem --cpu 16 --mem 16 --time_limit 36`