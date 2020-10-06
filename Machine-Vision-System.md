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

goal_rect = [120, 10, 80, 50]
```

## Misc
Current `dur` printout is the frame process time in microseconds. Run with `gui=false` to get a more accurate end result benchmark.