# Machine Vision System (WIKI entry very much WIP)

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