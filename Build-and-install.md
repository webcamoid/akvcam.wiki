## Dependencies ##

These are the minimum requirements to build the driver:

* [gcc](https://gcc.gnu.org)
* [make](https://www.gnu.org/software/make)
* [linux-headers](https://www.kernel.org) >= 3.16.0
* [libelf-dev](https://sourceware.org/elfutils/)
* [kmod](https://www.kernel.org)

Additional tools that may be useful for development:

* [sparse](http://sparse.wiki.kernel.org/)
* [Qt Creator](https://www.qt.io/download)

## Build and install ##

You can build akvcam with the following commands:

    cd akvcam/src
    make

**In Progress**

## Build flags ##

* **KERNEL_DIR**: The path where kernel source are located. Default to _/lib/modules/$(shell uname -r)/build_.
* **USE_SPARSE=1**: Use sparse to check for errors in source files when building.
* **SPARSE_MODE**: Mode 1 only check errors when the source file is modified, mode 2 check errors every time the driver is built. Default to 2.

## Build and develop with Qt Creator ##

You can open the driver source code as a normal Qt project, to do so just open the _akvcam.pro_ file with Qt Creator and that's it. Qt Creator offers a lot of nice and modern features to improve driver development like static code parsing, error, warning and source tracking, and a lot more.
