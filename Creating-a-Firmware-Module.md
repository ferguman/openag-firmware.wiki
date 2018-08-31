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
    //- void print_readings_as_csv();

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
