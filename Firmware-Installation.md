# Introduction

Installation procedure for Arduino firmware that is compatible with the [OpenAg Food Computer Version 1](https://wiki.openag.media.mit.edu/food_computer_1), [OpenAg Food Computer Version 2](wiki.openag.media.mit.edu/food_computer_2), or custom devices (C++ skills required).

If you wish to obtain support for this software please fill out the contact form at www.urbanspacefarms.com

# Prerequisite

It is assumed that you have a grow device such as the Food Computer wired up and ready to go. For example the Food Computer V1 have hardware assembled as per the [Food Computer V1 Wiring Diagram](https://github.com/OpenAgInitiative/gro-hardware/blob/master/ElectronicsSchematicLarge.pdf).  

# Install PlatformIO

PlatformIO is a software development environment for micro-controllers such as the Arduino Mega 2560.

Install [PlatformIO Core](http://platformio.org/). Refer to the installation instructions on the PlatformIO website for the details. I used the following command to install PlatformIO Core on my Raspberry Pi:

```sudo pip install -U platformio```

# Install the Open Ag Firmware code

   - ```git clone https://github.com/ferguman/openag-firmware``` - download the firmware

# Prepare a Configuration File

The configuration file is a *.h file that contains declarations of all the Modules that will be contained in your firmware.  Before you build your firmware you need to prepare this file or decide which of the built in Configuration Files you are going the use. Review the instructions contained in the comments in the platform.ini file.  The software comes with built in hardware configuration files. For custom grow devices you will have to write your own configuration file.  You may find it helpful to start with one of the built in configuration files (e.g. configuration_fcv1.h) and edit it to be suitable for your hardware.

# Compile the Firmware

   - ```vim platformio.ini``` - edit platformio.ini and set the build flag as appropriate. The comments in this file contain instructions on how to set the build flag.
   - ```pio run``` - If all goes well your code will be compiled successfully.  This command does not attempt to write the firmware to your Arduino.

# Hook up the Arduino 
You'll need a USB connector that has a Type-A connector on one end and a Type-B connector on the other end.

![USB Type A to Type B Cable](https://github.com/ferguman/openag-firmware/blob/master/docs/usb.jpg)

Connect the Arduino to the Raspberry Pi using a cable similar to that pictured above.  Note: The Mega 2560 Arduino has a USB connector and a power connector. For applications requiring little power one can power the Arduino via the USB cable with no need to attach a power source to the Arduino power connector.

# Flash the Arduino

```pio run -t upload``` - This command will compile the code and then flash the Arduino.

# Open a Serial Monitor
At this point the Arduino is listening for commands on its serial port.  Use PlatformIO to open a serial monitor to the Arduino which connects to this serial port.

```pio device monitor --baud 115200 --echo```

After running the above command you should see something like the lines copied below displayed on your monitor shell.

pi@germ:~/openag-firmware $ pio device monitor --baud 115200 --echo
--- Miniterm on /dev/ttyACM0  115200,8,N,1 ---
--- Quit: Ctrl+C | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H ---
Open Ag Serial Monitor Starting.
Serial Monitor Commands
The serial monitor has a built in suite of test functions. Type the following command in your monitor window to execute these tests:

```(unit_tests)```

After running the above command your monitor window should look something like the screen shot below:

![Unit Test Output](https://github.com/ferguman/openag-firmware/blob/master/docs/unittests.jpeg)

If all the tests pass then you can have some comfort that your version of the Serial Monitor is stable.

Use the help commands to get started.

```(help)```

![Help Output](https://github.com/ferguman/openag-firmware/blob/master/docs/help.jpeg)

```(i2c_help)```

![i2c Help Output](https://github.com/ferguman/openag-firmware/blob/master/docs/i2c.jpeg)

```(openag_help)```

Note: The openag commands are intended to be used for debugging, repairing, and snooping on Food Computer V1 and V2 systems.

![OpenAg Help Output](https://github.com/ferguman/openag-firmware/blob/master/docs/openaghelp.jpeg)

# Next Steps

At this point you have a grow device running firmware on the Arduino capable of driving all the actuators and reading all the sensors. It is assumed that you will install software on the Raspberry PI that will be capable of communicating with the Arduino (via the USB port on the Arduino) and this software will then operate the grow device to allow it to grow plants and communicate with users. 

The [fopd](https://github.com/ferguman/fopd) code is intended for just such use.

# Serial Monitor Support

The Serial Monitor should be considered an alpha release.  It lacks obvious functionality such as 1-Wire and digital pin control that the typical hardware hacker would naturally want.  Also this type of functionality is really tortuous to implement on RAM poor processors such as the Arduino 2560 so the Serial Monitor performance will be limited.

If you wish to contribute code or provide feedback please post your interest on the Openag Forum. I will keep an eye out and try to contact interested parties, but please be patient, this is a sidelight for me.

You might also want to look at: [How to create custom sensor/actuator drivers for the openag firmware](http://ferguman.blogspot.com/2018/02/change-sensors-or-actuators-used-by.html) 


