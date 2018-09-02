# Introduction
This page details how to write a c++ module that is compatible with the openag-firmware Arduino code.

# Module Structure 

All actuators and sensors are sub-classes of Module which is defined by the two files openag_module.h and openag_mdoule.cpp

The declaration of Module is shown below:
```
static const uint8_t OK = 0;
static const uint8_t WARN = 1;
static const uint8_t ERROR = 2;

static const uint8_t CODE_OK = 0;

class Module {
  public:
    // Public methods
    virtual ~Module() {}; // destructor
    virtual uint8_t begin() = 0;
    virtual uint8_t update() = 0;
    virtual void print_readings_as_csv() = 0;

    uint8_t status_level;
    String status_msg;
    uint8_t status_code;

    virtual int cmd(int args) = 0;

//  private:
    int show_status();
    boolean is_cmd(int args, char *cmd);
    int common_cmd(int args);
};
```

Your implementation needs to supply implementations of the virtual public methods in Module. Your implementation also contains the sensor (or actuator) specific code that is required to operator your sensor (or actuator). The following sections demonstrate this process by virtue of implementing the Ph sensor from the Food Computer V1 BOM.

# DFRobot Sensor
The PH Sensor can be found on the [[Food Computer Version 1 BOM|https://github.com/OpenAgInitiative/gro-hardware/blob/master/BOM.xlsx]].  It is a [[DFRobot Part|https://www.dfrobot.com/product-1025.html#.Vg60SBNViko]].

The DFRobot product consists of the PH probe with attached BNC cable, a electronic board, and a 3 pin Arduino type connector cable.

# Create the Sensor Module

## Create a Sub-dir in the lib directory
It is assumed you have cloned the openag-firmware GIT repository and are working on your computer where the clone has been installed.
- ```cd ~/openag-firmware/lib/ ```
- ```mkdir dfrobot_ph``` 
- ```cd ./dfrobot_ph```

## Create Your .h File
- ```vim ph.h```
- Edit the ph.h file to look like the code below.
```
#ifndef DFROBOT_PH 
#define DFROBOT_PH

#if (ARDUINO >= 100)
 #include "Arduino.h"
#else
 #include "WProgram.h"
#endif

#include <openag_module.h>

class SensorPh : public Module {

  public:
    SensorPh(int analog_pin);
    uint8_t begin();
    uint8_t update();
    void print_readings_as_csv();
    int cmd(int args);
    float get_ph();

  private:
    int pin_;
    float ph_;
    float ph_calibration_offset_ = -3.036; 
    float ph_calibration_coefficient_ = 4.406;
};

#endif
```
## create your C++ file
- vim ph.cpp.
- Now edit the file to look like the one below.  Drop down beneath the code to see my comments on the final code.
``` 
#include "ph.h"

SensorPh::SensorPh(int pin) {

   // Set the analong input pin that will be used to read the Ph.
   pin_ = pin;

}

uint8_t SensorPh::begin() {

    //Nothing to be done.
    status_level = OK;
    return status_level;
}

// Calibration adjustments are provided to allow interpretation of the ph_ readings as points on a line.
uint8_t SensorPh::update() {

	ph_ = ph_calibration_offset_ + (((float)analogRead(pin_)* (5.0/1024.0)) * ph_calibration_coefficient_);

    status_level = OK;
    return status_level; 
}

float SensorPh::get_ph() {
    return ph_;
}

void SensorPh::print_readings_as_csv() {
    Serial.print(ph_);
}

int SensorPh::cmd(int args) {

   char read_cmd[] = "read";

   if (this->is_cmd(args, read_cmd)) {
      Serial.print(F("Ph: ")); Serial.println(ph_);
      return make_int(status_level);
   }

   return Module::common_cmd(args);
}
```
The Module code copied above is a skeleton version.  It doesn't include robust error checking or functionality although with this probe I'm not sure how much one can add in the way of error checking.
- The begin function does not need to do anything in order to initialize the Ph probe.  With other sensors one may need to put initiation functions here such as sending a reset command via an i2c bus.
- The update function's purpose is to take a reading from the sensor. This probe has an analog output.  The code reads the analog output (which is a 10 bit ADC reading as an integer), converts it to a voltage value and then applies a linear regression to it.
- One command is implemented in the "cmd" function: 'read'

## Update the firmware to recognize the new Module
- ```cd ~/openag-firmware```
- ```pio run``` - make sure you can compile the new module code without errors. Do not proceed until pio can compile your code without errors.
- Follow the guide at [[Change OpenAg Sensors or Actuators|http://ferguman.blogspot.com/2018/02/change-sensors-or-actuators-used-by.html]] to update your firmware to recognize the new Module.
- ```cd ~openag-firmware```
- ```pio run```` - make sure you can compile without errors after making your changes to openag_modules.cpp

## Test the new module using the serial monitor
- ``` cd ~openag-firmware```
- ```pio run -t upload``` - this will burn the compiled code into the Arduino's flash memory.
- ```pio device monitor --baud 115200 --echo``` - open a serial monitor on your Arduino.
   - (show_mods) - you should see your new sensor in the list. In my case I named it "ph".
   - (c 'ph 'begin) - start the module.
   - (c 'ph 'update) - tell the sensor to take a reading
   - (c 'ph 'read) - Display the last reading.

## Calibrate the Ph Probe
### Take readings in 3 reference solutions
   - Put the probe in the first solution. In my case it was a Ph 4 reference solution.
   - Take 3 readings -> 5.59, 5.59, 5.59
   - Put the probe in the 2nd solution. In my case it was a Ph 10 reference solution.
   - Take 3 readings -> 10.83, 10.73, 10.80
   - Put the probe in the 3rd solution.  In my case it was Ph 7 reference solution. Wait 
   - Take 3 readings -> 7.98, 7.98, 7.96

### Calculate linear regression values
I decided to use the average of my test values (see above) to calculate a two point linear regression for the 4 and 7 Ph test solutions.  
- Goto a linear regression calculator website.  I used [[Graphpad.com|https://www.graphpad.com/quickcalcs/linear1/]].
- Calculate Your New Slope and Offset.
   - For your X values calculate the input voltage that resulted in the reading that your Arduino calculated.  This is in essence reversing the calculation in the code.  The code calculation is:\
```ph_ = ph_calibration_offset_ + (((float)analogRead(pin_)* (5.0/1024.0)) * ph_calibration_coefficient_);```\
So to calculate the original analog voltage use this formula:\
v_original = ((ph_ - ph_calibration_offset_)/ph_calibration_coefficient_)\
  - Here is my calculation:\
[[images/lg_input.jpeg]]\
[[images/lg_result.jpeg]]
- Update the values for ```ph_calibration_offset_``` and ```ph_calibration_coefficient_``` in the code using the Y-Intercept and Slope values calculated by the web based calculator.
- Update your firmware and take a reading in your Ph 4 test solution:
```
(c 'ph 'update)
Module response: OK
OK
(c 'ph 'read)
Ph: 4.00
Module response: OK
```










