Please read [Build and install](https://github.com/webcamoid/akvcam/wiki/Build-and-install) page before going further.  

## Before start

akvcam is an unorthodox driver, while traditional Linux drivers can be configured using kernel parameters, kernel parameters are not good enough to describe a relatively complex layout without writing a gigantic, unreadable and unmaintainable parameter line, the other option would be passing the parameters through sysfs, but then when would need to create a daemon, play with init systems and that adds more and more layers of problems to the development. The third option would be offering a fixed set of devices and setting, but that would be a lot far from the experience that want to be offered with the driver.  

That's why akvcam reads it's setting from a simple straight forward INI like configuration file, totally discouraged by kernel developers, but this driver is not part of mainline, and we are already breaking a lot of rules, so who cares, we have absolute freedom to do whatever we want with the driver :smile: 

## The configuration file

The driver reads it setting from _/etc/akvcam/config.ini_ file by default, this path can be changed using the **config_file** kernel parameter.  So you start creating the file with:

    sudo mkdir -p /etc/akvcam
    sudo touch /etc/akvcam/config.ini
    sudo chmod -vf 644 /etc/akvcam/config.ini

Before continue, let make it clear that the order of the sections (those enclosed between **[ ]**) or it's fields (those lines in the form of **key = value**) does not matters, we are just putting it in natural order to make it easier to understand.  

The INI file follows [QSettings file format](https://doc.qt.io/qt-5/qsettings.html).  

You can find an example config.ini [here](https://github.com/webcamoid/akvcam/blob/master/share/config_example.ini).

## Defining the devices

Inside of the file, we start defining the devices. The driver supports two types of devices: **Capture** devices and **Output** devices.  

**Capture** devices are those which webcam programs will use to capture frames, just like any normal webcam device, when you plug a real webcam into your computer, the system will automatically create a capture device for you, the virtual **Capture** devices emulates that behavior.

**Output** devices are those that will receive frames from a streaming program and redirect them to one or more **Capture** devices.  

The following graph shows the data flow in akvcam and the relation between **Capture** and **Output** devices:

![akvcam](https://user-images.githubusercontent.com/1249885/84311869-6d64d900-ab3a-11ea-9edf-a2fdadb3e6a3.png)

Let see how we create the devices  before going further:

    [Cameras]
    cameras/size = 2
    
    cameras/1/type = output
    cameras/1/mode = mmap, userptr, rw
    cameras/1/description = Virtual Camera (output device)
    cameras/1/formats = 2
    cameras/1/videonr = 7

    cameras/2/type = capture
    cameras/2/mode = mmap, rw
    cameras/2/description = Virtual Camera
    cameras/2/formats = 1, 2
    cameras/2/videonr = 9

First at all you must create a _[Cameras]_ section and set the number of webcams that will be defined with _cameras/size_, cameras indexes starts with 1. Each camera has the following properties:

* **type**: This can be either **capture** or **output** to define the type of device as we said before. You must have at least one **capture** and one **output** device to have a fully functional system (or a single **elastic** output device, see [Elastic devices](#elastic-devices)).
* **mode**: Each device supports 3 streaming modes: **mmap**, **userptr**, **dmabuf** and **rw**. **mmap** is the most widely supported mode by far, enabling this is more than enough in most cases. **rw** allow you to **echo** or **cat** frames as raw data directly to the device using the default frame format. A device can support all 4 modes at same time.
* **description**: The description that will shown to the capture or streaming program.
* **formats**:  is a comma separated list of index of formats supported by the device, we will talk about this in a moment. If it is not set, the device uses [dynamic formats](#dynamic-formats).
* **videonr**: Set the device number. If for example **videonr=7** the the device will be created as _/dev/video7_. If **videonr** is already taken, negative or not set, the driver will assign the first free device number.
* **elastic**: Only for **output** devices. When it is set to **true** the driver creates the **capture** devices on demand, see [Elastic devices](#elastic-devices). It is **false** by default.
* **elastic_max**: Only for **elastic** devices. The maximum number of **capture** devices that the driver will create for the **output** device, from 1 to 64. It is 8 by default.

## Defining the formats

Each device must also define the pixel formats, resolutions and frame rates for capture/output.
These are the supported formats:

- ABGR32
- ABGR555
- ARGB32
- ARGB555
- ARGB555X
- BGR24
- BGR32
- BGRA32
- BGRA555
- BGRX32
- BGRX555
- NV12
- NV16
- NV21
- NV61
- RGB15
- RGB16
- RGB24
- RGB32
- RGB555X
- RGB565X
- RGBA32
- RGBA555
- RGBX32
- RGBX555
- UYVY
- VYUY
- XBGR32
- XBGR555
- XRGB32
- XRGB555
- XRGB555X
- YUV410
- YUV411P
- YUV420
- YUV422P
- YUY2
- YVU410
- YVU420
- YVYU

Similar to what we did with **Devices** section, we can define the formats as follows:

    [Formats]
    formats/size = 2
    
    formats/1/format = YUY2
    formats/1/width = 640
    formats/1/height = 480
    formats/1/fps = 30
    
    formats/2/format = RGB24, YUY2
    formats/2/width = 640
    formats/2/height = 480
    formats/2/fps = 20/1, 15/2

**format** can be set to any pixel format we been talk before, then set the frame resolution with **width** and **height**, **fps** sets the frame rate and it can be either a positive integer number or a positive fraction in the form **numerator/denominator**.  

You may be noted that the second format has comma separated values, this is because you can actually define many formats with similar properties at once with just a minimal number of lines. The driver will combine the values, so for format 2 in this example you get the following formats:

* RGB24 640x480 20  FPS
* RGB24 640x480 7.5 FPS
* YUY2  640x480 20  FPS
* YUY2  640x480 7.5 FPS

If you want a good compatibility with many capture programs you must provide at least the YUY2 640x480 format in your **Capture** devices. First format defined is the default frame format for capture/output, and that's the format that will be used for cat/echo with **rw** mode.

### Planar formats

The planar formats (NV12, NV16, NV21, NV61, YUV410, YUV411P, YUV420, YUV422P, YVU410 and YVU420) follow the standard V4L2 layout for contiguous formats: all the planes are stored in a single memory plane, one after the other, and the line size of the first plane (the _bytesperline_ value reported by the driver) is used to calculate the line size of the other planes. Because the lines are aligned to 32 bytes, _bytesperline_ can be bigger than the width of the frame, so the applications must use it instead of assuming that the lines are packed.

The driver uses the single-planar V4L2 API in all the devices (**Video Capture** and **Video Output**), the multi-planar API is not used.

## Dynamic formats

Instead of defining a list of formats, you can let the applications choose the format they want. A device that doesn't set the **formats** property (or leaves it empty) uses dynamic formats:

    [Cameras]
    cameras/size = 2
    
    cameras/1/type = output
    cameras/1/mode = mmap, userptr, rw
    cameras/1/description = Virtual Camera (output device)

    cameras/2/type = capture
    cameras/2/mode = mmap, rw
    cameras/2/description = Virtual Camera

    [Connections]
    connections/size = 1
    connections/1/connection = 1:2

If **formats** is set but none of its indexes can be resolved, the device is not created and an error is logged, it doesn't fall back to dynamic formats.

A device with dynamic formats behaves as follows:

* The default format is **YUV420 640x480 30 FPS**, that's what the applications get if they ask for the current format before setting one.
* All the pixel formats listed in the previous section are accepted.
* Any frame size from the minimum up to **3840x2160** is accepted, in steps that depend on the pixel format, so the chroma samples always fit:

| Pixel formats | Size step |
|---|---|
| RGB and BGR formats (ARGB32, RGB24, BGR24, RGB565X, etc.) | 1x1 |
| YUY2, YVYU, UYVY, VYUY, NV16, NV61, YUV422P | 2x1 |
| NV12, NV21, YUV420, YVU420 | 2x2 |
| YUV411P | 4x1 |
| YUV410, YVU410 | 4x4 |

* Any frame rate from 1 to 120 FPS is accepted, including fractions like 30000/1001.
* The applications set the pixel format and the frame size with `VIDIOC_S_FMT`, and the frame rate with `VIDIOC_S_PARM`. A value that is not valid is not rejected, it is corrected to the nearest valid one: an unsupported pixel format becomes YUV420, the size is clamped and rounded to the step of the pixel format, the frame rate is clamped to the supported range, and a size or frame rate set to 0 becomes the default one.
* The supported ranges are reported through `VIDIOC_ENUM_FMT`, `VIDIOC_ENUM_FRAMESIZES` and `VIDIOC_ENUM_FRAMEINTERVALS`, so the applications can discover them, and the devices pass the **v4l2-compliance** tests.

So, if a streaming program sets RGB24 1024x768 at 15 FPS in the **Output** device, the frames are delivered to the **Capture** devices in that format. If a **Capture** device has dynamic formats too, its client can choose the format it wants, and the driver will convert the frames to it, unless the devices are in [direct mode](#enabling-direct-mode-pass-through).

Devices with dynamic formats and devices with a fixed list of formats can be connected together.

## Connecting the devices ##

We have defined to the devices and formats used by them, we already have a functional system, but at this point if you try to send frames to the **Output** devices you will not get any reaction in **Capture** devices, this is because the devices are not connected and **Output** devices has not any idea where they must send the incoming frames. We define connections as follows:

    [Connections]
    connections/size = 1
    connections/1/connection = 1:2
  
A connection is defined in the form **o:c0:c1:c2:c3:c4:...**, the first number is always the index of an **Output** device, the following numbers are **Capture** devices.  
Connecting the devices in the opposite way, as for example in the form of **c:o0:o1: o2:o3:o4:...**, won't work. The following syntax won't work:

    [Connections]
    connections/size = 1
    # This does not works
    connections/1/connection = 2:1

Now you have a fully functional system.

## Enabling direct mode (Pass-through)

You can also configure the devices in direct mode, the frames are sent from the **Output** device straight to the **Capture** device, without any kind of treatment, giving a higher frame rate than using the normal normal mode.  
When using the direct mode, **both devices must be configured in direct mode**, and also **both devices must have the same format** (only one allowed), and the **devices configured in direct mode does not offers user controls**.  
For configuring the devices in direct mode, add the 'direct_mode' property to the cameras as follows:

    [Cameras]
    cameras/size = 2
    
    cameras/1/type = output
    cameras/1/mode = mmap, userptr, rw
    cameras/1/description = Virtual Camera (output device)
    cameras/1/formats = 2
    cameras/1/videonr = 7
    cameras/1/direct_mode = true

    cameras/2/type = capture
    cameras/2/mode = mmap, rw
    cameras/2/description = Virtual Camera
    cameras/2/formats = 1, 2
    cameras/2/videonr = 9
    cameras/2/direct_mode = true

In direct mode a **Capture** device only receives the frames that have the same format as its own. If the **Output** device starts streaming in a different format (which can happen with [dynamic formats](#dynamic-formats)), the **Capture** device shows the [no signal picture](#no-signal-picture) until the formats match again.

## Elastic devices

A V4L2 device can be opened by many programs, but only one of them can stream frames from it at the same time. With the devices we have defined so far, you need to create as many **Capture** devices as programs you want to run at the same time.

Elastic devices remove that limitation: you only define the **Output** device, mark it as elastic, and the driver creates the **Capture** devices when they are needed:

    [Cameras]
    cameras/size = 1

    cameras/1/type = output
    cameras/1/mode = mmap, userptr, rw
    cameras/1/description = Virtual Camera
    cameras/1/elastic = true
    cameras/1/elastic_max = 8

You don't need to define any **Capture** device or connection. The **elastic** property is only valid in **Output** devices, it is ignored with a warning in **Capture** devices. **elastic_max** is the maximum number of **Capture** devices that can exist for the **Output** device at the same time, from 1 to 64, and it is 8 by default.

### How they work

1. Nothing is created until the **Output** device starts streaming, that is, when a program calls `VIDIOC_STREAMON` on it or writes the first frame in **rw** mode. Then the driver creates a **Capture** device with the same description followed by a number, for example **Virtual Camera 1**.
2. When a program starts streaming from that **Capture** device, the driver creates another one (**Virtual Camera 2**), so there is always exactly one free device. Merely opening a device doesn't count, since many programs open all the video devices only to list them.
3. When a program stops streaming, the free devices in excess are removed, starting with the highest numbers, until only one free device remains. The numbers are reused, the lowest free one is always used for the new devices. A device is never removed while a program has it open.
4. The device numbers (_/dev/videoN_) are assigned automatically, **videonr** only applies to the **Output** device.

The **Capture** devices copy the configuration of the **Output** device:

* **formats**: if the **Output** device has a list of formats, the **Capture** devices offer the same formats. If it uses [dynamic formats](#dynamic-formats), the **Capture** devices use dynamic formats too. If it is in [direct mode](#enabling-direct-mode-pass-through), the **Capture** devices are also in direct mode and offer, as the only format, the one the **Output** device is streaming.
* **mode**: the same streaming modes.
* The flip, scaling, aspect ratio and RGB swap settings of the **Output** device.

### When the output stops streaming

When the **Output** device stops streaming, the driver waits 3 seconds, so a program that stops and starts the stream again doesn't make the devices disappear and appear again, and then:

* The **Capture** devices that no program is using are removed.
* The ones that are still open stay and show the [no signal picture](#no-signal-picture), and they are removed when the program closes them.
* If the **Output** device starts streaming again, the devices that stayed receive frames again. In direct mode that only happens if the format is the same, otherwise they keep showing the no signal picture until they are closed.

### Notes

* An elastic **Output** device can also be connected to static **Capture** devices in the **Connections** section. They work as usual, but the driver doesn't manage them: they are never removed, and they don't count for **elastic_max** or as the free device.
* The elastic devices are created and removed while the system is running, so they appear and disappear like a real webcam being plugged and unplugged. Programs that support hot-plugging will refresh their list of cameras by themselves, the other ones may need to be restarted. You can list the current devices with `v4l2-ctl --list-devices`.
* V4L2 limits the name of a device to 31 characters, so keep the description short enough to fit the number at the end.
* The kernel log shows a message each time an elastic device is created or removed.

## No signal picture

When a capture program try to play a **Capture** device but it isn't receiving any frame from a **Output** device, it will show a random dot pattern, you can change it to show a custom picture instead. You must add the following lines to the settings file:

    [General]
    default_frame = /etc/akvcam/default_frame.bmp

You must give a full path to a picture file, only 8 bits palettized (including RLE8), 24 bpp, and 32 bpp BMP files are supported for the moment.
