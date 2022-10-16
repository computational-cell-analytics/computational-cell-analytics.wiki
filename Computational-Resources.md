# University Resources

We mainly use the computational resources provided by the university through [GWDG](https://www.gwdg.de/). In order to get access to them you need a GWDG account, which you will get when joining the university as a student / employee. There are two different resources from the university:
- The university cluster (SCC) is the main computational resource of the university. You can find the information on how to access and use it [here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster-(SCC)).
- The NHR cluster: we will get access to it from beginning 2023. [More information.](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/The-NHR-cluster)  

## Cluster & Slurm

The university offers two different computer clusters: `SCC` and `NHR/HLRN`. Both offer compute nodes to run computations and have both nodes with only CPUs and nodes that offer CPUs as well as GPUs. Both systems use [slurm](https://slurm.schedmd.com/documentation.html) to schedule jobs. The main difference between them is how to get access to them the amount of available resources; eventually the HLRN system will have significantly more GPUs and will thus be most interesting for us. (Unfortunately at the current point in time both systems have only a very limited number of GPUs available.)
Getting started with compute clusters can be quite challenging. If anything is unclear, please have a look at the documentation for the cluster you want to use and the [best practices](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Computational-Resources#best-practices) (and ask me if things are still unclear!).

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