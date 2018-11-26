Virtual devices provide some useful attributes (through sysfs) that you can use to interact with the driver. You can find this attributes at _/sys/devices/virtual/video4linux/videoX/controls_ where **X** is the number assigned to the device, the same as in _/dev/videoX_. You can read the attributes with **cat**, and write them with **echo** (you need root privileges for doing this).

**RO**: Read Only  
**RW**: Read and Write

## For capture devices ##

- connected_devices **RO**:
- broadcasters **RO**:
- brightness **RW**:
- contrast **RW**:
- saturation **RW**:
- hue **RW**:
- gamma **RW**:
- hflip **RW**:
- vflip **RW**:
- colorfx **RW**:

## For output devices ##

- connected_devices **RO**:
- listeners **RO**:
- hflip **RW**:
- vflip **RW**:
- aspect_ratio **RW**:
- scaling **RW**:
- swap_rgb **RW**:
