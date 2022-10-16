The university cluster (SCC) is available to all university employees (and students after requesting access). It offers CPU and GPU resources as well as data storage. You can find more information and the general user documentation [here](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start).

## Access SCC

### Step 0: Get a full GWDG account

To access SCC you need to [activate your GWDG account](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:account_activation). How to do this depends on whether you are
- an employee: write an email to hpc-support@gwdg.de and request that your account should be activated. Include your username in the email and use your university mail to write it.
- a student: fill out [this form](https://lotus1.gwdg.de/gwdgdb/benutzer_input.nsf/Application?OpenForm). See the screenshot with some prefilled parts of the form below:

![image](https://user-images.githubusercontent.com/4263537/196029836-a88f3e36-c76b-4e87-948c-b4639ed3b8cd.png)

After you have applied for the account you will get your account details from a GWDG admin.

### Step 1: Upload your ssh key

After your account is activated you need to [upload your ssh key](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:connect_with_ssh) and can then access the login nodes at `login-mdc.hpc.gwdg.de`. Check out the [doc](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start) for more information on how to use the SCC cluster, in particular the [part on slurm](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:running_jobs_slurm).

### Step 2: Connect via ssh

### Access the system from home via VPN

## Data storage / Filesystems

### Home directory

### Scratch

### Group directory

## Software

### Preinstalled software: "module"

### conda / mamba

## Slurm

## GUI & jupyter

## More information & help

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