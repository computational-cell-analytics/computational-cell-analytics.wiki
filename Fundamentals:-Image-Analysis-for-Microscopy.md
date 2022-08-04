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
More recently, [transformers](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#transformers-for-vision) have been adopted for semantic segmentation in microscopy as well, in particular the [UNeTR](https://arxiv.org/abs/2103.10504) architcecture.

## Instance Segmentation

Nucleus + watershed: covid-if, mesmer

### Graph-based instance segmentation

superhuman snemi, mutex watershed (without SP), GASP (with SP)
multicut based: my phd-thesis (chapter 2, 3, 4 (double check))

### Embedding-based instance segmentation

stardist, cellpose, patchperpix, spoco, embedseg

flood filling (bit of an outlier)

### Generalist methods

cellpose, mesmer, mitonet

## Learning with minimal supervision

### Domain adaptation

YNet, Shallow2Deep (??)

### Weak supervision

Spoco (??)

### Self-supervision

CEM500k, 


# Tracking


# Denoising


# ModelZoo