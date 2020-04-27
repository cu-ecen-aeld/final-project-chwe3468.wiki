## Build opencv application with buildroot:


```
cd buildroot
make menuconfig
```
First we need to enable mesa and use of the software graphic driver(hardware driver just simply won't work for RPi now, due to lack of open-source support on the new GPU VideoCore 6)
* enable glibc located in Toolchain
* enable mesa3D located in Target Package -> Graphics libraries and applications -> mesa3D
* enable swrast(software driver) located in Target Package -> Graphics libraries and applications -> mesa3D -> either Gallium swrast driver/ DRI swrast driver.

Now GTK3 should be available, which is one of the requirement of opencv. The other two are Python 2.6 or higher and ffmpeg.
* Python 3 located in Target Package -> Interpreter languages -> Python 3.
* GTK+3.x located in Target Package -> Libraries -> Graphics -> libgtk3

In Target Package -> Libraries -> Graphics, enable opencv3 or opencv2. Highly recommand opencv3 if you know C++. Else you can try opencv2. The newest opencv4 is not available in buildroot. 
* ffmpeg(another dependency): locatded In Target Package -> Libraries -> Graphics -> Opencv2/3 -> ffmpeg support 
Go into the opencv2/3 menu and select sub-options that you want to enable. Which depends on the libraries you use.

Cross Compiling applications with buildroot is the same as other assignment in ECEN5013. However, you would need to add corresponding flag. First you have to add this to you compile option
'''
`pkg-config --libs opencv`
'''
If you using gcc compiler and opencv3, make sure to add the CCFLAGS -lstdc++. Also add CCFLAGS for opencv submodule you used in your .cpp/c file. For example -lopencv_core -lopencv_flann -lopencv_video.
