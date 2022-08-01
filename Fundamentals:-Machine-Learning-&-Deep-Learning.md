The focus of our research is on deep learning methods for computer vision, and their application to microscopy image analysis.
The basis for this are machine learning and deep learning methods and their application to computer vision.

The most important machine learning and deep learning concepts are listed below. For a broader overview of these topics:
- The [Deep Learning for Computer Vision lecture @ Uni Goe](https://github.com/computational-cell-analytics/computational-cell-analytics/blob/main/teaching/dl-for-cv.md) (lecture recordings and exercises are [available in the private repo](https://github.com/computational-cell-analytics/cca-private/blob/main/README.md#deep-learning-for-computer-vision))
- The [Deep Learning book by Goodfellow et al](https://www.deeplearningbook.org) (a physical copy is also in my office)
- The standard text book on machine learning: [Bishop](https://www.microsoft.com/en-us/research/people/cmbishop/prml-book/) (but it's a pretty rigorous and difficult to understand book, most useful if you want to read upon a specific topic in detail, but probably not for a simple overview)

# Machine Learning

Deep learning is a sub field of machine learning. Very briefly, the goal of machine learning is to develop algorithms that can solve problems by learning from data (rather than prescribing rules as in "normal" programming).
Machine learning can be sub-divided into
- supervised learning: learn from example training data with labels (i.e. solutions for the training data, most often provided by human annotators).
- unsupervised learning: learn from training data without labels.
- reinforcement learning: learn interaction with an environment based on rewards provided by the environment.

Our focus is on supervised learning and techniques at the intersection of supervised and unsupervised learning, such as semi-supervised learning, weakly supervised learning and self supervised learning, which aim to reduce the amount of required labeled training data.
Some terminology: the terms `labels`, `annotations` and `ground-truth` are often used interchangeably to describe the targets in supervised learning.

Before deep learning took over, shallow learning methods were dominant. These methods are based on fixed features (which are hand-designed for a given problem), followed by a machine learning algorithm that learns the decision.
The most popular methods were [support vector machines](https://en.wikipedia.org/wiki/Support-vector_machine) and tree based methods like [random forests](https://en.wikipedia.org/wiki/Random_forest) and [gradient boosting](https://en.wikipedia.org/wiki/Gradient_boosting).

# Deep Learning (for Computer Vision)

The key idea behind deep learning is to jointly learn features and decision (also called "end-to-end learning") using artificial neural networks, a class of algorithms that is loosely inspired by biological neural networks. Here, "deep" refers to the fact that many layers of artificial neurons are stacked. Deep learning is the currently dominant paradigm in machine learning, following the success of deep neural networks in several important benchmark datasets around 2012, most importantly the success of AlexNet on the ImageNet Challenge (see next paragraph). At its core deep learning is based on optimizing large networks through stochastic gradient descent or variants thereof (for a recap of the basics please refer to the deep learning book or my lecture above).

Computer vision is one of the primary deep learning applications and where it also has advanced the state of the field very significantly. Consequently it is the main methodology used in our group and is widely used for advanced image analysis in microscopy.

## Convolutional Neural Networks

Convolutional neural networks (CNN) stack convolutional layers (which correspond to [convolutional filters](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision#convolutional-filters) with learned kernels), non-linear activations, downsampling (max pooling or strided convolution) and normalization layers. For image classification, the convolutional part of the network is followed by a few fully connected layers that in the end output a vector corresponding to the class probabilities.

The main driver between development of new CNN architectures have been image classification benchmarks, most notably [ImageNet](https://www.image-net.org/challenges/LSVRC/). The most commonly used architecture nowadays is [ResNet](https://arxiv.org/abs/1512.03385), which introduces residual connections to combat vanishing gradients, enabling building even deeper networks. Other important architectures include [AlexNet](https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html), which won the 2012 Image Net challenge starting the current wave of deep learning, [VGG](https://arxiv.org/abs/1409.1556) and [DenseNet](https://arxiv.org/abs/1608.06993), to name just a few.
CNNs are the default architecture for vision tasks because their "inductive biases", shift equivariance, local processing and pyramidial design, are a good fit to image data. Their architecture can be modified to make them applicable for other tasks than image classification, see for example the section on semantic segmentation below.

More recently, transformer based architectures are also being adopted for vision tasks, establishing an alternative to CNNs, in particular for large datasets. See the last section for more details.

## Semantic Segmentation

CNN architectures for classification take an image as input and output a vector (corresponding to the class probabilities). For semantic segmentation, the output should instead be of the same spatial shape as the input, where each pixel in the output corresponds to the class probabilities for the corresponding pixel in the input.

To this end the CNN architecture needs to be changed. One of the first approaches to this end was done by the [Fully Convolutional Network](https://arxiv.org/abs/1411.4038), which replaces the fully connected layers at the end of AlexNet with convolutional layers with kernel size 1, and upsamples them to obtain output of the same spatial shape as the input.

Subsequently more advanced segmentation architectures have been introduced that aim to preserve more spatial detail. Examples include presenting the input image at different resolutions ([Holistically-Nested Edge Detection](https://arxiv.org/abs/1504.06375)), using dilated convolutions ([DeepLab V1](https://arxiv.org/abs/1412.7062)) or encoder-decoder architectures ([U-Net](https://arxiv.org/abs/1505.04597)). The most commonly used architecture in medical imaging and microscopy is the [U-Net](https://arxiv.org/abs/1505.04597) / [3D U-Net](https://arxiv.org/abs/1606.06650), which is an encoder-decoder architecture that includes skip connections.
More recent approaches that are popular for natural images combine different designs, like [Deep Lab v3](https://arxiv.org/abs/1706.05587) that uses multi scale dilated convolution in an encoder-decoder architecture, or [Hierarchical Multi-Scale Attention for Semantic Segmentation](https://arxiv.org/abs/2005.10821), that uses multi-resolution representations of the input and combines them with a learned attention mask.
Very recently, transformer based architectures are also being explored for segmentation tasks (see last section).

## Object detection

Object detection describes the task of identifying individual objects in an image, by finding a bounding box and assigning a class per object. Here, one of the main difficulties is that the number of objects per image is a priori unknown.
The first widely used deep learning based methods for this task come from the R-CNN family, with the [Faster R-CNN](https://arxiv.org/abs/1506.01497) as the most recent iteration.

More recently, simpler single stage object detectors have gained popularity, for example [Retina Net](https://arxiv.org/abs/1605.06409) or [YOLO](https://www.v7labs.com/blog/yolo-object-detection) (linking to a blog post here because there are so many different versions of YOLO, each with its own paper, that it's hard to keep the overview).
Even more recently, transformer based architectures have emerged for the object detection task (see last section).


## Instance Segmentation

- Proposal based
  - [Mask r-cnn](https://openaccess.thecvf.com/content_iccv_2017/html/He_Mask_R-CNN_ICCV_2017_paper.html)
- Proposal free
  - FG + CC
  - BD + Watershed or graph clustering
  - Embedding based

## Transfer Learning & Domain Adaptation

## Limited, Weak and Self-supervision

## Transformers for Vision

https://sites.google.com/view/cvpr-2022-beyond-cnn