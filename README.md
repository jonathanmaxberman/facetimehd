facetimehd
==========

Linux driver for the Facetime HD (Broadcom 1570) PCIe webcam
found in recent Macbooks.

This driver is experimental. Use at your own risk.

About this fork: PipeWire with 16 buffers
-----------------------------------------

This branch (`pipewire-lazy-map`) is upstream [patjak/facetimehd][upstream]
plus one change, for people whose camera works in Firefox, Zoom or `ffmpeg`
but not in apps that go through PipeWire, such as Cheese or GNOME Camera
(Snapshot).

**Symptom.** The app shows the camera but no picture ("Could not play
stream", or a black preview), and `journalctl --user -u pipewire` says:

    spa.v4l2: '/dev/video0' can't allocate enough buffers (8 < 16)
    pw.link: ... (can't negotiate buffers on port)

**Cause.** PipeWire 1.0.x (Ubuntu 24.04, Linux Mint 22 and others) asks the
driver for 16 capture buffers and gives up if it gets fewer. The camera's
image processor can only map 16 MiB of host memory, which is about eight
720p frames, so the driver cannot keep 16 buffers mapped.

**Change.** Userspace may now allocate up to 16 buffers. A buffer is only
mapped into the image processor while the firmware owns it, and the firmware
is given at most four at a time; the rest wait in the driver and are handed
over as frames come back. See `fthd_pump_buffers()` in `fthd_v4l2.c`.

**Tested on** a MacBookAir7,2 (Linux Mint 22.2, kernel 6.14, PipeWire 1.0.5)
with Cheese, GNOME Snapshot, GStreamer (`pipewiresrc`, `v4l2src`) and
`ffmpeg`, using MMAP, exported DMABUF and unaligned USERPTR buffers. It has
not been tested on other models or kernels.

**Install.** Set up the firmware as described in the [Wiki][wiki] first; this
fork does not change that. Then, with DKMS and the headers for your kernel
installed:

    git clone -b pipewire-lazy-map https://github.com/jonathanmaxberman/facetimehd.git
    cd facetimehd
    sudo dkms add .
    sudo dkms install facetimehd/0.7.0.1
    sudo modprobe -r facetimehd; sudo modprobe facetimehd

If you installed the driver by hand before (`make install`), remove that copy
first so the two do not shadow each other:

    sudo rm /lib/modules/$(uname -r)/updates/facetimehd.ko

The change was written with the help of an AI coding assistant (Claude) and
reviewed and tested on the hardware above. It is a kernel module: a bug in it
can hang the machine, so try it when you have nothing unsaved.

[upstream]: https://github.com/patjak/facetimehd

See the [Wiki][wiki] for more information:

[wiki]: https://github.com/patjak/bcwc_pcie/wiki
