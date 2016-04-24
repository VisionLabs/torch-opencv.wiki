First, install [OpenCV 3.1](http://opencv.org/) and [Torch 7](http://torch.ch/). Then:
```shell
luarocks install cv
```

If CMake fails to find OpenCV 3.1, help it by providing the dir:
```shell
OpenCV_DIR="<path to OpenCV 3.1 build>" luarocks install cv
```

Optionally, you can build from local source manually:
```shell
git clone https://github.com/VisionLabs/torch-opencv.git
cd torch-opencv
luarocks make cv-scm-1.rockspec
```

Now try running demos from project root, for example,

```shell
th demo/videocap.lua
th demo/flann.lua
th demo/SVM.lua
th demo/trackbar.lua
```