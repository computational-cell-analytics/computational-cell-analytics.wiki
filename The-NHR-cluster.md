NHR / HLRN offers a cluster to the german research community. It offers significantly more resources than the university cluster (SCC), currently it has about 180 Nvidia A100s installed (and more are coming). In order to get access to the system you need to apply for a NHR account (see the next section).
The NHR / HLRN cluster has several parts, for our purposes the relevant one is **Grete**, which contains the GPUs.

More information on NHR/HLRN can be found [here](https://www.gwdg.de/web/guest/hpc-on-campus/hlrn) and in [the NHR documentation](https://www.hlrn.de/doc/display/PUB/Usage+Guide).

## Apply for a NHR Account

I have prepared slides to explain the application procedure. You can find them [here](https://docs.google.com/presentation/d/1h4g4t__ZDw8fJIpGdg3d4UO_intBaUUwy_ZcBBD2n0Q/edit?usp=sharing).
After submitting your application online:
- you will get an email with a document
- please print the document and bring it to me so that I can sign and stamp it
- you then need to send this document to Berlin (details are described in it)
- and your account will be activated in 1-2 weeks

Once your account is activated you will need to generate ssh keys and can then access the cluster. Please follow the instructions [here](https://www.hlrn.de/doc/display/PUB/SSH+Login) for this.

Before you start using this cluster:
- familiarize yourself with [the documentation on GPU usage](https://www.hlrn.de/doc/display/PUB/GPU+Usage)
- **And use the node glogin9.hlrn.de for accessing the cluster. It's the only login node with proper access to GPUs.**

## Software installation

You should set up your own `mamba` installation in your scratch directory, following the [steps explained here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#own-condamamba-installation).

## Using GPUs

Login to the node `glogin9.hlrn.de` to connect to Grete:
```
$ ssh <USERNAME>@glogin9.hlrn.de
```
then you can submit jobs to the different GPU queues via slurm, similar to how it works on SCC.
The details on different GPU queues and how to request them via slurm are explained [here in the HLRN Documentation](https://www.hlrn.de/doc/display/PUB/GPU+Usage).

## Filetransfer

You can transfer files from your own laptop similar to how files are transferred to SCC, see [for details here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#file-transfer).

In addition, you can directly transfer files from SCC to Grete via `scp` or `rsync`. 
For this, you first need to generate a ssh key on Grete and add it to your GWDG account, see [the section `Data Transfer Between Emmy (Göttingen) And The GWDG SCC`](https://www.hlrn.de/doc/display/PUB/Data+Transfer) for details.

Then you can copy data, for example with `scp`, like this:
- Login to `glogin9.hlrn.de`
- Go where you want to transfer the files (via `cd`)
- Transfer the folder via `scp`:
   - `scp -i <SSH_KEY> -r <GWDG_USER>@transfer-scc.gwdg.de:<PATH/ON/SCC> .`
   - `scp -i ~/.ssh/id_rsa_hlrn -r pape41@transfer-scc.gwdg.de:/scratch/projects/cca/data/livecell/LiveCELL .
` (an example command for my user)
