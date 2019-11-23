# Quadcopter Flight Controller
> by Mav Cuyugan

## Development workflow
* [Coding style guidelines](Coding-Style-Guidelines)
* [Continuous integration with Travis CI](Continuous-Integration-with-TravisCI)

## STM32F4 Pin Assignments

* Pin assignments can be found in the schematic in `docs/`

## Software Components

  * [Control Loop](Control-Loop)
  * [Radio Transceiver Module](Radio-Transceiver-Module)
  * [IMU Engine](IMU-Engine)
  * [Motor Driver Module](Motor-Driver-Module)

![Software Architecture](https://i.imgur.com/bUEfN3V.png)

As shown above, the main controller interfaces with the Radio Transceiver module to get user input coming from the remote control, and interfaces with the IMU Engine to get data from the sensors.

The main controller then inputs information to PID controllers to determine how to drive the motors.

A test shell is available for developers to easily determine the state of the system and its components.

## Testing the hardware
A test shell is available to the user when interfacing to the device via UART (baudrate = 921600).

Hardware components testing can be found in the `<root directory>/test_hardware/` folder:
1. [Sending PWM signals to a single brushless motor](Sending-PWM-signals-to-ESC)
2. [Testing ST L3GD20H MEMS gyroscope module](L3GD20H-MEMS-gyroscope)
3. Testing ST LIS3DSH MEMS accelerometer module (coming soon)
4. Testing ST LSM6DSL 6-axis MEMS accelerometer + gyroscope module (coming soon)
5. Testing Parallax Altimeter Module MS5607 (coming soon)

## Useful References
1. [Choosing and matching motor, ESC, and battery](Matching-Motor,-ESC,-and-Battery)
2. [Binding FS-i6 Transmitter to FS-iA6B Transceiver](Binding-FS-iA6B-Transceiver-to-FS-i6-Remote)
3. Prototype Schematic - PCB schematic PDF is at `docs/`