> This has been tested on Ubuntu 10 and Windows 7.

### 1. Python

Get [Python](https://www.python.org/downloads/) version 2.6 or 2.7.

### 2. NXT-Python and additional drivers

Install [NXT-Python](https://github.com/eelviny/nxt-python) driver by Marcus Wanner.
The installation instructions there will also describe how to install 
USB and/or bluetooth drivers ([PyUSB](https://sourceforge.net/projects/pyusb/) 
and/or [PyBluez](https://github.com/karulis/pybluez)).

### 3. Install NXTurtle

If [pip](https://pip.pypa.io/en/stable/) (recommended) 
or [EasyInstall](https://code.google.com/archive/p/nxturtle/wikis/Installation.wiki) is available, 
then installation on Linux is as easy as:
```
$ sudo pip install -U nxturtle
```
or on Windows:
```
> pip install -U nxturtle
```

Otherwise

  1. [Download](https://pypi.python.org/pypi/nxturtle) the latest source package and extract it.
  1. Open a terminal and `cd nxturtle` (or whatever directory you put it in).
  1. Run `python setup.py install`.

### 4. Build and calibrate your turtle

Build your LEGO Mindstorms NXT turtle. It should meet some requirements:
Read the [[build instructions|ConstructAndCalibrate]] to learn how to build and calibrate your turtle.

### 5. Have fun

Read the [[Tutorial]] to learn how to command your turtle using Python...
