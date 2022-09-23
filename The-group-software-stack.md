Our group is developing a couple of software packages for microscopy image analysis. The general strategy is to use functionality available in [the standard libraries from the python scientific stack](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Python-&-Libraries#python-libraries) if possible and extend this functionality for more specialized needs. Many of these tools have been developed during my PhD / PostDoc with [Anna Kreshuk](https://www.embl.org/groups/kreshuk/) and are still used and jointly maintained with her group.

The figure below shows an overview of our tools and their relation:
![software-stack-overview](https://user-images.githubusercontent.com/4263537/191738419-62a6e62e-80f2-4b80-bc57-aac17a22f8d5.jpg)

## Deep learning

- [torch_em](https://github.com/constantinpape/torch-em): a library for training neural networks for segmentation tasks in microscopy image analysis. Based on pytorch and supports easy export of models into the bioimage.io model format.
- [bioimage.io](https://bioimage.io/#/): a community effort to establish a common format for neural networks for microscopy image analysis and provide a resources for sharing pretrained models. 
  - [bioimageio.core](https://github.com/bioimage-io/core-bioimage-io-python): the python library to download, run and create bioimage.io models

## Instance segmentation & image analysis

- [nifty](https://github.com/DerThorsten/nifty): a c++ library that implements graph-based instance segmentation and general purpose image analysis methods (which are missing from other libraries). The library was mainly developed by Thorsten Beier, with significant contributions from me.
- [affogato](https://github.com/constantinpape/affogato): a c++ library that implements affinity based instance segmentation.
- [elf](https://github.com/constantinpape/elf): a python library for instance segmentation and image analysis functionality. Provides convenient wrappers around `nifty` and `affogato` functionality, as well as other functionality missing from scikit-image etc.

## Large data processing & visualization

- [cluster_tools](https://github.com/constantinpape/cluster_tools): a python library for image analysis on large volumetric microscopy data. Runs locally or on slurm HPC systems and makes use of `elf` functionality internally.
- [mobie](https://github.com/mobie/mobie-viewer-fiji): a Fiji plugin for browsing large microscopy data that can be streamed from the local filesystem or the cloud.
  - [mobie-python](https://github.com/mobie/mobie-utils-python): a python library for creating mobie-compatible data. Makes use of `cluster_tools` for copying and processing large data.

## Example applications 

TODO