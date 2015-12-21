First, install [OpenCV 3.0](http://opencv.org/) and [Torch 7](http://torch.ch/). Then:
```shell
luarocks install --server=http://luarocks.org/dev cv
```

Or you can install it manually:

```shell
git clone git@github.com:VisionLabs/torch-opencv.git && cd torch-opencv
luarocks make cv-scm-1.rockspec
# if CMake fails to find OpenCV or links to OpenCV 2.x, help him by providing the dir:
# -DOpenCV_DIR="<path to OpenCVConfig.cmake, usually it's in your OpenCV build dir>"
```

Now you can run demos from project root, for example,

```shell
th demo/SVM.lua
th demo/videocap.lua
th demo/flann.lua
th demo/filtering.lua <path-to-image>
```