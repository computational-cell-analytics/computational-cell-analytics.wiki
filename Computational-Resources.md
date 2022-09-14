# University Resources

we mainly use the computational resources provided by [GWDG](https://www.gwdg.de/). In order to get access to these resources you need your GWDG account, which you will get when joining the university as a student / employee. The different types of resources and how to access them are explained below. 

## Cluster & Slurm

The university offers two different computer clusters: `SCC` and `NHR/HLRN`. Both offer compute nodes to run computations and have both nodes with only CPUs and nodes that offer CPUs as well as GPUs. Both systems use [slurm](https://slurm.schedmd.com/documentation.html) to schedule jobs. The main difference between them is how to get access to them the amount of available resources; eventually the HLRN system will have significantly more GPUs and will thus be most interesting for us. (Unfortunately at the current point in time both systems have only a very limited number of GPUs available.)
Getting started with compute clusters can be quite challenging. If anything is unclear, please have a look at the documentation for the cluster you want to use and the [best practices](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Computational-Resources#best-practices) (and ask me if things are still unclear!). 

### SCC

SCC is the cluster available to all university employees (and students upon authorization from my end). To access it you need to activate your account for the cluster use (needs extra application for students). See the [SCC documentation](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start) for details.

After your account is activated you need to [upload your ssh key](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:connect_with_ssh) and can then access the login nodes at `login-mdc.hpc.gwdg.de` or `login-fas.hpc.gwdg.de`. Check out the [doc](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start) for more information on how to use the SCC cluster, in particular the [part on slurm](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:running_jobs_slurm).

#### jupyter

SCC offers a [jupyter hub instance](https://docs.gwdg.de/doku.php?id=en:services:application_services:jupyter:hpc) that can be used to run [jupyter notebook](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Software-&-Tools#jupyter-notebok). You can access it by going to [https://jupyter-hpc.gwdg.de/](https://jupyter-hpc.gwdg.de/). You can register a conda environment you have installed on the cluster with jupyter hub, by running the following commands (on the cluster):
```
$ conda activate <ENV_NAME>
$ python3 -m ipykernel install --user --name <ENV_NAME> --display-name "<ENV_NAME>"
```
This requires `jupyter` to be installed in your env (which you can install via `conda install jupyter`). After this is done the kernel `<ENV_NAME>`  will be available in jupyterhub.

By default, the root directory for jupyterhub will be in `~/jupyterhub-gwdg`. This means that you can only open notebooks that are below this folder. To enable opening notebooks from anywhere in your home directory (e.g. for opening notebooks that are in a git repository below home), you can simply create a softlink in the `jupyterhub-gwdg` folder by running
```
$ cd ~/jupyterhub-gwdg
$ ln -s .. home
```
on the cluster. Now you can follow this softlink to get access to the home directory and all files and folders below it.

Note that the jupyterhub does not offer gpu support yet, but this should follow soon.

#### GUI

For a graphical user interface on SCC you can use [the x2go client](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:interactive_queue:x2go). First, set up x2go on your machine as described and connect to one of the frontends, e.g. `gwdu101`. This will open a terminal within an X session, which means that you can start graphical applications from it. You now have to options: you can either work directly on the frontend (this is shared with all other users of the cluster, so only do this if you do something that is cheap, like looking at images) or [start an interactive job](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:interactive_queue) with x-forwarding to run more computationally expensive jobs that need a GUI.

The screenshot below shows an example: the x2go session is started on `gwdu101`, where I start an interactive slurm job with x-forwarding (which is then started on the host `dmp079`, but this is just a detail shown here to illustrate that our job is run on another machine, which now has dedicated computational resources for our job). In this interactive session I then start the GUI application (in this case [napari](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Python-&-Libraries#napari), after activating a conda environment where it is installed.)
![image](https://user-images.githubusercontent.com/4263537/187244110-1be72352-a2d6-477f-b4cb-184d7c89d3a6.png)


### NHR / HLRN

This is a cluster available to the broader research community, which (will eventually) offer significantly more resources than SCC (in particular GPUs). In order to get access to the system you will need to join the project for my group (which is still pending, so currently you don't have access to this resource yet). More information on NHR/HLRN can be found [here](https://www.gwdg.de/web/guest/hpc-on-campus/hlrn) and in [the NHR documentation](https://www.hlrn.de/doc/display/PUB/Usage+Guide). 

TODO 
- GUI (and jupyter) on NHR

## Best Practices

TODO:
- Don't lose your work! Use tmux or screen!
- interactive sessions (shell & gui) for development & debugging; only submit jobs once things are working!
- data transfer & storage: how to transfer data, how to access data from S3, where to store persistent and transient (scratch!) data
- software installation: how to set up your conda env, how to source `.bashrc` (add [this](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:bashrc) to `.profile`), set up conda so that it can be used from shell/slurm, jupyter and gui ?!?
- batch scripts: template files for batch scripts
- `module` commands: how to use it and which software we can use

# Other Resources

## Google Colab

## EMBL BAND