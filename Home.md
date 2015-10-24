# OpenCV bindings for Torch

**Goal:** A Complete set of OpenCV 3.0 bindings for Torch, with almost all toolboxes (including CUDA, excluding OpenCL). It's going to be like OpenCV's Python bindings, but using Torch Tensors instead of numpy.

Here's an [example of code](https://github.com/VisionLabs/torch-opencv/blob/master/demo/videocap.lua) (yes, you can already run it: see [Trying it out](Trying-it-out)).

Check out the progress by watching the distance to the nearest milestone.

### High Priority Toolboxes 
* imgproc
* imgcodecs
* videoio
* video
* ml
* flann
* photo
* optflow
* features2d
* superres

### cuda
* cudaarithm
* cudabgsegm
* cudacodec
* cudafeatures2d
* cudafilters
* cudaimgproc
* cudaoptflow
* cudastereo
* cudawarping


### Mid Priority Toolboxes
* calib3d
* tracking
* xphoto
* ximgproc
* stitching

### Low Priority Toolboxes
* highgui
* viz
* shape
* reg
* rgbd
* xfeatures2d

### Not needed Toolboxes
* objdetect
* bioinspired
* cvv
* datasets
* face
* Binary descriptors for lines extracted from an image
* text


## Contribution
[Contribution guidelines](Contribution-guidelines)

Tutorials for contributors:

* [Trying it out](Trying-it-out)
* [Project structure](Project-structure)
* [Wrapping a single function](Wrapping-a-single-function)
* [Wrapping a class](example.com)