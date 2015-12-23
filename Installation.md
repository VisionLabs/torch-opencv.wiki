First, install [OpenCV 3](http://opencv.org/) and [Torch 7](http://torch.ch/). Then:
```shell
luarocks install cv
```

If CMake fails to find OpenCV 3, help him by providing the dir:
```shell
OpenCV_DIR="<path to OpenCV 3 build>" luarocks install cv
```

Now try running demos from project root, for example,

```shell
th demo/SVM.lua
th demo/videocap.lua
th demo/flann.lua
th demo/filtering.lua
```