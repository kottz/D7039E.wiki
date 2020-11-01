# Machine Vision System (WIKI entry very much WIP)


```bash
sudo apt install build-essential cmake pkg-config libjpeg-dev libtiff5-dev libjasper-dev libpng-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev libfontconfig1-dev libcairo2-dev libgdk-pixbuf2.0-dev libpango1.0-dev libgtk2.0-dev libgtk-3-dev libatlas-base-dev gfortran libhdf5-dev libhdf5-103 python3-dev libzbar-dev gstreamer1.0-tools gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-opencv
```

```bash
cd ~/ && wget -qO- https://github.com/opencv/opencv/archive/4.5.0.tar.gz | tar xvz && mv opencv-4.5.0 opencv && wget -qO- https://github.com/opencv/opencv_contrib/archive/4.5.0.tar.gz | tar xvz && mv opencv_contrib-4.5.0 opencv_contrib
```
gstreamer1.0-omx-rpi

cap.open(0 + CAP_V4L2); to still get v4l2 input after you've built opencv with gstreamer support.
```bash
mkdir opencv/build
cd opencv/build/
```
```bash
cmake -D CMAKE_BUILD_TYPE=RELEASE \
-D CMAKE_INSTALL_PREFIX=/usr/local \
-D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
-D ENABLE_NEON=ON \
-D ENABLE_VFPV3=ON \
-D BUILD_TESTS=OFF \
-D INSTALL_PYTHON_EXAMPLES=OFF \
-D OPENCV_ENABLE_NONFREE=ON \
-D CMAKE_SHARED_LINKER_FLAGS=-latomic \
-D BUILD_EXAMPLES=OFF \ 
-D WITH_GSTREAMER=ON ..
```
Builds in just over an hour on rpi4.
```bash
sudo make install
sudo ldconfig
```
## Dependencies
```bash
sudo apt install libopencv-dev libzbar-dev
```
I think ubuntu repo opencv is sufficient. I built it from source to get latest version. Will investigate once I install on Nvidia.

## Building
Install Visual Studio Code CMake plugin and press F7 or build using running the following from project root.
```bash
mkdir build
cd build
cmake ..
make
```
then run with
```bash
./line_tracer
```
Once the makefiles have been created you only need to run `make` in the build directory to recompile.

Create a `config.toml` in the same folder as the executable with the following contents.

```toml
[general]
video_source = "my_video.mp4"
gui = true

masks = [
    [
        [0, 150, 220], [10, 255, 255]
    ],
    [
        [170, 150, 220], [180, 255, 255]
    ],
]

#(top left x, top left y, width, height)
goal_rect = [120, 10, 80, 50]
```
The `masks` array contains HSV ranges that will be bitwise OR:ed together.

When the center of a detected QR code is inside `goal_rect` the current line track will finish and the system will await new instructions.

Set the video source to "camera" to use the default camera device as input.
## Misc
Current `dur` printout is the frame process time in microseconds. Run with `gui=false` to get a more accurate end result benchmark.