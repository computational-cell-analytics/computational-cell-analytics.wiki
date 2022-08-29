# University Resources

we mainly use the computational resources provided by [GWDG](https://www.gwdg.de/). In order to get access to these resources you need your GWDG account, which you will get when joining the university as a student / employee. The different types of resources and how to access them are explained below. 

## Cluster & Slurm

The university offers two different computer clusters: `SCC` and `NHR/HLRN`. Both offer compute nodes to run computations and have both nodes with only CPUs and nodes that offer CPUs as well as GPUs. Both systems use [slurm](https://slurm.schedmd.com/documentation.html) to schedule jobs. The main difference between them is how to get access to them the amount of available resources; eventually the HLRN system will have significantly more GPUs and will thus be most interesting for us. (Unfortunately at the current point in time both systems have only a very limited number of GPUs available.)
Getting started with compute clusters can be quite challenging. If anything is unclear, please have a look at the documentation for the cluster you want to use and the [best practices](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Computational-Resources#best-practices) (and ask me if things are still unclear!). 

### SCC

SCC is the cluster available to all university employees (and students upon authorization from my end). To access it you need to activate your account for the cluster use (needs extra application for students). See the [SCC documentation](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start) for details.

After your account is activated you need to [upload your ssh key](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:connect_with_ssh) and can then access the login nodes at `login-mdc.hpc.gwdg.de` or `login-fas.hpc.gwdg.de`. Check out the [doc](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start) for more information on how to use the SCC cluster, in particular the [part on slurm](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:running_jobs_slurm).

#### jupyter & GUI

SCC offers a jupyter hub instance in order to run [jupyter notebook](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Software-&-Tools#jupyter-notebok) on the cluster. This service does not support GPUs yet! (Also unclear if it's possible to use the locally installed conda, if not than jupyter hub is only useful for teaching, but not for research / development. In this case, just provide command to start jupyter from your conda env and then connect to it via browser.)

For a graphical user interface on SCC you can use [x2go](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:interactive_queue:x2go). TODO explain more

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