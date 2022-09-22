Our group is developing a couple of software packages for microscopy image analysis. The general strategy is to use functionality available in [the standard libraries from the python scientific stack](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Python-&-Libraries#python-libraries) if possible and extend this functionality for more specialized needs. Many of these tools have been developed during my PhD / PostDoc with [Anna Kreshuk](https://www.embl.org/groups/kreshuk/) and are still used and jointly maintained with her group.

The figure below shows an overview of our tools and their relation:
![software-stack-overview](https://user-images.githubusercontent.com/4263537/191738419-62a6e62e-80f2-4b80-bc57-aac17a22f8d5.jpg)

## Deep learning

- [torch_em](https://github.com/constantinpape/torch-em): a library for training neural networks for segmentation tasks in microscopy image analysis. Based on pytorch and supports easy export of models into the bioimage.io model format.
- [bioimage.io](https://bioimage.io/#/): a community effort to establish a common format for neural networks for microscopy image analysis and provide a resources for sharing pretrained models. 
  - [bioimageio.core](https://github.com/bioimage-io/core-bioimage-io-python): the python library to download, run and create bioimage.io models

## Instance segmentation & image analysis

- [nifty](https://github.com/DerThorsten/nifty): 
- [affogato](https://github.com/constantinpape/affogato):
- [elf](https://github.com/constantinpape/elf): 

## Large data processing & visualization

- [cluster_tools](https://github.com/constantinpape/cluster_tools):
- [mobie](https://github.com/mobie/mobie-viewer-fiji):
  - [mobie-python](https://github.com/mobie/mobie-utils-python):

## Example applications 

TODO