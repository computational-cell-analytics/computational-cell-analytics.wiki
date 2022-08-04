Classical computer vision refers to methods to analyze images that relies on non-learned algorithms, in many cases derived from signal processing. This is how computer vision was done before all the fancy deep learning came around ;). But it's still useful to cover the basics here, because i) many deep learning concepts are rooted in the classical approaches, for example conv nets are stacked convolutional filters (with learned parameters) and ii) many of the classical methods are still useful for pre- or post-processing deep learning results.
A side-note on terminology: the terms `computer vision`, `image processing` and `image analysis` are used to mean more or less the same thing in the literature, all of them roughly mean: `develop computational methods for making sense of digital images`.

The most important concepts of classical computer vision (for our work) are listed below. Some more material:
- [Slides from my tutorial on the subject](https://computational-cell-analytics.github.io/classical-cv-basics/)
- [Course on image processing from The Carpentries](https://datacarpentry.org/image-processing/)
- [Deep Learning vs. Traditional Computer Vision (a comparison paper)](https://arxiv.org/abs/1910.13796)

The core methods of classical computer vision are available in python via [scipy.ndimage](https://docs.scipy.org/doc/scipy/reference/ndimage.html) and [scikit-image](https://scikit-image.org/) (short: `skimage`).

## Computer Vision Tasks

We want to use computer vision to answer specific questions about images algorithmically, for example "Is there a cat in this image?" or "How many nuclei are in this microscopy image?". To systematically develop methods for answering these questions, computer vision studies tasks, for example:
- Image classification: assign a scalar label to an image. "What kind of object is in this image? Cat, dog or mouse?"
- Semantic segmentation: assign each pixel in an image to a semantic class. "Is pixel (x,y) part of a cat, dog or mouse?". The simplest segmentation task is binary segmentation with two class, or foreground/background segmentation.
- Object detection: find the location of all objects in the image via bounding boxes (i.e. ) 
- Instance segmentation: assign each pixel in an image the a value corresponding to the *identity* of the object it belongs to. (Semantic segmentation: "Does this pixel belong to a dog?", Instance segmentation: "Does this pixel belong to dog 1, 2, 3, ..., n or background?")

Solving a vision task often involves combining several of the methods listed here, for example filtering, thresholding and connected components to solve an instance segmentation task. And for difficult tasks [deep learning approaches](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Machine-Learning-&-Deep-Learning#deep-learning) are required. 

## Convolutional Filters

Convolutional filters consist of a `kernel` (a weight matrix). The kernel is applied to the input image as a sliding window and this way can be applied to images of arbitrary size:

<img src="https://miro.medium.com/max/1400/1*Fw-ehcNBR9byHtho-Rxbtw.gif" width=250>

Convolutional filters are finite approximations of a convolution of two functions (image and kernel), hence the name. They can be used to implement image smoothing ([gaussian smoothing](https://homepages.inf.ed.ac.uk/rbf/HIPR2/gsmooth.htm)), edge detectors ([laplacian filter](https://homepages.inf.ed.ac.uk/rbf/HIPR2/log.htm)) and more complex filters used in computer vision.
In classical computer vision the kernel weights are fixed; in contrast convolutional neural networks (CNNs) learn the kernel weights.

Many convolutional filters are available in [skimage.filters](https://scikit-image.org/docs/stable/api/skimage.filters.html).

## Image Statistics

One of the most common ways to analyze images is to look at image summary statistics, in particular the histogram of image intensities. For simple foreground background separation tasks the histogram can often be used to find a suitable threshold.
Visualizing histograms in python is as easy as [plt.hist](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html), thresholding functionality can be found in [scikit-image](https://scikit-image.org/docs/stable/auto_examples/segmentation/plot_thresholding.html). 

## Morphological Operations

Morphological operations can be applied to binary images (for example obtained by thresholding). They apply a `structure element` to the image, using a sliding window. The output for each pixel is determined by the overlap of binary image and structure element:

<img src="https://www.cs.auckland.ac.nz/courses/compsci773s1c/lectures/ImageProcessing-html/morph-probing.gif" width=250>

Morphological operations can be used to implement `dilation`, `erosion`, `opening`, `closing` or more complex operations. They are available in [skimage.morphology](https://scikit-image.org/docs/stable/api/skimage.morphology.html).

## Connected Components & Watershed

The connected components algorithm can be used to convert a binary segmentation (foreground/background segmentation) into an instance segmentation by labeling all touching areas of pixels with unique ids. The algorithm is available as [skimage.measure.label](https://scikit-image.org/docs/stable/api/skimage.measure.html#skimage.measure.label).

Connected components cannot separate object that are touching. In this case the watershed algorithm can be used, which finds instances by growing regions based on a heightmap (often an image edge map is used). It is available as [skimage.segmentation.watershed](https://scikit-image.org/docs/stable/api/skimage.segmentation.html#skimage.segmentation.watershed).

## Superpixels

TODO

## Misc

Another important function for image analysis is the distance transform: it computes the distance to foreground for each pixel in the image and can often be used to measure sizes, diameters, etc. It is available as [scipy.ndimage.distance_transform_edt](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.distance_transform_edt.html).

A common task in image analysis is to quantify objects that were obtained with an instance segmentation approach. For this, the properties of each object (e.g. size, diameter, mean intensity) need to be extracted, which can be achieved via [skimage.measure.regionprops](https://scikit-image.org/docs/stable/api/skimage.measure.html#skimage.measure.regionprops).