First, install [OpenCV 3.0](http://opencv.org/) and [Torch 7](http://torch.ch/). Then:

```shell
git clone git@github.com:VisionLabs/torch-opencv.git && cd torch-opencv
mkdir build && cd build
cmake ..
# if CMake fails to find OpenCV or links to OpenCV 2.x, help him by providing the dir:
# cmake .. -DOpenCV_DIR="<path to OpenCVConfig.cmake, usually it's in your OpenCV build dir>"
make
```

Now you can run demos from project root, for example,

```shell
th demo/SVM.lua
th demo/videocap.lua
th demo/filtering.lua <path-to-image>
```