Please read [Build and install](https://github.com/webcamoid/akvcam/wiki/Build-and-install) page before going further.  

## Before start ##

akvcam is an unorthodox driver, while traditional Linux drivers can be configured using kernel parameters, kernel parameters are not good enough to describe a relatively complex layout without writing a gigantic, unreadable and unmaintainable parameter line, the other option would be passing the parameters through sysfs, but then when would need to create a daemon, play with init systems and that adds more and more layers of problems to the development. The third option would be offering a fixed set of devices and setting, but that would be a lot far from the experience that want to be offered with the driver.  

That's why akvcam reads it's setting from a simple straight forward INI like configuration file, totally discouraged by kernel developers, but this driver is not part of mainline, and we are already breaking a lot of rules, so who cares, we have absolute freedom to do whatever we want with the driver :smile: 

## The configuration file ##

The driver reads it setting from _/etc/akvcam/config.ini_ file by default, this path can be changed using the **config_file** kernel parameter. So you start creating the file with:

    sudo touch /etc/akvcam/config.ini
    sudo chown -vf 600 /etc/akvcam/config.ini

Is highly recommendable to only allow root to have read/write permissions, and revoke all permissions for other users.  

Before continue, let make it clear that the order of the sections (those enclosed between **[ ]**) or it's fields (those lines in the form of **key = value**) does not matters, we are just putting it in natural order to make it easier to understand.  

The INI file follows [QSettings file format](https://doc.qt.io/qt-5/qsettings.html).

## Defining the devices ##

Inside of the file, we start defining the devices. The driver support two types of devices: **Capture** devices and **Output** devices.  

**Capture** devices are those which webcam programs will use to capture frames, just like any normal webcam device, when you plug a real webcam into your computer, the system will automatically create a capture device for you, the virtual **Capture** devices emulates that behavior.

**Output** devices are those that will receive frames from a streaming program and redirect them to one or more **Capture** devices.  

Let see how we create the devices  before going further:

    [Cameras]
    cameras/size = 2
    
    cameras/1/type = output
    cameras/1/mode = mmap, userptr, rw
    cameras/1/description = Virtual Camera (output device)
    cameras/1/formats = 2
    
    cameras/2/type = capture
    cameras/2/mode = mmap, rw
    cameras/2/description = Virtual Camera
    cameras/2/formats = 1, 2

First at all you must create a _[Cameras]_ section and set the number of webcams that will be defined with _cameras/size_, cameras indexes starts with 1. Each camera has the following properties:

* **type**: This can be either **capture** or **output** to define the type of device as we said before. You must have at least one **capture** and one **output** device to have a fully functional system.
* **mode**: Each device supports 3 streaming modes: **mmap**, **userptr** and **rw**. **mmap** is the most widely supported mode by far, enabling this is more than enough in most cases. **rw** allow you to **echo** or **cat** frames as raw data directly to the device using the default frame format. Enabling **rw** mode will disable emulated camera controls in the **Capture** device (brightness, contrast, saturation, etc.). A device can support all 3 modes at same time.
* **description**: The description that will shown to the capture or streaming program.
* **formats**:  is a comma separated list of index of formats supported by the device, we will talk about this in a moment.

## Defining the formats ##

**In Progress**
