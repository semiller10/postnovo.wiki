Postnovo trains and runs de novo sequencing programs at multiple fragment mass tolerance parameterizations. These processes are done in parallel on a single machine or on a compute cluster via Slurm.

**1.** "Default" DeepNovo models are available for download (see [Wiki: Installing DeepNovo](https://github.com/semiller10/postnovo/wiki/Installing-DeepNovo)), but Postnovo can be used to train new DeepNovo models as well.

   **a.** Postnovo sets up default DeepNovo models with the following command:

   `python main.py default_deepnovo_setup --container /path/to/tensorflow.simg`

   **b.** Create a properly formatted MGF file with the training spectra (see [Wiki: MGF Input File Setup](https://github.com/semiller10/postnovo/wiki/MGF-Input-File-Setup)). I have found that training takes ~12 hours with ~100,000 low-res spectra or ~50,000 high-res spectra, running training tasks in parallel with 12 CPUs per task.

   **c.** Here is an example of training on a single machine. This command will train at every fragment mass tolerance used for low-res data by Postnovo (0.2, 0.3, ..., 0.7 Da):

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low`

   Here is an example of training at two of the six low-res parameterizations:

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --frag_mass_tols 0.2 0.6`

   **d.** Here is an example of training on a compute cluster via Slurm. The jobs run on nodes of the "bigmem" partition, each job using 16 CPUs and a maximum of 48 GB of memory for up to 36 hours.

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition bigmem --cpu 16 --mem 48 --time_limit 36`

   The memory requirements of DeepNovo training vary significantly by parameterization, with 0.01 Da requiring ~48 GB, 0.03 and 0.05 Da requiring ~32 GB, and >0.05 Da requiring ~16 GB. Training tasks can be split up accordingly:

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition bigmem --cpu 16 --mem 48 --time_limit 36`

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition medmem --cpu 16 --mem 32 --time_limit 36`

   `python main.py train_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/training_spectra.mgf --frag_resolution low --slurm --partition smallmem --cpu 16 --mem 16 --time_limit 36`

**2.** Postnovo handles DeepNovo de novo sequence prediction with the `predict_deepnovo` subcommand.

   **a.** Here is an example of prediction on a single machine at every fragment mass tolerance used for high-res data by Postnovo (0.01, 0.03, 0.05, 0.1, 0.5 Da).

   `python main.py predict_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/sample.mgf --frag_resolution high`

   Here is an example of prediction at two of the five high-res parameterizations:

   `python main.py predict_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/sample.mgf --frag_resolution high --frag_mass_tols 0.03 0.1`

   **b.** Here is an example of prediction on a compute cluster via Slurm. The jobs run on nodes of the "smallmem" partition, each job using 16 CPUs and a maximum of 20 GB of memory for up to 36 hours. A maximum of ~16 GB is required, with the most memory needed for low fragment mass tolerance values and less memory for higher values.

   `python main.py predict_deepnovo --container /path/to/tensorflow.simg --mgf /path/to/sample.mgf --frag_resolution high --slurm --partition smallmem --cpu 16 --mem 20 --time_limit 36`

**3.** It can take a few minutes for the DeepNovo processes at each fragment mass tolerance parameterization to start. The Postnovo command can be run in the background (with " &" at the end of the command), and upon logging out of the server, this will not cause the DeepNovo processes to exit.