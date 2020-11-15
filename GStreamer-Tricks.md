### best rpi udp stream settings. entirely hardware decoded pipeline (<10% cpu on rpi4)
```cpp
gst-launch-1.0 v4l2src ! video/x-h264, width=640, height=480, framerate=60/1 ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink sync=false host=192.168.1.90 port=5000
```
### to receive udp stream
```cpp
gst-launch-1.0 -v udpsrc port=5000 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! autovideosink
```
### Create a VideoWriter in OpenCV with
```cpp
cv::VideoWriter writer;
writer.open("appsrc ! videoconvert ! omxh264enc ! rtph264pay config-interval=1 pt=96 ! udpsink host=192.168.1.90 port=5000", 0, (double)30, cv::Size(320, 240), true);
writer << frame;
```

### deps
```bash
sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-good gstreamer1.0-plugins-bad
```

[rpi settings source](https://raspberrypi.stackexchange.com/a/107577)

Gonna try this setup on the Nvidia next time
https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Quickstart.html#jetson-setup

test this as well
```bash
    gchar *descr = g_strdup(
        "udpsrc port=5600 "
        "! application/x-rtp, payload=96 ! rtph264depay ! h264parse ! avdec_h264 "
        "! decodebin ! videoconvert ! video/x-raw,format=(string)BGR ! videoconvert "
        "! appsink name=sink emit-signals=true sync=false max-buffers=1 drop=true"
```