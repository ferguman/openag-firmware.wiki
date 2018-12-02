# Introduction

Installation procedure for Arduino firmware that is compatible with the [OpenAg Food Computer Version 1](https://wiki.openag.media.mit.edu/food_computer_1), [OpenAg Food Computer Version 2](wiki.openag.media.mit.edu/food_computer_2), or custom devices (C++ skills required).

If you wish to obtain support for this software please fill out the contact form at www.urbanspacefarms.com

# Prerequisite

It is assumed that you have a grow device such as the Food Computer wired up and ready to go. For example the Food Computer V1 have hardware assembled as per the [Food Computer V1 Wiring Diagram](https://github.com/OpenAgInitiative/gro-hardware/blob/master/ElectronicsSchematicLarge.pdf).  

# Install PlatformIO

PlatformIO is a software development environment for micro-controllers such as the Arduino Mega 2560.

Install [PlatformIO Core](http://platformio.org/). Refer to the installation instructions on the PlatformIO website for the details. I used the following command to install PlatformIO Core on my Raspberry Pi:

```sudo pip install -U platformio```

# Compile the Firmware

   - ```git clone https://github.com/ferguman/openag-firmware``` - download the firmware
   - ```vim platformio.ini``` - edit platformio.ini and set the build flag to be one of OA_FC_V1, OA_FC_V2, or don't specify a build flag.  
       - Use OA_FC_V1 to build firmware for the Food Computer Version 1.
       - Use OA_FC_V2 to build firmware for the Food Computer Version 2.
       - Don't use a a build flag if you are building for a custom device.  In this case it is assumed you have created a custom build file.  See the comments in platformio.ini for further details.
    - ```pio run``` - If all goes well your code will be compiled successfully.  This command does not attempt to write the firmware to your Arduino.

# Hook up the Arduino 
You'll need a USB connector that has a Type-A connector on one end and a Type-B connector on the other end.
![USB Connector Picture](https://github.com/ferguman/openag-firmware/blob/master/docs/usb.jpg)





# Burn the Firmware to your Arduino

    - 




- Burn new firmware that contains the new module file
   - ```cd ~/openag-firmware```
   - ``` pio run -t upload```

# Explore and Test

# Next Steps

At this point you have a Food Computer V1 running firmware on the Arduino capable of driving all the actuators and reading all the sensors. The design vision of the Food Computer assumes that you now will install software on the Raspberry PI that will be capable of communicating with the Arduino (via the USB port on the Arduino) and this software will then operate the food computer to allow it to grow plants and communicate with users. 

The [fopd](https://github.com/ferguman/fopd) code is intended for just such use.


