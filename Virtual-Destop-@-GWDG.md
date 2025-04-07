GWDG now offers a virtual desktop solution, that let's you use a linux desktop with access to the clusters (both SCC and NHR) in the browser. With it, you can for example use napari or Fiji to visualize data that is stored on the cluster, or quickly annotate data with `micro_sam` (you can get a desktop with a GPU!).

This system is still quite new, so not everything may work as expected. If you run into any issues, please report them in the group channel on matrix (`CCA`), or directly in the `hpc` channel.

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
- On a `GPU` desktop you don't have access to these shares and can only access data in your home directory or `/mnt/vast-nhr`. (I have asked GWDG if this can be fixed).

If you have a conda / (micro)mamba set-up on one of the fileshares you have access to, then you can directly use it. Otherwise you could set up [micromamba](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html) for an environment with visualization software (napari) in your home directory. [Fiji](https://imagej.net/software/fiji/downloads) also runs on the desktop, just download it to your home directory and use it as you would use it on your own desktop.

# Trouble Shooting

Here is the list of known issues and how to fix them.

1. Your virtual desktop does not start and instead you get an error message like this
![image](https://github.com/user-attachments/assets/0d37d90a-a343-4e2d-8cfa-71351ed2c967)

This is most likely due to some inconsistent settings stored in your browser cache.
In this case, please make sure to clear your browser cache or use a private window. This should fix the issue.

2. Copy-paste does not work between your laptop and the virtual desktop. This is a known issue and I am currently not aware of a way to fix it (there is a button `Remote Clipboard` that should address the issue, but it doesn't do anything for me). For now, I suggest you open up Firefox in the virtual desktop and then use it to copy paste commands etc. in there.