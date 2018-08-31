# Introduction
This page details how to write a c++ module that is compatible with the openag Ardiuno firmware.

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

Your implementation merely needs to supply implementations of the virtual public methods. The following sections demonstrate this process by virtue of implementing the Ph sensor from the Food Computer V1 BOM.

# DFRobot Sensor
The PH Sensor can be found on the [[Food Computer Version 1 BOM|https://github.com/OpenAgInitiative/gro-hardware/blob/master/BOM.xlsx]].  It is (erh was) a [[DFRobot Part|https://www.dfrobot.com/product-1025.html#.Vg60SBNViko]].

The DFRobot product consists of the PH probe with attached BNC cable, a electronic board, and a 3 pin Arduino type connector cable.

# Create the Sensor Module

## Create a Sub-dir in ./lib
It is assumed you have cloned the openag-firmware GIT repository and are working on your computer where the clone has been installed.
   - ```cd ~/openag-firmware/lib/ 
   - ```mkdir dfrobot_py``` 
   - ```cd ./dfrobot_py

## Create Your .h File
   - ```cp ../openag
   - ```cp ../openag_firmware_module/openag_module.h ph.h```
   - Edit the ph.h file to look like the code below. We will add private function declarations to this file later on as we discover what we need.
```
//- class Module {
class SensorPh : public Module {

  public:
    SensorPh();
    uint8_t begin();
    uint8_t update();
    void print_readings_as_csv();
    int cmd(int args);
    float get_ph();

//  private:

};
```




