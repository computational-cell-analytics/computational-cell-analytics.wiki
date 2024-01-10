The main programming language we use for our research is python. Below you find an overview on how to install python, manage python environments and install packages, as well as an overview of the most important libraries for our research. A more comprehensive overview of python for scientific computing for students in Goettingen is also available from the Gipp Lab [here](https://gipplab.org/students-corner/wiki/). (You need a Goettingen student mail address to register.)

# Installing python: Conda, Pip & Co

There are many different ways to install python, manage python environments and install python packages. For our purposes the recommended way is using `mambaforge`, which is one of the fastest and most lightweight solutions. To understand what `mambaforge` is we first need to cover some basics:
- `conda` is a python package manager (technically it supports many other languages too, not only python!), which also manages different environments. Having different environments enables running applications that require different python versions or have incompatible dependencies.
- `mamba` is a re-implementation of `conda` in C++. It is fully compatible with `conda` (which means you can use both `mamba` and `conda` to work on the same environment) and has almost exactly the same command line interface as `conda`. It is significantly faster than `conda`.
- `conda-forge` is an open-source repository for conda packages (i.e. packages that can be installed via `conda` or `mamba`). It is free to use, unlike the commercial Anaconda repository (which is maintained by the company that has initially developed `conda`; note that `conda` itself is open-source and free!).
- Finally, `mambaforge` is a distribution of `conda` and `mamba` that uses `conda-forge` as the default repository for conda packages. We use it because it offers all the advantages of `conda`, is fast and free-to-use.

## Installing mambaforge

You can download `mambaforge` from [here](https://github.com/conda-forge/miniforge#mambaforge) and then install it following [these instructions](https://github.com/conda-forge/miniforge#install). For more information on python environments etc., check out [this overview article](https://jni.github.io/using-python-for-science/intro-to-environments.html).

## Using mamba/conda

Once you have installed `mambaforge`, you can create new environments, activate environments and install packages using the `mamba` command. Here are some first steps and important notes:
- After installation, you will have the `base` environment, which you can activate with the command `mamba activate`. You should avoid installing any packages (there are some exceptions, but only do this if you know what you're doing!) into this environment, since dependency issues in `base` can make the complete conda installation (`mambaforge` installation in our case) incompatible.
- Use the command `mamba create` to create a new environment. For example `mamba create -n my-env numpy` will create a new environment called `my-env` and will install numpy (and its dependencies) into it.
- You can activate this new environment via `mamba activate my-env` and then install new packages into it via `mamba install`. For example `mamba install napari` will install napari into the environment. If the package you want to install is not available from the default conda-forge repository, you can add custom repositories (called "channels") by adding `-c <CHANNEL_NAME>` to the command. For example, `mamba install -c pytorch pytorch torchvision` will install the packages `pytorch` and `torchvision` from the `pytorch` channel.
- You can also use `pip`, the most commonly used python package manager, to install packages into a conda environment. Just activate the correct environment and run `pip install ...`. Please note that it's preferable to install packages via conda/mamba since installation via pip may lead to version conflicts; so only install via pip if the package you want is not available via conda. 

For more details on how to use conda/mamba, check out [the conda tutorial](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html) or [this introduction](https://astrobiomike.github.io/unix/conda-intro). You can just replace `conda ...` with `mamba ...` and the command will work the same in almost all cases. In the rest of the wiki I will always refer to conda and conda environments because they are more commonly used. Just remember that mamba works the same as conda.

# Python Libraries

We use python for most data analysis tasks, from arranging data on disk, to data preprocessing, to training deep learning models.
You should have good knowledge of python, its standard libraries and the most important python data science libraries, in particular `numpy` and `matplotlib`.
There are many online resources available for improving your python skills. In particular recommended are:
- [Python Tutorial: for basics of python](https://www.pythontutorial.net/)
- [Python Data Science Handbook: for numpy, pandas and matplotlib](https://jakevdp.github.io/PythonDataScienceHandbook/)

<!--- Juan's book is still WIP
- https://jni.github.io/using-python-for-science/book-intro.html
--->

## Deep Learning

We use [PyTorch](https://pytorch.org/) as the main library for deep learning. For segmentation and classification tasks (in bioimage analysis) the library [torch_em](https://github.com/constantinpape/torch-em) developed by me implements most important functionality. See also [the group software stack](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/The-group-software-stack).

### mmdetection

Another important task in deep learning is object detection. The two most popular libraries for this are [detectron2](https://github.com/facebookresearch/detectron2) and [mmdetection](https://github.com/open-mmlab/mmdetection).
We recommend using `mmdetection`, which is more flexible than `detectron2`.

To set up `mmdetection` on our cluster follow these steps (assuming that you use `mamba`):
1. create conda environment: `mamba create –-name <NAME> python=3.8 -y`
2. activate the environment: `mamba activate <NAME>`
3. install pytorch and cuda: `mamba install pytorch=*=*cuda* torchvision -c pytorch`
4. install mmdetection and dependencies: `pip install -U openmim`
5. `mim install mmengine`
6. `mim install "mmcv-lite>=2.0.0rc1"`
7. `mim install mmdet`

#### Things you should know about `mmdetection`

1. Be aware of different `mmdet` versions! Different versions require different config file styles. Make sure you use `mmdet 3.x`(or the lastest) and get the respective config file from Git `mmdetection/configs`
2. Object detection with `mmdet` cannot handle “empty” annotations during training. If you have images/video frames with no annotations/objects, remove them from the annotation file(s). 
3. You can build and install `mmdet` via `openmim`, which is recommended. That is okay and easier in the beginning. The downside is that you need to download config files and checkpoints (of pre-trained networks) in advance and store them somewhere in your `/scratch/usr/$NAME` directory because our GPUs do not have internet access. 
4. If you want to customize a config because, for example, you train on a custom dataset, create a new config, such as “my_config.py”, store it in your `home/work/$NAME` directory, and inherit the *primary* config file from your scratch directory. With that, you can make sure that you don’t touch the primary config, but overwrite specific keys in your own config. 
5. Primary files can be found in `mmdetection/configs/_base_/models` on mmdetection Git.


## Napari

napari is a python based image viewer that is specifically designed for multidimensional data and microscopy.
You can find instructions for how to install and use it here: https://napari.org/stable/.

## Other libraries
