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

At this point, we should startup the intermediate database. This is really easily done with singularity.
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






[agatha_root]:https://github.com/JSybrandt/AGATHA