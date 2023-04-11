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

In instance segmentation the task is to find the (pixel) masks for all objects in the image, so finding a more fine-grained identification of objects compared to object detection. Similarly to object detection the main problem is that the number of objects is a-priori unknown, which in the case of instance segmentation also manifests as `label permutation invariance`. Briefly, this means that shuffling the labels in the instance segmentation (e.g. replacing 1 with 2 etc.) does not change the meaning of the segmentation. This property is not compatible with most simple loss function, which yield different results under label permutation. As a consequence instance segmentation cannot be (easily) formulated as an end-to-end learning problem. Two general approaches exist to deal with this issue:
- Proposal-based instance segmentation: these methods solve the object detection task and then predict a mask per predicted object. The mask prediction can just be seen as foreground background segmentation and is thus amenable to "normal" loss functions.
  - The most popular method is the [Mask R-CNN](https://openaccess.thecvf.com/content_iccv_2017/html/He_Mask_R-CNN_ICCV_2017_paper.html), which extends the Faster R-CNN to instance segmentation by adding another mask prediction head.
- Proposal-free instance segmentation: these methods first predict an intermediate representation (which can be learned from a "normal" loss function), and then produce the instance segmentation based on a post-processing operation (that is **not** included in the direct learning). Some example approaches are:
  - Foreground prediction (e.g. via semantic segmentation with a U-Net, see above) followed by [connected components](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision#connected-components--watershed). This approach runs into difficulties if the objects touch because they cannot be separated in this case. It is also not applicable to instance segmentation with occlusions (i.e. an object covered by something else that separates its parts in the image, e.g. a car occluded by a lamppost).
  - Boundary prediction (e.g. via semantic segmentation with a U-Net) followed by [watershed](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision#connected-components--watershed) or [graph clustering](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Image-Analysis-for-Microscopy#graph-based-instance-segmentation). This approach is applicable to touching objects, but relies on objects with discernible boundaries and is also not applicable in the case of occlusions.  
  - Pixel-wise embedding prediction followed by density clustering. These methods predict a vector per pixel that is then clustered to obtain the instances. Learning these embedding vectors can be achieved through different approaches, for example [using a loss function without explicit spatial component based on metric learning](https://arxiv.org/abs/1708.02551) or [using a loss function with an explicit spatial component](https://openaccess.thecvf.com/content_CVPR_2019/html/Neven_Instance_Segmentation_by_Jointly_Optimizing_Spatial_Embeddings_and_Clustering_Bandwidth_CVPR_2019_paper.html). The instance segmentation is then obtained with a clustering algorithm, in most cases density based clustering like [Mean Shift](https://en.wikipedia.org/wiki/Mean_shift) or [HDBSCAN](https://towardsdatascience.com/a-gentle-introduction-to-hdbscan-and-density-based-clustering-5fd79329c1e8). Many other [domain specific embedding based instance segmentation approaches](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Image-Analysis-for-Microscopy#embedding-based-instance-segmentation) exist. Overall this approach is the most flexible one that can deal with touching objects and occlusions, but is also more complex and harder to scale than the two previous approaches.

## Reducing the need for training data

Creating (manual) annotations for supervised training is time-consuming and expensive; and supervised deep learning approaches need a lot of training data for obtaining good results. Consequently not having sufficient data with labels is a very common problem.
Several learning paradigms have been developed to tackle these issues, in the following we will explain the most relevant ones for our research.

### Transfer Learning & Domain Adaptation

A very common approach to reduce the training data is `transfer learning`: pre-train a model on a large source dataset (with many labels) and then fine-tune it on the target dataset using the available labels.
What exactly "fine-tuning" means depends on the type of transfer: for example to transfer to a classification task with different classes the last few classification layers would be replaced and then updated (usually while keeping the rest of the network frozen).
In the case of transferring a classification model to segmentation or object detection the model is used as "backbone" with several new layers added to solve the new task.

We are mostly interested in the case of `domain adaptation`, a special transfer learning case where the task is exactly the same, i.e. same task category (e.g. semantic segmentation) and same number of classes (e.g. dog, cat, mouse), but the data distribution changes, for example transferring a model from natural images to drawings. Besides fine-tuning, there are two common approaches to domain adaptation: input or feature alignment between source and target domain and self-training / pseudo-labeling on the target domain. The first approach can for example be executed using Cycle GANs or similar generative methods for domain transfer (and they are not so relevant for our research). The second approaches uses very similar techniques for self-training / pseudo-labeling as in semi-supervised learning. A very good overview of how these ideas are applied in domain adaptation is given in [AdaMatch](http://arxiv.org/abs/2106.04732).

The wiki on [domain adaptation in microscopy](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Image-Analysis-for-Microscopy#domain-adaptation) offers for more examples (specific to the application we care about most). In general, transfer learning and domain adaptation are good approaches if a source dataset (with labels) similar to your target dataset exists. However, this is not always be the case. But don't fret, other methods for training with fewer labels may be applicable; check out the next sections!

### Semi-supervised learning

Semi-supervised learning makes use of both labeled and unlabeled data via a supervised loss function (only applied to the labeled data) and an unsupervised loss function (applied to the unlabeled data). The goal is to leverage information from the unlabeled data in conjunction with the labeled data.

Many semi-supervised learning methods use some form of self-training / pseudo-labeling: model predictions on the unlabeled data are used as "pseudo-labels" to train the model there. This may sound like a dog chasing it's own tail (naively, the model would just reproduce it's own predictions), but it works because of different tricks, for example: using differently augmented versions of the input for pseudo-label and model prediction, using an average of the model weights for predicting the pseudo-labels, or only using pseudo-labels with a high confidence. These tricks are often combined.

This idea for semi-supervised learning was introduced in the "original" [pseudo-labeling paper](https://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.664.3543). For a long time the [mean teacher](https://arxiv.org/abs/1703.01780) method, which uses average model weights for pseudo-label prediction, was the best performing approach. A good overview of earlier semi-supervised methods can also be found in [this blog post](https://lilianweng.github.io/posts/2021-12-05-semi-supervised/).

More recently, methods that use weak-and-strong augmentations for the pseudo-label prediction have been introduced and show even better performance. The method that has popularized this idea for classification is [FixMatch](http://arxiv.org/abs/2001.07685), which has been extended to segmentation by [UniMatch](http://arxiv.org/abs/2208.09910), and to domain adaptation by [AdaMatch](http://arxiv.org/abs/2106.04732) (see also previous section).

### Weakly supervised learning

The goal of weakly-supervised learning is to use a cheaper form of labels for training. For example, it is much easier to generate bounding box annotations compared to detailed instance masks. So an example for a weak learning strategy for instance segmentation is a method that can be trained from bounding boxes. 

Naturally, the type of weak labels and the required method design depend on the task. Some examples are: 
- [OmniDETR: uses points, image tags and bounding boxes without class label for object detection](https://arxiv.org/abs/2203.16089)
- [SPOCO: uses sparse instance mask annotations for instance segmentation](https://arxiv.org/abs/2103.14572)
- [using bounding boxes for instance segmentation](https://arxiv.org/abs/1603.07485)
- [using instagram hashtags as labels for image classification](https://arxiv.org/abs/2201.08371)

### Self-supervised learning

The goal of self-supervised learning is to learn a good representation for a given task without using (explicit) labels, by instead using a *pretext task* that can be formulated without labels. The pretext task needs to be designed so that the model learns features useful for solving the actual task of interest. Similar to transfer learning, a model pre-trained using self-supervised learning is fine-tuned for the actual task with a few labels.

The most common approach to self supervised-learning are contrastive methods. They predict a representation / embedding vector per sample and then apply a loss function that attracts samples that should be close to each other (positive pairs) and repels samples that should be far from each other (negative pairs). Since we do not have access to labels to define which samples should be close or far, we instead use pairs of samples that come from the same image under different augmentations as positives, and pairs from different images as negatives. The attraction and repulsion between positive and negative pairs is expressed through the InfoNCE loss, that was introduced by [CPC](https://arxiv.org/abs/1807.03748), an earlier and more complex method for self-supervised learning.

The current version of contrastive self-supervised methods have been popularized by the SimCLR and MoCo methods:
- [SimCLR](https://arxiv.org/abs/2002.05709?context=stat.ML) / [SimCLR v2](https://arxiv.org/abs/2006.10029)
- [MoCo](https://arxiv.org/abs/1911.05722) / [MoCo v2](https://arxiv.org/pdf/2003.04297.pdf) / [MoCo v3](https://arxiv.org/pdf/2104.02057.pdf)

Due to the need for negative pairs in the InfoNCE loss these methods need large batch sizes in order to provide enough negative pairs. This makes the training computationally expensive (SimCLR), or requires introduction of a memory bank (MoCo), which enables training with smaller batch sizes but increases the complexity of the method. Negative pairs are required in order to prevent mode collapse of the model predictions -- without them predicting the same representation independent of the input data would yield the optimal loss.

However, subsequent work has shown that negative pairs are actually not required if some simple modification during training are taken to prevent collapse. This has first been demonstrated by [BYOL](https://arxiv.org/abs/2006.07733), which uses a teacher model with average weights for predicting target representations. The [SimSiam](https://arxiv.org/abs/2011.10566) method has simplified this approach even more, and shows that it is sufficient to prevent gradient updates for one version of the (identical) model predicting representation to avoid collapse. Both approaches make self-supervised training considerably cheaper and easier to implement.

There are many resources that proved a more in-depth discussion of contrastive learning approaches:
- [Lilian Weng's blog](https://lilianweng.github.io/posts/2021-05-31-contrastive/) (in-depth explanation, highly recommended for understanding the underlying concepts and math)
- [Contrastive Loss Explained](https://towardsdatascience.com/contrastive-loss-explaned-159f2d4a87ec) (an explanation of the InfoNCE loss)
- [SimCLR Explained](https://www.casualganpapers.com/self-supervised-contrastive-representation-learning/SimCLR.html) / [SimSiam Explained](https://www.casualganpapers.com/self-supervised-contrastive-learning-siamese-networks/SimSiam-explained.html) (good explanation of these two papers from casual gan papers)

Another approach to self-supervised learning is to mask parts of the input and use reconstruction of the masked parts as the pretext task. This approach has long been inferior to contrastive self-supervised learning, but the [Masked Auto Encoder](https://arxiv.org/abs/2111.06377??) has recently shown that using high masking ratios and vision transformers (see next section) for this task can result in state-of-the-art results for self-supervised training. More recent work has generalized this approach to masked prediction of representations from a teacher model, and has shown that this approach works for self-supervised learning for vision, audio and text, in [data2vec](http://arxiv.org/abs/2202.03555) and [data2vec2](http://arxiv.org/abs/2212.07525).

## Transformers for Vision

CNNs have long been the dominant architecture for computer vision. However, in natural language processing (NLP) the dominant architecture is the [transformer](https://arxiv.org/abs/1706.03762?amp=1), which underlies all recent large generalist NLP models (e.g. [Bert](https://arxiv.org/abs/1810.04805), [GPT-3](https://arxiv.org/abs/2005.14165), [LaMDA](https://arxiv.org/abs/2201.08239)). Transformers are sequence to sequence models, that can model the interaction between elements of the sequence using a learned attention weighting mechanism.
This success has spurred the adoption of transformers in computer vision as well, starting with the [Vision Transformer](https://arxiv.org/abs/2010.11929) (ViT). It divides the input images into 16x16 patches and brings these patches into a linear sequence, which forms the input to the transformer. While transformers don't have most of the "intuitive" inductive biases that make CNNs a good fit to image data, they seem to be able to [learn better representations for large training datasets](https://arxiv.org/abs/2106.04560). 

Subsequently, transformer architectures have also been explored for many other vision tasks, for example object detection. Here, [DETR](https://arxiv.org/abs/2005.12872) has been the first transformer based architecture. Compared to CNN based architectures for object detection it achieves a simpler overall approach and can learn object detection in an end-to-end manner. [Deformable DETR](https://arxiv.org/abs/2010.04159) improves this approach further by introducing deformable attention and multi-resolution attention that work better for small objects. Later work has also explored [vision transformers with "simple" decoders](https://arxiv.org/abs/2203.16527) (where the decoder here refers to the part of the architecture solving the detection problem) and has shown that this simpler approach can lead to better results, in particular when combined with [masked auto encoder pretraining](https://arxiv.org/abs/2111.06377??) (see also self-supervised section above).

Transformers are also in use for semantic segmentation tasks. Here, the first approaches relied on multi-scale architectures, for example in form of the [Swin Transformer](https://arxiv.org/abs/2103.14030) and [Pyramidal Vision Transformer](https://arxiv.org/abs/2102.12122). In line with similar work for object detection (see discussion of the [simple decoder paper](https://arxiv.org/abs/2203.16527) above), later work shows that good performance can also be reached with a simple decoder, for example in [UneTR](https://arxiv.org/abs/2103.10504). Instance segmentation has also been addressed with transformers, for example by [MaxDeepLab](https://arxiv.org/abs/2012.00759).

Many other tasks have been tackled with transformers now, also including [tracking](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Image-Analysis-for-Microscopy#tracking), for example using the DETR based [TrackFormer](https://arxiv.org/abs/2101.02702) architecture.

The rise of transformers for vision has also fueled the hope that more universal models for vision, i.e. models that can be trained on a large initial dataset and then be applied with minimal fine-tuning to downstream tasks, are feasible; mirroring the recent developments of such models (also called foundational models) in NLP. First steps towards this goal are marked by [CLIP](https://arxiv.org/abs/2103.00020), which trains a large model on joint vision and text tasks, and [Florence](https://arxiv.org/abs/2111.11432), which extends the ideas behind CLIP.

For a broader overview of vision transformers and their application to many computer vision tasks check out the [Beyond CNN workshop from CVPR 2022](https://sites.google.com/view/cvpr-2022-beyond-cnn).