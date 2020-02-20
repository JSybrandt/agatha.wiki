So you want to train a new instance of Agatha.

First things first, make sure you install Agatha following the [README in the root of this repo][agatha_root], including the extra dependencies in the `requirements.txt` file.

Now, we're going to need to define some terms in order to make this guide clear.
- _Master_: This is the node that is going to actually run the Agatha construction code. Its job is to submit jobs to the workers.
- _Workers_: These are the helper machines that are going to perform the construction tasks. We use dask to handle our distributed processing. When creating the workers, one machine will be marked as the _scheduler_, who's job is to coordinate the other _workers_. Typically, the scheduler is a worker as well.
- _DB_: We use mongo db to help coordinate some auxiliary information during the construction process. This can be run on the _Master_.
- _Shared Scratch_: The workers are going to need a network file system to coordinate intermediate files. We also do a ton of check pointing, which also is going to happen on the shared scratch.

# Getting Started On Palmetto

We are going to need at least two different requests. I normally do this in interactive mode.
```bash
# This gets the master node
qsub -I -l select=1:ncpus=40:mem=365gb,walltime=72:00:00
# This gets the worker cluster
# Note, there's nothing magic about the number 100
# just get as many as you can.
qsub -I -l select=100:ncpus=16:mem=60gb,walltime=72:00:00
```

We now should have two terminal connections, one for both the _master_ and _workers_. We now need a third connection for the db, which we can do simply through ssh.

I use `scratch4` on palmetto for the _shared scratch_. We should begin by setting up a directory to store the intermediate Agatha results.
```bash
# go to shared scrach
cd /scratch4/$USER/
# make agatha shared_scratch directory
mkdir agatha
# make a place to hold the intermediate database
mkdir agatha/mongo
```

At this point, we should startup the intermediate database. This is really easily done with singularity. Remember the hostname of this machine running the database (called `<DB>` later).
```
module load singularity
# this is optional, but improves performance of mongo
echo "never" >/sys/kernel/mm/transparent_hugepage/enabled
# Start the mongo database
cd /scratch4/$USER/agatha/mongo
singularity run \
  -B /scratch4/$USER/agatha/mongo:/data/db \
  docker://mongo \
    --nojournal
```

Now we can start the workers. I normally use `dask-ssh` to make this process easier. However, you are going to need to configure your `.bashrc` to make sure that the agatha module is automatically loaded on each worker machine when new connections are made. Once thats setup, from the terminal that is connected to the worker cluster, run the following:
```
dask-ssh --hostfile $PBS_NODEFILE
```

This starts a worker on each node within the list of machines provided by `$PBS_NODEFILE`. The first machine on this list (the one you're on when running `dask-ssh` will be the scheduler. Remember the hostname of the machine running the scheduler (called <scheduler> later).

Now we are ready to prepare the pipeline on the master! The construction process is configured by using a structured proto config format. If you don't like this, you can also use json, or the supplied command-line arguments. Look into the [proto specification file][proto_file] for explanations of all the ways the Agatha system can be configured.

You will need to make a config file (ending in .conf) that looks something like this:
```bash
# This specifies the worker cluster
cluster {
  # hostname of the dask scheduler
  address: "<scheduler>"
  # File path that every machine has access to
  shared_scratch: "/scratch4/<USER>/agatha"
  # File path that each machine has individual access to
  local_scratch: "/tmp/agatha_local_scratch"
}
# This specifies the mongo intermediate database
db {
  # hostname of the mongo database
  address: "<DB>"
  # The name of the root collection within our db to use/create
  name: "agatha"
}
# The parser defines the utilities needed to understand raw text
parser {
  # One of the scispacy versions listed here: https://allenai.github.io/scispacy/
  scispacy_version: "en_core_sci_lg"
  # One of the hugging face transformer models: 
  # https://github.com/huggingface/transformers
  # also accepts shared file path to local bert install
  bert_model: "scibert-scivocab-uncased"
  # Location to find the supplied stopword list that comes
  # along with the install.
  stopword_list: "<AGATHA_INSTALL_DIR>/data/stopwords/stopword_list.txt"
}
# When we compute n-grams, we use these parameters
phrases {
  # we compute n-grams from size 2 to this
  max_ngram_length: 4
  # How many times should an n-gram appear before it counts?
  min_ngram_support: 100
  # How many times should an n-gram appear within a single
  # distributed partition before we bother communicating it?
  min_ngram_support_per_partition: 5
}
# When we run the K-NN over sentence embeddings, how many neighbors should 
# we produce?
sentence_knn { num_neighbors: 25 }
# Sys defines configurations options for ML models. We don't have GPUs on
# the small worker nodes typically.
sys { disable_gpu: true }
```

# Starting the construction process

At this point, we have setup a mongo database, a dask worker cluster, and we created a configuration file `agatha.conf`. We can now start the construction process on the master machine!

```
python3 -m agatha.construct ./agatha.conf
```

This process begins by downloading the latest MEDLINE distribution from the NLM FTP site into the shared scratch. The, each worker machine begins processing a subset of the distribution files..

[agatha_root]:https://github.com/JSybrandt/AGATHA
[proto_file]:https://github.com/JSybrandt/agatha/blob/master/agatha/config/config.proto