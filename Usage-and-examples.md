## Loading and unloading the driver ##

You must have created a proper [settings file](https://github.com/webcamoid/akvcam/wiki/Configure-the-cameras) before loading the driver, otherwise the driver will not create any device.
You can load the driver with:

    cd akvcam/src
    sudo modprobe videodev
    sudo insmod akvcam.ko

and unload it with:

    sudo rmmod akvcam.ko

The devices will be created as _/dev/videoX_ where **X** is a number between 0 and 63, the number will be assigned automatically by V4L2 and it isn't warranted to be the same on reboot or after plugging a V4L2 compliant device.

## Load on boot ##

To load the module on boot create a _/etc/modules-load.d/akvcam.conf_ file and there write **akvcam**:

    echo akvcam > /etc/modules-load.d/akvcam.conf

And optionally, you can also set the driver parameters in _/etc/modprobe.d/akvcam.conf_ file:

    echo options akvcam key1=val1 key2=val2 > /etc/modprobe.d/akvcam.conf

Replace **keyX=valX** with whatever key=value pair you want to use.

## Driver parameters ##

This is a list of parameters you can past to the driver when inserting it with insmod.

* **loglevel** (int) : Is an integer number representing a kernel [log level](https://www.linuxtopia.org/online_books/linux_kernel/kernel_configuration/re06.html), you can check the log messages with dmesg. Default to 0 (no messages).
* **config_file** (string): The full path of the setting file to load. Default to _/etc/akvcam/config.ini_.

## Examples ##

### Checking compliance ###

You can use this command to check if the driver is ok:

    v4l2-compliance -d /dev/videoX -f

it will return a bunch of test lines, with 0 failed and 0 warnings at the end.

### Checking properties ###

You can check if all configured formats and emulated controls are ok with this command:

    v4l2-ctl -d /dev/videoX --all

Note that you will not get any emulated control if you enabled **rw** mode.

### cat and echo ###

If you enabled **rw** mode in both **Capture** and **Output** device you can do this:

    cat /dev/urandom > /dev/videoX

and in another terminal do:

    cat /dev/videoY

where _/dev/videoX_ is an output device, and _/dev/videoY_ is a capture device.

### Streaming with FFmpeg ###

You can stream a video (or any input you want) with:

    ffmpeg -i video.webm -s 640x480 -r 30 -f v4l2 -vcodec rawvideo -pix_fmt rgb24 /dev/videoX

of course, the **Output** device must be configured to receive RGB24 640x480 30 FPS frames.

### Streaming with GStreamer ###

We can do the same with GStreamer:

    gst-launch-1.0 -v videotestsrc ! "video/x-raw,format=RGB,width=640,height=480,framerate=30/1" ! v4l2sink device=/dev/videoX

or you can let GStreamer auto configure the output format, and do simply:

    gst-launch-1.0 -v videotestsrc ! v4l2sink device=/dev/videoX

### Capturing ###

Any capture program will work just fine, here is an example with **ffplay**:

    ffplay /dev/videoX
