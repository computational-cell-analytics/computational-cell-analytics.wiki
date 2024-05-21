NHR / HLRN offers a cluster to the german research community. It offers significantly more resources than the university cluster (SCC), currently it has about ~200 Nvidia A100s installed (and more are coming). In order to get access to the system you need to apply for a NHR account (see the next section).
The NHR / HLRN cluster has several parts, for our purposes the relevant one is **Grete**, which contains the GPUs.

More information on NHR/HLRN can be found [here](https://docs.hpc.gwdg.de/getting_started/cluster_overview/index.html) and in [the GWDG HPC documentation](https://docs.hpc.gwdg.de/index.html).

## Apply for a NHR Account

I have prepared slides to explain the application procedure. You can find them [here](https://docs.google.com/presentation/d/1h4g4t__ZDw8fJIpGdg3d4UO_intBaUUwy_ZcBBD2n0Q/edit?usp=sharing).
After submitting your application online:
- you will get an email with a document
- please print the document and bring it to me so that I can sign and stamp it
- you then need to send this document to Berlin (details are described in it)
- and your account will be activated in 1-2 weeks

Once your account is activated you will need to generate ssh keys and can then access the cluster. Please follow the instructions [here](https://docs.hpc.gwdg.de/getting_started/connecting/index.html) for this.

Before you start using this cluster:
- familiarize yourself with [the documentation on cluster overview](https://docs.hpc.gwdg.de/getting_started/cluster_overview/index.html)
- **And use the node glogin9.hlrn.de for accessing the cluster. It's the only login node with proper access to GPUs.**

## Software installation

You should set up your own `mamba` installation in your scratch directory, following the [steps explained here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#own-condamamba-installation).

## Filetransfer

You can transfer files from your own laptop similar to how files are transferred to SCC, see [for details here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#file-transfer).

In addition, you can directly transfer files from SCC to Grete via `scp` or `rsync`. 
For this, you first need to generate a ssh key on Grete and add it to your GWDG account, see [the section `Data Transfer Between Emmy (Göttingen) And The GWDG SCC`](https://docs.hpc.gwdg.de/usage_guide/data_transfer/index.html) for details.

Then you can copy data, for example with `scp`, like this:
- Login to `glogin-gpu.hpc.gwdg.de`
- Access the directory where you want to transfer the files (via `cd`)
- Transfer the folder via `scp`:
   - `scp -i <SSH_KEY> -r <GWDG_USER>@transfer-scc.gwdg.de:<PATH/ON/SCC> .`
   - `scp -i ~/.ssh/id_rsa_hlrn -r pape41@transfer-scc.gwdg.de:/scratch/projects/cca/data/livecell/LiveCELL .
` (an example command for my user)

## Using GPUs

Login to the node `glogin-gpu.hpc.gwdg.de` to connect to Grete:
- OPTIONAL: you can choose to login to a specific `/scratch-grete` accessible node as well, simply replace "glogin-gpu" with `glogin9` / `glogin10` (Grete login nodes) or `glogin-p3` (i.e. `glogin[11-13]` - Emmy Phase-3 nodes)

```
$ ssh <USERNAME>@glogin-gpu.hpc.gwdg.de -i <RSA_KEY_PATH>
```
then you can submit jobs to the different GPU queues via slurm, similar to how it works on SCC.
The details on different partition queues and how to request them via slurm are explained at:
- [CPU partitions](https://docs.hpc.gwdg.de/compute_partitions/cpu_partitions/index.html)
- [GPU partitions](https://docs.hpc.gwdg.de/compute_partitions/gpu_partitions/index.html)
- [Slurm-related information](https://docs.hpc.gwdg.de/usage_guide/slurm/index.html)

Brief intro to the "Grete" GPU partitions:
1. Submit jobs to `grete:shared` partition (using `-p grete:shared`), which expect one GPU (the available choices are i) `A100`, ii) `V100`)
2. Submit jobs to `grete` partition (using `-p grete`), which expect *multiple GPUs* (the available choice is `A100`)
3. Run interactive jobs on `grete:interactive` partition (using `-p grete:interactive`), which provides:
    1. 10GB splits of A100 (request it using `-G 2g.10gb:1`)
    2. 20GB splits of A100 (request this using `-G 3g.20gb:1`)
    3. full V100s (of 32GB) (request this using `-G V100:1`)

Tips:
- If the queue is big for A100s on Grete (check the queue using `squeue -p <PARTITION_NAME>` or `squeue -u <USERNAME>` / `squeue --me` for your jobs) (check the GPU availability on specific partitions using `sinfo -p <PARTITION_NAME>`), you could easily switch to point 3 from above (requesting jobs on the interactive queue) or point 1.ii. (requesting for V100s)
- The maximum limit of the amount of nodes per user is set to 20, crossing that would show a status of `QOSMaxNodePerUserLimit`
- Create ssh configuration for connecting to different login nodes. Below mentioned is an example for different login nodes:
```
Host grete  # for GPU nodes at NHR Goettingen
  Hostname glogin-gpu.hpc.gwdg.de
  IdentityFile /home/anwai/.ssh/id_rsa_hlrn
  User nimanwai
  Ciphers aes256-gcm@openssh.com

Host emmy  # for CPU nodes at NHR Goettingen (`/scratch-grete` is visible)
  Hostname glogin-p3.hpc.gwdg.de
  IdentityFile /home/anwai/.ssh/id_rsa_hlrn
  User nimanwai
  Ciphers aes256-gcm@openssh.com
```

## Common Issues
- The home storage memory is limited to 40GB (`/home/<USERNAME>/`). It might happens that VSCode might not let you access the entry node but it works with the terminal. There is a high chance that your home directory is over the soft / hard limit (you can check it using `hlrnquota`). Try cleaning it up and the VSCode login should be working back again.

## More Information:
If you want more information on the HLRN system:
- here is the link to the [HLRN website](https://hlrn.de/)
- here is the link to the [NHR Goettingen website](https://docs.hpc.gwdg.de/index.html)
- or watch the tutorial we held in one of the group seminars ([video](https://youtu.be/dGCZVaexMYI), [slide-1](https://docs.google.com/presentation/d/1e3K-MBQFDJ0_N3XzMPzeiSvuTr6N7HhG9K8sYG_MmpU/edit?usp=sharing), [slide-2](https://docs.google.com/presentation/d/1I_mP4EH9xSZ9uJIM7eF07WlJfF9ZILOIrDJY6fB4FaA/edit?usp=sharing))

If you have questions or run into issues:
- ask in the group ;).
- join the `#hpc-users` channel in rocket chat and ask there
- or open a ticket with GWDG by writing an email to `nhr-support@gwdg.de`