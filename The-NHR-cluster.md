NHR / HLRN offers a cluster to the german research community. It offers significantly more resources than the university cluster (SCC), currently it has about 180 Nvidia A100s installed (and more are coming). In order to get access to the system you need to apply for a NHR account (see the next section). 

More information on NHR/HLRN can be found [here](https://www.gwdg.de/web/guest/hpc-on-campus/hlrn) and in [the NHR documentation](https://www.hlrn.de/doc/display/PUB/Usage+Guide).

## Apply for a NHR Account

I have prepared slides to explain the application procedure. You can find them [here](https://docs.google.com/presentation/d/1h4g4t__ZDw8fJIpGdg3d4UO_intBaUUwy_ZcBBD2n0Q/edit?usp=sharing).
After submitting your application online:
- you will get an email with a document
- please print the document and bring it to me so that I can sign and stamp it
- you then need to send this document to Berlin (details are described in it)
- and your account will be activated in 1-2 weeks

Once your account is activated you will need to generate ssh keys and can then access the cluster. Please follow the instructions [here](https://www.hlrn.de/doc/display/PUB/SSH+Login) for this.

## Using GPUs

You should login to the node `glogin9.hlrn.de`:
```
$ ssh <USERNAME>@glogin9.hlrn.de
```
then you can submit jobs to the different GPU queues via slurm (very similar to how it works on the university cluster).

## TODO things to explain

- glogin9.hlrn.de has access to both scratches
   - `scratch`: symlink of `scratch-grete`
   - `scratch-grete`: the scratch for the A100
   - `scractch-emmy`: the usual scratch for emmy cluster
- conda installation on `scratch`
- gpu queues: (below is outdated)
   - `grete`: request for entire A100 nodes with 4 GPUs per node (40 GB each) and 2 day limit
   - `grete:shared`: request for individual A100s with 40 GB and 2 day limit
   - `grete:interactive`: request for interactive jobs on A100s with 10 GB / 20 GB splits and 2 day limit (<- this will be the pre-emptable queue using `grete:preemptible`)
- copying data from `scc` to `emmy`