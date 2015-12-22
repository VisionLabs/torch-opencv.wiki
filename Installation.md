First, install [OpenCV 3](http://opencv.org/) and [Torch 7](http://torch.ch/). Then:
```shell
luarocks install --server=http://luarocks.org/dev cv
# if CMake fails to find OpenCV or links to OpenCV 2.x,
# help him by providing the dir:
# OpenCV_DIR="<path to OpenCV 3 build>" luarocks install --server=http://luarocks.org/dev cv
```

Now you can run demos from project root, for example,

```shell
th demo/SVM.lua
th demo/videocap.lua
th demo/flann.lua
th demo/filtering.lua <path-to-image>
```