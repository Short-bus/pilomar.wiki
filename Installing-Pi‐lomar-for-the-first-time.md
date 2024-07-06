# Operating system image
Pi-lomar is designed for a Raspberry Pi 4B with at least 2GB of memory. More memory helps. You can also install Pi-lomar on model 3B and model 5 Raspberry Pis. Use a 32GB micro SD card because Pi-lomar creates a lot of data. The Pi-lomar software uses several Python packages, most of them are already installed with a standard Raspberry Pi build, but it needs a few special items adding.

You need to follow the regular installation process for the operating system from the Raspberry Pi website. 

### On Raspberry Pi 4 & 5

On Raspberry Pi model 4 and 5 computers you can use the latest BOOKWORM 64bit operating system. 

### On Raspberry Pi 3

On Raspberry Pi model 3 computers you must use the older BUSTER 32 bit operating system. 

The BUSTER OS image is no longer available via the Raspberry Pi imager. You can access the Raspberry Pi archive to find a copy of many earlier OS images.

https://downloads.raspberrypi.org/raspios_armhf/images/

I recommend using the 2021-05-07 image as it is the latest Buster image available.

The [Raspberry Pi](https://www.raspberrypi.com/software/) website will guide you through the setup.

### When the operating system is installed

You then need to make some simple configuration changes using raspi-config. These enable remote control of the telescope and allow it to communicate with the Tiny2040 microcontroller.

Set a suitable host name (eg pilomar)

* Enable SSH
* Enable CAMERA
* Enable VNC
* Enable SERIAL PORT
* Disable CONSOLE TO SERIAL PORT

Pi-lomar can run via a remote session ('headlessly') but it's a good idea to keep the RPi auto booting to the desktop (this seems to help auto-mount USB memory too). If you are connecting remotely to the Raspberry Pi I recommend using VNC so that you have the desktop available to you. Reboot the Raspberry Pi and log in.

# Installing the Pi-lomar software

The Pi-lomar software is available via GitHub here...

[Short-bus/pilomar: RaspberryPi based miniature observatory (github.com)](https://github.com/Short-bus/pilomar)

You need to download the Pi-lomar software, directory structure and a script to install the software dependencies. GitHub lets you download the entire project as a zip file, simply extract that file into the /home/pi directory on your Raspberry Pi.

`unzip pilomar-main.zip`

`mv pilomar-main pilomar`

`cd pilomar`

`cd src`

`chmod +x *`

`cd ../scripts`

`chmod +x *`


You now have the basic directory structure under /home/pi/pilomar/, this includes all the initial files, programs and an installation script. If you have problems running the scripts, make sure that the files in the /src and /scripts directories have execute permission.

### SECURITY
Before proceeding! Always check scripts that you download from the internet! Make sure you are happy that they are safe! The scripts/buildpilomar script will install several other packages that the telescope depends upon. At the command line enter the following commands

`cd /home/pi/pilomar/scripts`

For older Buster 32bit operating systems use 

`./buildpilomar_buster32`

for newer Bookworm 64bit operating systems use

`./buildpilomar_bookworm64`

Monitor the output, it will take several minutes to run. It will install a lot of dependencies and may need help if version conflicts appear in the future. Pi-lomar uses a stable version of Raspbian to minimize that risk!

Pi-lomar is now installed. Don't run it yet, it will complain that the microcontroller is missing.

# Setting up the Tiny2040 microcontroller

Install circuit python on the Tiny2040 using these instructions. At this stage you only need a USB cable to connect the Raspberry Pi 4 and the Tiny2040 together.

The Thonny IDE that is included with the Raspbian O/S should be sufficient to read/edit/write/debug the code.py routine on the Tiny2040.

https://circuitpython.org/board/pimoroni_tiny2040/

I recommend installing this version of circuit python.

2022-02-24T18:08:08.000Z    1.4 MB     adafruit-circuitpython-pimoroni_tiny2040-en_GB-7.2.0.uf2

CircuitPython 8.2 also works. Currently pi-lomar does not work with CircuitPython 9.x.

When circuit python is installed, copy /home/pi/pilomar/tiny2040/circuitpython/code.py from the Raspberry Pi onto the Tiny2040 and reboot it. The Tiny2040 LED will show PINK for a moment, then should occasionally flash BLUE. This indicates that the software is running and trying to communicate.

You can perform basic debugging by viewing the SHELL window in Thonny while the Tiny2040 is connected via USB to the RPi.

You can now remove the USB connection between the Raspberry Pi and the Tiny2040. You can now power the Tiny2040 by providing 3V3 power and a GND connection from the Raspberry Pi GPIO header. All further communication will be via the UART pins in the GPIO header. You must connect the TX pin on the RPi to the RX pin on the Tiny2040, then connect the RX pin on the RPi to the TX pin on the Tiny2040.

_WARNING: BEWARE having the GPIO HEADER **AND** the USB cable connected to the motorcontroller at the same time. It may provide two conflicting voltages to the microcontroller. It may damage something._