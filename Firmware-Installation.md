WARNING - THIS STUFF IS NOT READY YET. DON'T USE!!!! POST A MESSAGE ON THE [OPEN AG FORUM](https://forum.openag.media.mit.edu/) IF YOU HAVE AN INTEREST IN USING THIS STUFF.

# Introduction

Installation procedure for Arduino firmware that is compatible with the [OpenAg Food Computer Version 1](https://wiki.openag.media.mit.edu/food_computer_1), [OpenAg Food Computer Version 2](wiki.openag.media.mit.edu/food_computer_2), or custom devices (C++ skills required).

# Prerequisite

It is assumed that you have a grow device such as the Food Computer wired up and ready to go. For example the Food Computer V1 have hardware assembled as per the [Food Computer V1 Wiring Diagram](https://github.com/OpenAgInitiative/gro-hardware/blob/master/ElectronicsSchematicLarge.pdf).  

# Install PlatformIO

PlatformIO is a software development environment for micro-controllers such as the Arduino Mega 2560.

Install [PlatformIO Core](http://platformio.org/). Refer to the installation instructions on the PlatformIO website for the details. I used the following command to install PlatformIO Core on my Raspberry Pi:

```sudo pip install -U platformio```

# Install Firmware

- Install the [Arudino Mega 2560 Firmware](https://github.com/ferguman/openag-firmware). Instructions for doing this can be found at [Barebones Mega 2560 Install](http://ferguman.blogspot.com/2018/01/openag-firmware-bare-mega-3560-install.html)

- Logon to your Raspberry Pi and update the module file to be the copy that works with the Version 1 Food Computer:
   - ```cd ~/openag-firmware```
   - ```cp ./module_files/fcv1_modules.cpp ./src/openag_modules.cpp```

- Burn new firmware that contains the new module file
   - ```cd ~/openag-firmware```
   - ``` pio run -t upload```

# Explore and Test

# Next Steps

At this point you have a Food Computer V1 running firmware on the Arduino capable of driving all the actuators and reading all the sensors. The design vision of the Food Computer assumes that you now will install software on the Raspberry PI that will be capable of communicating with the Arduino (via the USB port on the Arduino) and this software will then operate the food computer to allow it to grow plants and communicate with users. 

The [fopd](https://github.com/ferguman/fopd) code is intended for just such use.


