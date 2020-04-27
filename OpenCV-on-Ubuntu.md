## OpenCV Installation Guide on your host system (ubuntu):
Sudo clone the following opencv repository to /opt:

[opencv](https://github.com/opencv/opencv)

Sudo clone the following opencv_contrib repository  to /opt:

[opencv_contrib](https://github.com/opencv/opencv_contrib)
```
cd /opt
sudo git clone https://github.com/opencv/opencv.git
sudo git clone https://github.com/opencv/opencv_contrib.git
```


Then go to the opencv directory and checkout latest branch (for my case opencv-3.4.9)
```
cd /opt/opencv
git checkout 3.4.9
mkdir build
cd build 
```
Then go to the opencv_contrib directory and checkout latest branch (for my case opencv-3.4.9)
```
cd /opt/opencv_contrib
git checkout 3.4.9
mkdir build
cd build 
```
Make sure your opencv and opencv_contrib are the same version.

Now build opencv with the following command (don’t forget to change your opencv version):
```
sudo cmake -D BUILD_TIFF=ON -D WITH_CUDA=OFF -D ENABLE_AVX=OFF -D WITH_OPENGL=OFF -D WITH_OPENCL=OFF -D WITH_IPP=OFF -D WITH_TBB=ON -D BUILD_TBB=ON -D WITH_EIGEN=OFF -D WITH_V4L=OFF -D WITH_VTK=OFF -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D OPENCV_EXTRA_MODULES_PATH=/opt/opencv_contrib-3.4.9/modules /opt/opencv-3.4.9/
```

Now make and install opencv with the following command(replace 4 with your host machine CPU core number):
```
sudo make -j4
sudo make install
sudo ldconfig
```

Run the following command to verify completion of installation:
```
pkg-config --modversion opencv
```

Now the system should be able to build opencv on your host machine with additional flags in your makefile. Recommend editing opencv project with C++ (C is obsolete now). For example, please visit the example [simple_capture](https://github.com/cu-ecen-5013/final-project-chwe3468/tree/master/example/simple_capture)
