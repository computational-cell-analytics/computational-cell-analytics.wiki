The university cluster (SCC) is available to all university employees (and students after requesting access). It offers CPU and GPU resources as well as data storage. You can also find more information in the [GWDG HPC documentation portal](https://docs.hpc.gwdg.de/index.html).

Here, we will cover the most important topics for working with SCC in our group:
- [Accessing SCC](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#access-scc)
- [Using the filesystems](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#data-storage--filesystems)
- [Setting up and using software](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#software)
- [Job submission via slurm](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#slurm)
- [Using GUIs & jupyter](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#gui--jupyter)
- [How to find more information and get help](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster#more-information--help)

## Access SCC

You access to the SCC via ssh. Once you went through all the steps to gain access the first time, you just need to run `$ ssh -i <KEY_FILE> <USER>@login-mdc.hpc.gwdg.de` in a terminal locally. For example this command can look like:
```
C:\Users\anwai> ssh -i .ssh/id-rsa archit@login-mdc.hpc.gwdg.de
```
After that you need to enter your ssh passphrase (see below for details).

### Step 0: Get a full GWDG account

Here is a link for the [Cluster Overview](https://docs.hpc.gwdg.de/getting_started/cluster_overview/index.html) at GWDG.

To access SCC you need a full GWDG account. If you are an employee you have this already and can proceed directly to the account activation (Step 1). If you are a student you need to apply for it: check out the [documentation](https://docs.hpc.gwdg.de/getting_started/getting_an_account/index.html#scientific-compute-cluster-scc) for details.

### Step 1: Activate your account for HPC

You need to [activate your GWDG account for HPC](https://docs.hpc.gwdg.de/getting_started/getting_an_account/index.html#scientific-compute-cluster-scc). To this end write to `hpc-support@gwdg.de` and request that your account should be activated for HPC. Include your username and associated email address in the email and use your university mail to write it.
> **If you are a student and don't have your full GWDG account yet, please go to step 0 first.**

### Step 2: Upload your SSH key

SCC can be accessed via [ssh](https://docs.hpc.gwdg.de/getting_started/connecting/index.html). If you want to connect to it from home you need to be in [the university VPN](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster-(SCC)#access-scc-from-home-via-vpn). If you are in the office, connecting via `GuestOnCampus` / `eduroam` should be fine (preferably LAN for optimal connection)

Before you can access SCC you need to upload your public ssh key:
1. Generate a ssh rsa key using the command `$ ssh-keygen -t rsa -b 2048 -f <KEY_FILE>`. Here's an example for this on Windows:

```bash
Microsoft Windows [Version 10.0.22621.521]
(c) Microsoft Corporation. All rights reserved.

C:\Users\anwai> ssh-keygen -t rsa -b 2048 -f .ssh/id-rsa
```

> Press Enter

```bash
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again:
Your identification has been saved in .ssh/id-rsa.
Your public key has been saved in .ssh/id-rsa.pub.
The key fingerprint is:
SHA256:JIFSfI6/QBdnUaVsjKdHIfCqw1yeZykuuKDp07MlsbM win10-virtual@DESKTOP-N8DT68R
The key's randomart image is:
+---[RSA 2048]----+
|   o..o.ooo..    |
|  . o ooo= o     |
|   . +.++ xx     |
|    o o+ -       |
|   . o+ S .      |
|   oo*.o .       |
|  o.O+*.         |
| + =o*o.         |
|+...+Eo          |
+----[SHA256]-----+
```
> What is the passphrase? - It's a password you will need to unlock your ssh key. It's best to choose a short password; you will need to enter it when accessing SCC via ssh.

> After the command ran successfully it will create your private key file <KEY_FILE> and the corresponding public key <KEY_FILE>.pub. You should only share the public key, never the private one!

> Note: make sure the root level folder where you store the key files exists. For example if you enter `-i .ssh/id_rsa` make sure the `.ssh` folder exists.

2. [Upload the key](https://docs.hpc.gwdg.de/getting_started/connecting/upload_ssh_key/index.html) to your [GWDG Account](https://www.gwdg.de/my-account). Log in with your account credentials, scroll down to `Security` -> `SSH Public Keys` and click "Add SSH Public Key". Now add the public key:

> Open <KEY_FILE>.pub with a text editor and copy the entire text. It should look like `ssh rsa *****...`. Paste it in the online form.

3. Now you can connect to the system via ssh: `$ ssh -i <KEY_FILE> <USER>@login-mdc.hpc.gwdg.de`. For example:

```bash
C:\Users\anwai> ssh -i .ssh/id-rsa archit@login-mdc.hpc.gwdg.de
```

4. To establish your connection, you will be requested to enter your passphrase. After entering it, you will have access to a shell on the login node of the cluster.

Tips:
- Create `config` files for efficient SSH connections [examples](https://docs.hpc.gwdg.de/getting_started/connecting/configuring_ssh/index.html)
    - Below mentioned is an example configuration for SCC:
    ```
    Host gwdg-login
      HostName login.gwdg.de
      User archit
      IdentityFile ~/.ssh/id-rsa
      Ciphers aes256-gcm@openssh.com

    Host hpc-gwdg
      HostName gwdu101
      User archit
      IdentityFile ~/.ssh/id-rsa
      IdentitiesOnly yes
      PubKeyAuthentication yes
      ProxyJump gwdg-login
      Ciphers aes256-gcm@openssh.com
    ```

- Details on logging into different login nodes [example scripts](https://docs.hpc.gwdg.de/getting_started/connecting/login_nodes_and_example_commands/index.html)


Troubleshooting: if any of the steps above don't work:
- Make sure you are in the University Network (either you are on campus or [connected via vpn](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster-(SCC)#access-scc-from-home-via-vpn))
- Read [the documentation](https://docs.hpc.gwdg.de/index.html) especially [the common problems regarding SSH](https://docs.hpc.gwdg.de/getting_started/connecting/ssh_troubleshooting/index.html) and some [FAQ on SSH](https://docs.hpc.gwdg.de/getting_started/connecting/ssh_faq/index.html).

### Access SCC from home via VPN

To access SCC (or other computational resources offered by GWDG) from outside the campus you need to be in the University VPN ([GÖNET]/doku.php?id=en:services:network_services:goenet:start)(https://docs.gwdg.de/doku.php?id=en:services:network_services:goenet:start)

1. Set up the VPN:
    - on windows: install the [Cisco AnyConnect VPN client](https://docs.gwdg.de/doku.php?id=en:services:network_services:vpn:start) You can download it from [here](Step 1 : Getting into the [GÖ](https://docs.gwdg.de/doku.php?id=en:services:network_services:goenet:start), where you need to enter your GWDG credentials or directly from [here](https://software.cisco.com/download/home/286281283/type/282364313/release/4.10.05111?i=!pp).
    - on linux: you can either install the AnyConnectClient or use your network manager. See [the documentation](https://docs.gwdg.de/doku.php?id=en:services:network_services:vpn:linux) for details.
2. On windows: install the software, open it and enter **vpn.gwdg.de** in the first prompt. After clicking **Connect** enter your GWDG username and password in the second prompt. See the screenshot:
![image](https://user-images.githubusercontent.com/4263537/196030955-de6f4854-e32b-4d0b-9bdd-f44e8fa1997a.png)
(On linux you can activate the VPN via your network manager.)

## Data storage / Filesystems

The cluster offers two main filesystems that are of interest to us:
the `Home` filesystem where your home directory is located. It has a disk quota limited to 25 GB by default (can be increased), and the data on it is backed up.

And the `scratch` filesystem. It has much more available storage and the data access to it is faster compared to `Home`. The data on scratch is not backed up. There are two locations to store your data on scratch: your own folder in `/scratch/users/<USER>` and our group folder for our shared data `/scratch/projects/cca`.

The general recommendation for using these filesystems and locations is:
- use `Home` for code and other small important data that should be backed up.
- use your scratch folder for storing data and temporary data that is produced during computations. (A side-note: the SCC mentions `scratch1` and `scratch2`; we are only interested in `scratch1` and `scratch2` will hopefully disappear soon.)
- use the group scratch folder to access and store common data that should be available to others in the group. Note that you need to be in the `cca` group to have access to it. If you are not yet please let me (Constantin) know so that I can prompt GWDG to add you to it.

For datatransfer to and from SCC you can use `scp` or `rsync` (`rsync` is recommended for transferring large files since it can recover from interrupted connections). See [this link](https://docs.hpc.gwdg.de/usage_guide/data_transfer/index.html) for more information.
If you want to add new data to the group folder (`/scratch/projects/cca`) please follow the existing folder hierarchy and document the data that you're adding: there's a root folder for different kinds of data, currently:
- `data`: for "actual" data, e.g. datasets for deep learning experiments.
- `networks`: for deep learning models, in particular model checkpoints.
- `software`: for shared software.
Please put newly added items into a subfolder or hierarchy of subfolders with meaningful names and add a `README.md` file to document the data you have added, as an example for a dataset description see `/scratch/projects/cca/data/livecell/LiveCELL/README.md`. If you have items that don't fit any of the existing categories you can also create a new root folder.

For more info on the filesystems in general check out [this link](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:file_systems)

## Software

Working on a cluster can be challenging in the beginning. For tips, tools and strategies check out [the best practices for working on a cluster](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Computational-Resources#best-practices).

### Preinstalled software: "module"

There is preinstalled software on SCC that can be explored and loaded using the `module` command. The two most important commands are `module spider` and `module load` to search for and load packages. For example to search for and then load gcc:
- `$ module spider gcc`
- `$ module load gcc`

You may want to load some modules by default, for example `gcc` (the default `gcc` compiler on the cluster nodes is very outdated and may lead to runtime incompatibilities). To do this, you can copy the following code into your `~/.bashrc` file (in this case loading the `gcc` and the `cmake` module):
```
# load modules if module load is available
if command -v module load &> /dev/null
then
    module load gcc cmake
fi
```
(the if statement will prevent that loading the rest of the bashrc fails in case the module command is not available.)

### conda / mamba

While some software we need is available via the `module` command, most of our applications will require custom python environments with libraries for data processing and deep learning. Hence, we use conda/mamba to manage environments and install dependencies. See [here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Python-&-Libraries#installing-python-conda-pip--co) for a general overview of conda and mamba. There are two different options for setting up conda/mamba on SCC, either by setting up your own installation, or using the conda installation provided by `module load`. For most projects it is best to set up your own installation, the conda from `module load` should only be used in small projects that don't need large python environments.

#### Own Conda/mamba installation 

You can set up your own conda installation on the cluster, similar to how this can be done on your own PC. It is recommended to set up a `mambaforge` installation, which installs a conda environment which already has mamba installed. Remember: mamba is a replacement of the conda command that offers the same functionality but is faster, see [here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Python-&-Libraries#installing-python-conda-pip--co) for details.

To install it on the cluster follow these steps:
- Log into a shell on the cluster.
- Download the installer via `$ wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh`
- Start the installer via `$ bash Mambaforge-Linux-x86_64.sh`
- Accept the license.
- **IMPORTANT**: choose a directory in your scratch folder for installation, e.g. `/scratch/users/<USER>/mambaforge`. The available disc space in your home directory is not sufficient for large environments. See also the first screenshot below.
- At the end of the installation type in `yes`, so that the configuration to use this conda installation by default is written to your `.bashrc`. See the second screenshot below.

![image](https://user-images.githubusercontent.com/4263537/229808080-eb349d63-2ad0-40e1-929c-95492897e1fe.png)
![image](https://user-images.githubusercontent.com/4263537/229808559-960284ae-5a44-4c7c-8e56-d90946b7e12d.png)

After following these steps your conda/mamba installation on the cluster is available. It will be automatically activated when you get a new shell on the cluster (if not: you can activate it by sourcing your `.bashrc` file: `$ source ~/.bashrc`).

Once you have conda/mamba installed you can create your own environments, e.g. following the steps outlined [here](https://github.com/computational-cell-analytics/computational-cell-analytics/tree/main/environments). 

#### Conda installation from module 

Alternatively, you can use the conda installation that is available via `module`. You can activate it via `$ module load anaconda3`. You can then use the `base` environment via `source activate base` (note that `conda activate` does not work, you always need to use `source activate` to activate environments in this set-up). The `base` environment is static; you cannot install additional dependencies into it. It has some dependencies installed, but key ones are missing (e.g. pytorch). You can create new environments and install packages into them. Note that new environments will be stored in the `Home` filesystem, which only has very limited disc space; that's why using your own conda environment is recommended for most projects.

<!--- Commented out because this is causing issues with file permissions
#### Conda/mamba installation from group folder

2) Use the  conda/mamba installation available in the group folder: `/scratch/projects/cca/software/mambaforge/bin/conda` contains a shared conda installation for our group. 
In order to use it you need to copy and paste the code below into your `~/.bashrc` file. If `~/.bashrc` does not exist yet you have to create it. After you have done this, run `source ~/.bashrc` for the changes to take effect.
> The file `~/.bashrc` is a configuration file for your sell session. When you log into the cluster again it will be automatically sourced. See [this link](https://unix.stackexchange.com/questions/129143/what-is-the-purpose-of-bashrc-and-how-does-it-work) for details. 
> Sometimes `~/.bashrc` is not sourced (it depends on [the kind of shell](https://unix.stackexchange.com/questions/129143/what-is-the-purpose-of-bashrc-and-how-does-it-work)). In this case, just run `source ~/.bashrc` again or add it to the script you want to execute.
> If you don't have a .bashrc file yet, you can also copy the version from `/scratch1/projects/cca/software/.bashrc` to your home directory.

```
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/scratch/projects/cca/software/mambaforge/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/scratch/projects/cca/software/mambaforge/etc/profile.d/conda.sh" ]; then
        . "/scratch/projects/cca/software/mambaforge/etc/profile.d/conda.sh"
    else
        export PATH="/scratch/projects/cca/software/mambaforge/bin:$PATH"
    fi  
fi
unset __conda_setup

if [ -f "/scratch/projects/cca/software/mambaforge/etc/profile.d/mamba.sh" ]; then
    . "/scratch/projects/cca/software/mambaforge/etc/profile.d/mamba.sh"
fi
# <<< conda initialize <<<
```
This conda installation has the following shared environments installed:
- `main310`: python 3.9 environment that contains all dependencies for our ["usual" set-up](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/The-group-software-stack) (regarding the naming: should have been python 3.10, but conda didn't comply)

Please do not install any packages into these shared environments; this could interfere with what others are doing. If you need a new package that is not available, please do one of the following:
- let me (Constantin) know and I can check if it can be installed
- or create your own conda environment within the shared installation.
    - if you want to create an environment only you will use then prefix it with your username (e.g. `mamba create -n archit-mynewenv ...`)
    - if you want to create an environment to be shared with others please add it to the list above and explain its purpose there. You will also need to set read and execute permissions for the environment (`chomd -R g+rx /scratch/projects/cca/software/mambaforge/envs/<ENV_NAME>`).
--->

## Slurm

When you login to SCC you will enter a login node. You should not run any costly computation on it! Instead, computation should be submitted via [slurm](https://docs.hpc.gwdg.de/usage_guide/slurm/index.html). 
Here we give just a short overview for the most important slurm commands for our purposes, for a more in-depth explanation please check out [the videos by GWDG that explain slurm in more detail](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:courses:scc-introductory-course).

### Interactive session

You can get an interactive session, this means a shell on one of the compute nodes, with the following command:
tion_services:high_performance_computing:running_jobs_slurm)

```bash
srun -c 12 -N 1 -p int --pty bash
```

Here, with `-p int` you request that your job is put on the interactive queue, which means it will get scheduled faster, and `--pty bash` requests for a shell. The other options specify your requested resources; please refer to the [documentation](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:running_jobs_slurm) for details.

If you instead want an interactive session with a GPU, run the following command:

```
srun -p gpu -G 1 -N 1 --pty bash
```

with `-p gpu` you submit the job to the GPU queue, and `-G 1` requests one GPU. If you want a specific gpu, for example a V100, use the following command:

```
srun -p gpu -G v100:1 --pty bash
```

### Batch jobs

You can also use slurm to submit batch jobs. Batch jobs are defined in a script and are submitted using the `sbatch` command. For example, the `train.sbatch` script:

```
#! /bin/bash
#SBATCH -c 8
#SBATCH --mem 64G
#SBATCH -p gpu
#SBATCH -t 720
#SBATCH -G v100:1

source activate my-env
python run_training.py
```

defines a job for training a neural network. It consists of the slurm configuration that are marked by the `#SBATCH` comments and use the same parameters as `srun`. After the configurations the actual commands that should be run by the job are listed, in this case activating a conda environment and running the python training script.

You submit the job by running `$ sbatch train.sbatch`. Once it's submitted, you can check the status of your job(s) by running `$ squeue -u <USER>`. After the job has started its output will be written to the file `slurm-<JOBID>.out`. You can find the job id in the `squeue` command.

### Available GPUs

The following GPUs are currently available on SCC:
```
v100    : Tesla V100-PCIE-32GB
rtx5000 : Nvidia Quadro RTX5000
gtx1080 : GeForce GTX 1080
gtx980  : GeForce GTX 980
k40     : Nvidia Tesla K40
```
> so to request a V100 gpu you need to use the `-G v100:1`, for a GTX1080 `-G gtx108:1` and so on.

For our purposes the V100s, RTX5000s and GTX1080s are the most useful GPUs. For a full overview of the available hardware on SCC, check the following links for [CPU partitions](https://docs.hpc.gwdg.de/compute_partitions/cpu_partitions/index.html) and [GPU partitions](https://docs.hpc.gwdg.de/compute_partitions/gpu_partitions/index.html).

## GUI & jupyter

SCC offers a graphical user interface via [the x2go client](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:interactive_queue:x2go). To use it:
- Set up x2go on your machine as described [here](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:interactive_queue:x2go)
- Connect to one of the frontends, e.g. `gwdu101`. See the screenshot below for an example configuration.
- This will open a terminal with an X session, which means that you can start applications with a graphical user interface from it.
- You now have to options: 
    - you can either work directly on the frontend (this is shared with all other users of the cluster, so only do this if you do something that is cheap, like looking at images).
    - or [start an interactive job](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster-(SCC)#interactive-session) with x-forwarding to run more expensive jobs that need a GUI. To enable x-forwarding add `--x11` to the `srun` command options.

![image](https://user-images.githubusercontent.com/4263537/196112263-793d4837-5d16-4ea0-aa5b-b8c9ed7bd83b.png)

The screenshot below shows an example: the x2go session is started on `gwdu101`, where I start an interactive slurm job with x-forwarding (which is then started on the host `dmp079`, but this is just a detail shown here to illustrate that our job is run on another node). In this interactive session the GUI application is started (in this case [napari](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Python-&-Libraries#napari), after activating a conda environment where it is installed.)

![image](https://user-images.githubusercontent.com/4263537/187244110-1be72352-a2d6-477f-b4cb-184d7c89d3a6.png)

You can also run jupyter on SCC this way:
1. Start x2go as described above.
2. create a batch script that submits a job to start a jupyter server (you can also use [this python script](TODO), which takes care of selecting the correct conda environment etc.):
```
#! /bin/bash
#SBATCH -p gpu
#SBATCH -G gtx1080:1
#SBATCH -c 8
#SBATCH -t 300

source activate myenv
jupyter lab --ip=$(hostname -i) --no-browser
```
> Note that the script above asks for a gpu. If you don't need one just adapt it for a normal CPU job. And you will also have to change your environment name.

3. Wait till the job is submitted (check via `$ squeue -u <USER>`).
4. Once your job is running, check the job output (`$ cat slurm-<jobid>.out`, you can find the <jobid> via `squeue -u <USER>`). The output should look something like this.
![image](https://user-images.githubusercontent.com/4263537/196117658-65f7d37c-edc2-42ab-9090-ce809160ac31.png)
5. Start firefox via `$ firefox` (you can install it via `conda install firefox` in your conda environment in case it is not available yet).
6. Go to the url from the job output (in our example output http://10.108.101.22:8888/lab) - this will bring you to jupyter. 

## File transfer

To transfer files from the cluster to your local machine and vice versa you can either use the command line tools [scp](https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/) or [rsync](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories).
For example, the following `scp` command could be used to transfer a folder `my_data` from your local machine to the folder `my_files` in your home directory on the cluster. The `-r` flag is needed to copy directories, and with `-i` you specify the location of your ssh keyfile.
```
$ scp -r -i ~/.ssh/id_rsa1 my_data archit@transfer-scc.gwdg.de:my_files/
```
> rsync is recommended for transferring large (numbers of) files, since it synchronizes the local and remote files, i.e. it can be restarted after a partial data transfer.

Alternatively you can use `FileZilla`, which provides a graphical interface for transferring files. To use it follow these steps:
1. Download [Filezilla](https://filezilla-project.org/)
2. Open the application on your system, go to `File`, click on `Site Manager`, select `New site`, and add the following details to connect to the cluster.
3. Select the 'Protocol' as `SFTP - SSH File Transfer Protocol`, type the 'Host' as `transfer-scc.gwdg.de`, select the 'Logon Type' as `Key File`, enter your username in 'User', and provide your path to your ssh key (e.g. `C:\Users\anwai\.ssh\id-rsa1.ppk`).
4. Once all the details are in place, click on `Connect` and you'll now be connected to the transfer node of the cluster.
5. You'll get redirected to the home page of the application. On the left half of the page is your local files and on the right is the cluster files. Access your folder, and start dragging and dropping your files to your desired local folder (and vice-versa).

## More information & help

If you want more information on the SCC system:
- here is the **OLD** version of the [user documentation](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start)
- here is the **LATEST** version of the [user documentation](https://docs.hpc.gwdg.de/index.html)
- or watch [the introductory course by GWDG](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:courses:scc-introductory-course)
- or watch the tutorial we held in one of the group seminars ([video](https://youtu.be/dGCZVaexMYI), [slides-1](https://docs.google.com/presentation/d/1e3K-MBQFDJ0_N3XzMPzeiSvuTr6N7HhG9K8sYG_MmpU/edit?usp=sharing), [slides-2](https://docs.google.com/presentation/d/1I_mP4EH9xSZ9uJIM7eF07WlJfF9ZILOIrDJY6fB4FaA/edit?usp=sharing))

If you have questions or run into issues:
- ask in the group ;).
- join the `#hpc-users` channel in rocket chat and ask there
- or open a ticket with GWDG by writing an email to `hpc-support@gwdg.de`


<!----
Old parts from this documentation that is currently not relevant:
- using jupyter hub -> not useful because we only get K40 GPUs that don't support current pytorch.
---->

<!----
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
--->