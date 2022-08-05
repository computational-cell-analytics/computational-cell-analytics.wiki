Image analysis for microscopy is concerned with (semi-)automatically answering quantitative research questions that can be derived from microscopy image data by using [classical computer vision methods](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision) and [machine learning / deep learning](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning).
Similar methods are also used for the analysis in medical imaging (CT, MRI, etc.) to assist diagnostics, though the detailed analysis requirements differ (for example analysis of anatomical features / organs rarely requires instance segmentation).


# Segmentation

Segmentation is often the prerequisite to downstream analysis task in order to answer questions about the populations of cells, organelles, etc. in the microscopy images. For this reason we often require instance segmentation to reason about individual objects.


## Shallow Methods & Interactive Segmentation

A common problem in microscopy is that no ground-truth annotations for the data to be analyzed are available, and also finding pre-trained models or similar data with annotations for the task at hand is often not possible due to the large number of different microscopy modalities and specimen.

For this reason methods that are based on shallow learning have been very popular, because they require much less labels, and can also be trained in an interactive fashion due to much smaller training times compared to deep learning. For semantic segmentation, the core idea is to compute [convolutional filters](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision#convolutional-filters) for the input image and then use the filter responses per pixel as features for a [shallow classifier](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#machine-learning), e.g. Random Forest that learns to predict the semantic class per pixel.

This idea can be implemented in easy to use software like [ilastik](https://www.ilastik.org/), which also makes it available to users without any coding experience. In particular, ilastik has the [PixelClassificationWorkflow](https://www.ilastik.org/documentation/pixelclassification/pixelclassification) for interactive semantic segmentation.


## Semantic Segmentation

If enough training data is available, deep learning methods are state-of-the-art for semantic segmentation in microscopy. The methods used are similar to [semantic segmentation for natural images](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#semantic-segmentation), but the predominant CNN architecture is the 
[U-Net](https://arxiv.org/abs/1505.04597) / [3D U-Net](https://arxiv.org/abs/1606.06650). It has recently been shown by the authors of [nn-U-Net](https://www.nature.com/articles/s41592-020-01008-z) that if trained correctly, the U-Net is still state-of-the-art for most medical imaging tasks (and this likely also holds for microscopy), even though it dates back to 2014/15. nn U-Net also introduces a pipeline for robust U-Net training.
More recently, [transformers](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#transformers-for-vision) have been adopted for semantic segmentation in microscopy as well, in particular the [UNeTR](https://arxiv.org/abs/2103.10504) architecture.

### Data Augmentation

TODO

### Imbalanced Segmentation Problems

TODO


## Instance Segmentation

As discussed in the previous [instance segmentation section](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#instance-segmentation), this task is usually solved in two steps, first by predicting an intermediate representation (that can be learned in a differentiable fashion), followed by post-processing (that cannot be learned jointly!) to extract the instances from the intermediate evaluation.

The most straight-forward approach to this task is via foreground prediction (see the previous section) followed by thresholding and [connected components](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision#connected-components--watershed). However, this approach falls short for touching objects (since they cannot be separated by connected component labeling). In this case the easiest approach is to also predict object boundaries (again using semantic segmentation) and then subtract the boundary predictions from foreground predictions before applying connected components.

For the case of cell segmentation in light microscopy the images often have multiple channels, where one channel marks the nucleus and another marks cell membranes. In this case the cell segmentation problem can be solved with a [seeded watershed](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision#connected-components--watershed), where the nucleus segmentation is used as seeds and a boundary prediction based on the membrane channel as height map is used for seeds. For example, this approach has been successful applied for [cell segmentation in immunofluorescence](https://onlinelibrary.wiley.com/doi/full/10.1002/bies.202000257) and even in a [generalist approach for cell segmentation](https://www.nature.com/articles/s41587-021-01094-0) (see section below for more details).

### Graph-based instance segmentation

Another approach to instance segmentation that relies on boundary predictions (see previous section) is graph-based instance segmentation. In this case the data is transformed into a graph representation, either by directly representing the pixel data as a grid graph, or by first computing [superpixels](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundametals:-Classical-Computer-Vision#superpixels) and using those to derive a region adjacency graph, in which each node corresponds to a superpixel and two nodes are connected via an edge if their respective superpixels are spatially adjacent. The boundary predictions are then used to derive edge weights (attractive for low boundary evidence, repulsive for high boundary evidence) and the graph is partitioned based on the edge weights. Finally, the resulting partition is projected back to the image in order to obtain the instance segmentation.
This approach is particularly suitable for segmenting very dense objects, i.e. instance segmentation without any (or very little) background. Prime examples are [neuron segmentation in electron microscopy](https://www.nature.com/articles/nmeth.4151) or [cell segmentation in tissue](https://elifesciences.org/articles/57613).  

Graph based instance segmentation can also be formulated based on [affinity predictions](https://arxiv.org/abs/1706.00120), which are similar to boundary predictions, but instead of predicting for each pixel whether it's part of a boundary or not predict whether it's part of a boundary across a given direction. Some of my previous work has explored instance segmentation with this approach via fast partitioning approaches [directly from pixels](https://openaccess.thecvf.com/content_ECCV_2018/html/Steffen_Wolf_The_Mutex_Watershed_ECCV_2018_paper.html) and [from pixels or superpixels](https://openaccess.thecvf.com/content/CVPR2022/html/Bailoni_GASP_a_Generalized_Framework_for_Agglomerative_Clustering_of_Signed_Graphs_CVPR_2022_paper.html).

For a more thorough overview of these graph-based approaches please refer to [my PhD thesis](https://archiv.ub.uni-heidelberg.de/volltextserver/30147/), in particular Chapter 2, which gives an overview of superpixel based methods and Chapter 3, which deals with scaling these approaches to large volumetric.

### Embedding-based instance segmentation

Rather than relying on foreground and/or boundary predictions, instance segmentation can also be tackled by predicting an intermediate embedding that can be post-processed to obtain an instance segmentation. Several ideas and methods exist that follow this approach, for example:
- predicting an embedding that is suitable for density clustering ([SPOCO](https://openaccess.thecvf.com/content/CVPR2022/html/Wolny_Sparse_Object-Level_Supervision_for_Instance_Segmentation_With_Pixel_Embeddings_CVPR_2022_paper.html), [EmbedSeg](https://arxiv.org/abs/2101.10033))
- predicting shape descriptors for convex shapes that are turned into instances via non-maximum suppression ([StarDist](https://arxiv.org/abs/1806.03535))
- predicting the distance gradient field ([CellPose](https://www.nature.com/articles/s41592-020-01018-x))
- predicting implicit segment masks for each pixel ([PatchPerPix](https://arxiv.org/abs/2001.07626))

Another approach that does not quite fit any of the categories above is the [Flood Filling Network](https://www.nature.com/articles/s41592-018-0049-4), which recurrently predicts the current object mask. This method is popular for neuron segmentation in EM, but suffers from a much higher computational complexity than other methods because it needs to run an inference pass per neuron in the volume, rather than performing a single pass as in the other approaches.  

## Learning with Minimal Supervision

As mentioned before, one of the main problems in microscopy image analysis is that sufficient training data or pre-trained models are often not available, making supervised training of suitable models or [transfer learning](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#transfer-learning--domain-adaptation) very challenging.
In a recent effort [BioImage.IO](https://bioimage.io/) aims to change this by building an open-source model-zoo for microscopy image analysis where researchers can share pre-trained models and datasets.

Still, due to the large variety of microscopy imaging modalities developing methods that can work with much less training data than conventional supervised approaches ("minimal supervision") are highly desirable.

### Generalist Methods

The first strategy towards this goal is to build generalist models, i.e. models that can solve a given task (e.g. cell instance segmentation) for a broad range of modalities. Some of the most recent examples for such efforts are:

- cellpose and recent variants ([cellpose v1](https://www.nature.com/articles/s41592-020-01018-x), [cellpose v2](https://www.biorxiv.org/content/10.1101/2022.04.01.486764v1), [omnipose](https://www.biorxiv.org/content/10.1101/2021.11.03.467199v4)): these models are trained for cell instance segmentation in light microscopy, making use of a very large and diverse dataset.
- [Mesmer](https://www.nature.com/articles/s41587-021-01094-0): also tackles cell instance segmentation in light microscopy, but targets data with nucleus and cell soma markers to apply an instance segmentation based on seeded watersheds. It was also trained on a large and diverse training dataset.
- [MitoNet](https://www.biorxiv.org/content/10.1101/2022.03.17.484806v1.full): a method for mitochondria segmentation in electron microscopy that was pre-trained in a self-supervised fashion (see below) and then trained using more data with labels

While some of these methods yield good results in practice and have been adopted in many research settings, it is still unclear if their performance is on par with more specialized "single-domain" models, and a [recent comparative paper](https://www.biorxiv.org/content/10.1101/2021.06.09.447748v2.abstract) suggests that this is not the case.

### Domain Adaptation

Rather than training a generalist model, the idea behind domain adaptation is to make use of a source dataset with annotations for the same task as we want to solve on the target (new) dataset. We assume that we do not have any labels on the target dataset, or even if we have labels that the domain shift is to large to apply the "naive" transfer learning approach of just fine-tuning a model pre-trained on source on the new labeled data. Common approaches to domain adaptation are based on pseudo-labeling, similar to the approaches described for semi-supervised learning [here](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#semi-weak-and-self-supervision). An example for this work is given by recent work I collaborated in: [Shallow2Deep](https://static.frontiersin.org/articles/10.3389/fcomp.2022.805166/full) that combines shallow learning in ilastik with a so-called enhancer that is trained on source to improve predictions. On the target dataset domain adaptation is achieved by interactively training a random forest in ilastik, using the enhancer to improve its predictions and then using the enhancer predictions as pseudo-labels to train a "normal" segmentation network on target.

Another approach is based on feature alignment of the source model to the target domain. This is exemplified by the [Y-Net approach](https://ieeexplore.ieee.org/abstract/document/8759383), which trains a U-Net with an extra data-reconstruction branch that is used to learn the feature alignment on target. Other feature alignment approaches rely on [adversarial training](https://arxiv.org/abs/1612.02649).

### Weak Supervision

Another approach to limit the required number of labels is [weakly supervised learning](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#semi-weak-and-self-supervision) to use a "weaker" form of labels that are cheaper to obtain. An example of this approach is [SPOCO](https://openaccess.thecvf.com/content/CVPR2022/html/Wolny_Sparse_Object-Level_Supervision_for_Instance_Segmentation_With_Pixel_Embeddings_CVPR_2022_paper.html), a method that can learn [embedding based instance segmentation](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Image-Analysis-for-Microscopy#embedding-based-instance-segmentation) based on sparse object level annotations. I.e. only a subset of the objects to be segmented have to be annotated, unlike in "trafitional" fully supervised learning where all the objects for the images in the training set have to be annotated.  

### Self-supervision

There have also been efforts to apply recent advances on [self-supervised learning](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#semi-weak-and-self-supervision) that have proven very successful for natural images to microscopy. So far, these approaches have not shown as much success in microscopy, with the best results seen in electron microscopy, where [CEM500k](https://elifesciences.org/articles/65894), a large dataset for the purpose of self-supervised learning, exists. It has been used to train the generalist mitochondria segmentation model [MitoNet](https://www.biorxiv.org/content/10.1101/2022.03.17.484806v1.full) (see also above).


# Tracking

Besides segmentation, tracking of cells (or other objects) over time is another important analysis task for time series of microscopy images. Similar tasks exist in natural images, for example pedestrian tracking in videos. However, the main difference to tracking in natural images is that cells can divide over time, which makes it necessary to track a lineage instead of just tracking objects.

Many popular approaches to this task are based on "classical" assignment problems, for example [moral lineage tracing](https://arxiv.org/abs/1511.05512), the [ilastik tracking workflow](https://www.ilastik.org/documentation/tracking/tracking), tracking in [deepcell kiosk](https://deepcell-kiosk.readthedocs.io/en/master/) and [globally optimal approaches](https://arxiv.org/pdf/1501.05499.pdf). These methods first determine transition probabilities between objects in sequential frames and then solve a greedy or global assignment problem (integer linear problem) to determine the tracking assignments.

More recently deep learning based methods have also been employed for tracking, for example [based on embeddings](https://www.sciencedirect.com/science/article/pii/S136184151930057X). Recent approaches can also learn from [sparse annotations](https://www.biorxiv.org/content/10.1101/2021.07.28.454016v1); and integration of deep learning based tools has already been started in [trackmate](https://www.nature.com/articles/s41592-022-01507-1), a popular [Fiji](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Software-&-Tools#fiji) plugin for cell tracking.
 

# Denoising

TODO
