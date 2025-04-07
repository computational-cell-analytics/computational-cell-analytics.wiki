GWDG now offers a virtual desktop solution, that let's you use a linux desktop with access to the clusters (both SCC and NHR) in the browser. With it, you can for example use napari or Fiji to visualize data that is stored on the cluster, or quickly annotate data with `micro_sam` (you can get a desktop with a GPU!).

This system is still quite new, so not everything may work as expected. If you run into any issues, please report them in the group channel on matrix (`CCA`), or directly in the `hpc` channel.

You can find the GWDG documentation for this service [here](https://docs.hpc.gwdg.de/services/jupyterhub/index.html).

# Access to a virtual desktop

1. Visit [https://jupyter.hpc.gwdg.de](https://jupyter.hpc.gwdg.de).
2. Log in with your academic cloud account that is associated with your NHR / SCC account.
3. Select the `Desktop` option with your desired settings. The screenshot below shows an example configuration to get a Desktop with a GPU.
4. Make sure to select the correct HPC account for the data / software you want to access. You can select the account in the `HPC Project (Username)` dropdown.
5. Press `Start`. After this the job for your desktop will be started and it should open up in your browser window soon.
6. If you run into any issues check out [Trouble Shooting](#trouble-shooting).

![image](https://github.com/user-attachments/assets/224b6a4c-3d81-4c18-9ba3-ec2b04ef88e7)

**Make sure to close down your session after you don't need the virtual desktop any longer. You can do this by clicking `Hub Control Panel` (on the top right of the window with the desktop) and then clicking on `Stop My Server`.**

# Usage, accessing data and software

After the desktop has started you can click on `Activities` to open either a terminal or a browser (assuming you have started a `Gnome` session).

Which filesystems you can access depends on which account you have chosen to connect to the desktop.
If you have chosen an account of a NHR project you can access NHR file systems, if you have chosen an account of a SCC project then you can access SCC file systems. In the following, I will focus on NHR, but everything should work similarly on SCC.

On NHR, you have access to your regular home directory, as well as to `/mnt/vast-nhr`. For example, this contains shared data for the `nim00007` project at `/mnt/vast-nhr/projects/data/nim00007`. The other data access is not consistent between `CPU` and `GPU` desktops:
- On a `CPU` desktop you have access to `/scratch-grete` and `/scratch-emmy` (and the corresponding locations `/mnt/lustre-grete`, `/mnt/lustre-emmy`) as usual.
- On a `GPU` desktop you don't have access to these shares and can only access data in your home directory or `/mnt/vast-nhr`. (I have talked to GWDG and this will be fixed eventually / out data organization on the cluster will be updated).

If you have a conda / (micro)mamba set-up on one of the fileshares you have access to, then you can directly use it. Otherwise you could set up [micromamba](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html) for an environment with visualization software (napari) in your home directory. [Fiji](https://imagej.net/software/fiji/downloads) also runs on the desktop, just download it to your home directory and use it as you would use it on your own desktop.

# Trouble Shooting

Here is the list of known issues and how to fix them.

1. Your virtual desktop does not start and instead you get an error message like this
![image](https://github.com/user-attachments/assets/0d37d90a-a343-4e2d-8cfa-71351ed2c967)

This is most likely due to some inconsistent settings stored in your browser cache.
In this case, please make sure to clear your browser cache or use a private window. This should fix the issue.

2. Copy-paste does not directly work between your laptop and the virtual desktop. You can use the `Remote Clipboard` button on the top right for this. However, this button only works after reloading the page with the virtual desktop in your browser. (Don't worry, it will go back to the same state as before). Then, you can copy and paste text back and forth via the field that pops up when pressing `Remote Clipboard`.

# Creating your own HPC Desktops

It is also possible to build a custom configuration for the HPC Desktop, e.g. we could create a version which has important software installed already. The original recipes for docker/singularity are locate at `/sw/viz/jupyterhub-nhr/juypter-containers/`. Further details are available [here](https://docs.hpc.gwdg.de/services/jupyterhub/create-own-juypterhpc-container/index.html).