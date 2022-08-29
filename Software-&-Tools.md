# General Purpose Tools & Software

## Linux, Shell etc.

- tmux, screen
- ssh

## git

## Editors & IDEs

We mostly use python and I recommend to use the [PyCharm](https://www.jetbrains.com/pycharm/) IDE to write python programs. It has [a good tutorial](https://www.jetbrains.com/help/pycharm/quick-start-guide.html) and you can also [apply for an educational license](https://www.jetbrains.com/community/education/#students) to use the advanced features of the pro version for free.

For other languages I would also recommend the IDEs from jetbrains: [CLion](https://www.jetbrains.com/clion/) for C++ and [intelliJ](https://www.jetbrains.com/idea/) for Java. If you prefer a more barebones and customizable editor, [vim](https://www.vim.org/) is probably your tool of choice; it's also the editor I use, but unless you have some experience with it already I would always recommend to use an IDE!

## jupyter notebok


# Image Analysis Software

Data analysis for microscopy images is often done by biologists or other researchers that don't have much computational expertise. Hence, it is important to implement and provide analysis methods in easy to install tools that can be used in a "point and click" manner, i.e. with a graphical user interface and without the need for scripting.
There are many such tools for different domains / applications in microscopy analysis; we will focus on the three most relevant tools for our purposes here. To explore other tools, check out the [image.sc forum](https://forum.image.sc/), which is the main place for discussions in the microscopy image analysis community.

## Fiji / ImageJ

[Fiji](https://fiji.sc/) is the most widely used tool for microscopy image analysis. It is java based and is build on top of ImageJ, but extends it with a well maintained plugin system that enables developers to publish their analysis tools and algorithms so that they can be easily accessed by users.
However, the fact that Fiji is java based makes it difficult to integrate deep learning based approaches, which are mostly used via python libraries such as pytorch or tensorflow. This problem has recently been addressed for inference, for example by [DeepImageJ](https://deepimagej.github.io/deepimagej/), which is also compatible with the biomiage.io modelzoo (see below). However, for training it is still an unsolved issue.

### BigDataViewer & MoBIE

TODO

## Ilastik

[Ilastik](https://www.ilastik.org/) is a python based tool that is mainly focused on delivering machine learning based solutions for [semantic segmentation](https://www.ilastik.org/documentation/pixelclassification/pixelclassification), [foreground based instance segmentation](https://www.ilastik.org/documentation/objects/objects), [boundary based instance segmentation](https://www.ilastik.org/documentation/multicut/multicut) and [tracking](https://www.ilastik.org/documentation/tracking/tracking).
The key idea behind ilastik is to enable users to interactively train the machine learning classifier on their data.

### Neural Network Workflow & BioImage.IO

Interactive training of neural networks is much more challenging compared to shallow learning based approaches due to the requirement for much more data and much longer training times. For this reason ilastik currently only supports [a neural network inference workflow](https://www.ilastik.org/documentation/nn/nn), that can use pre-trained models from the [BioImage.IO modelzoo](https://bioimage.io/#/). 
In the future, the goal is to also implement [Domain Adaptation based workflows](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Image-Analysis-for-Microscopy#domain-adaptation), e.g. based on Shallow2Deep, to enable efficient fine-tuning of models for the user data.

## Napari

The goal of [napari](https://napari.org/stable/) is to become a general purpose tool for image analysis, similar to Fiji (see above). Napari is python based, which makes it much easier to integrate deep learning based methods. It also contains a plugin system and the available plugins are published on [napari hub](https://www.napari-hub.org/).

Furthermore, napari can be used as a library in python and is very useful for any visualisation purposes because it is a very versatile and easy to use visualisation tool, which has been sorely lacking in the python ecosystem.


## Data Formats

TODO

### Tif

### HDF5

### N5, Zarr & OME-Zarr

