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

## Hardware Prototype

![Flight Controller Prototype](https://i.imgur.com/b8XdC54.jpg)

## Testing the hardware
A test shell is available to the user when interfacing to the device via UART (baudrate = 921600).

## Useful References
1. [Choosing and matching motor, ESC, and battery](Matching-Motor,-ESC,-and-Battery)
2. [Binding FS-i6 Transmitter to FS-iA6B Transceiver](Binding-FS-iA6B-Transceiver-to-FS-i6-Remote)
3. Prototype Schematic - PCB schematic PDF is at `docs/`