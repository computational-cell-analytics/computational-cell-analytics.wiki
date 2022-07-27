The focus of our research is on deep learning methods for computer vision, and their application to microscopy image analysis.
The basis for this are machine learning and deep learning methods and their application to computer vision.

The most important machine learning and deep learning concepts are listed below. For a broader overview of these topics:
- The [Deep Learning for Computer Vision lecture @ Uni Goe](https://github.com/computational-cell-analytics/computational-cell-analytics/blob/main/teaching/dl-for-cv.md) (lecture recordings and exercises are [available in the private repo](https://github.com/computational-cell-analytics/cca-private/blob/main/README.md#deep-learning-for-computer-vision))
- The [Deep Learning book by Goodfellow et al](https://www.deeplearningbook.org) (a physical copy is also in my office)
- The standard text book on machine learning: [Bishop](https://www.microsoft.com/en-us/research/people/cmbishop/prml-book/) (but it's a pretty rigorous and difficult to understand book, most useful if you want to read upon a specific topic in detail, but probably not for a simple overview)

# Machine Learning

https://en.wikipedia.org/wiki/Random_forest

# Deep Learning (for Computer Vision)

## Convolutional Neural Networks

- [AlexNet](https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html)
- [ResNet](https://arxiv.org/abs/1512.03385)

## Semantic Segmentation

- [Fully Convolutional Network](https://arxiv.org/abs/1411.4038)
- [U-Net](https://arxiv.org/abs/1505.04597) / [3D U-Net](https://arxiv.org/abs/1606.06650)
- DeepLab: [Deep Lab v3](https://arxiv.org/abs/1706.05587)
- [Hierarchical Multi-Scale Attention for Semantic Segmentation](https://arxiv.org/abs/2005.10821)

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