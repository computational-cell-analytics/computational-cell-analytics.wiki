The university cluster (SCC) is available to all university employees (and students after requesting access). It offers CPU and GPU resources as well as data storage. You can find more information and the general user documentation [here](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start).

## Access SCC

You access to the SCC via ssh. Once you went through all the steps to gain access the first time, you just need to run `$ ssh -i <KEY_FILE> <USER>@login-mdc.hpc.gwdg.de` in a terminal locally. For example this command can look like:
```
C:\Users\anwai> ssh -i .ssh/id-rsa archit@login-mdc.hpc.gwdg.de
```
After that you need to enter your ssh passphrase (see below for details).

### Step 0: Get a full GWDG account

To access SCC you need to [activate your GWDG account](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:account_activation). How to do this depends on whether you are
- an employee: write an email to hpc-support@gwdg.de and request that your account should be activated. Include your username in the email and use your university mail to write it.
- a student: fill out [this form](https://lotus1.gwdg.de/gwdgdb/benutzer_input.nsf/Application?OpenForm). See the screenshot with some prefilled parts of the form below:

![image](https://user-images.githubusercontent.com/4263537/196029836-a88f3e36-c76b-4e87-948c-b4639ed3b8cd.png)

After you have applied for the account you will get your account details from a GWDG admin.

### Step 1: Upload your ssh key

After your account is activated you need to [upload your ssh key](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:connect_with_ssh) and can then access the login nodes at `login-mdc.hpc.gwdg.de`. Check out the [doc](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:start) for more information on how to use the SCC cluster, in particular the [part on slurm](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:running_jobs_slurm).

### Step 2: Connect via ssh

The SCC can be accessed via [ssh](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:connect_with_ssh). If you want to connect to it from home you need to be in [the university VPN](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster-(SCC)#access-scc-from-home-via-vpn).

Before you can access SCC you need to upload your public ssh key:
1. generate a ssh key using the command `$ ssh-keygen -t rsa -b 2048 -f <KEY_FILE>`. Here's an example for this on windows:
```
Microsoft Windows [Version 10.0.22621.521]
(c) Microsoft Corporation. All rights reserved.

C:\Users\anwai> ssh-keygen -t rsa -b 2048 -f .ssh/id-rsa
```
> Press Enter
```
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
> What is the passphrase? It's a password you will need to unlock your ssh key. It's best to choose a short password; you will need to enter it when accessing SCC via ssh.
> After the command ran successfully it will create your private key file <KEY_FILE> and the corresponding public key <KEY_FILE>.pub. You should only share the public key, never the private one!
> Note: make sure the root level folder where you store the key files exists. For example if you enter `-i .ssh/id_rsa` make sure the `.ssh` folder exists.
2. [Upload the key to your GWDG Account](https://www.gwdg.de/my-account). Log in with your account credentials, scroll down to `Other Settings` and click "edit". Now add the public key:
> Open <KEY_FILE>.pub with a text editor and copy the entire text. It should look like `ssh rsa *****...`. Paste it in the online form
3. Now you can connect to the system via ssh: `$ ssh -i <KEY_FILE> <USER>@login-mdc.hpc.gwdg.de`. For example:
```
C:\Users\anwai> ssh -i .ssh/id-rsa archit@login-mdc.hpc.gwdg.de
```
4. Enter your passphrase. Then you will have access to a shell on the cluster.

Troubleshooting: if any of the steps above don't work:
- make sure you are in the university network (either you are on campus or [connected via vpn](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Using-the-university-cluster-(SCC)#access-scc-from-home-via-vpn))
- read [the documentation](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:connect_with_ssh) especially [the common problems](https://docs.gwdg.de/doku.php?id=en:services:application_services:high_performance_computing:connect_with_ssh:common_problems).

### Access SCC from home via VPN

To access SCC (or other computational resources offered by GWDG) from outside the campus you need to be in the University VPN ([GÖNET]/doku.php?id=en:services:network_services:goenet:start)(https://docs.gwdg.de/doku.php?id=en:services:network_services:goenet:start)

1. Set up the VPN:
    - on windows: install the [Cisco AnyConnect VPN client](https://docs.gwdg.de/doku.php?id=en:services:network_services:vpn:start) You can download it from [here](Step 1 : Getting into the [GÖ](https://docs.gwdg.de/doku.php?id=en:services:network_services:goenet:start), where you need to enter your GWDG credentials or directly from [here](https://software.cisco.com/download/home/286281283/type/282364313/release/4.10.05111?i=!pp).
    - on linux: you can either install the AnyConnectClient or use your network manager. See [the documentation](https://docs.gwdg.de/doku.php?id=en:services:network_services:vpn:linux) for details.
2. On windows: install the software, open it and enter **vpn.gwdg.de** in the first prompt. After clicking **Connect** enter your GWDG username and password in the second prompt. See the screenshot:
![image](https://user-images.githubusercontent.com/4263537/196030955-de6f4854-e32b-4d0b-9bdd-f44e8fa1997a.png)
(On linux you can activate the VPN via your network manager.)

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