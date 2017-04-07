# PWM Signals to ESC
Navigate to `<root directory>/test_hardware/PWM_TO_ESC/`

## Introduction
Quadcopters generate thrust using brushless motors. To do this, flight controllers drive motors using an intermediary [**Electronic Speed Controller (ESC)**](https://en.wikipedia.org/wiki/Electronic_speed_control). Flight controllers send [**Pulse Width Modulation (PWM)**](https://en.wikipedia.org/wiki/Pulse-width_modulation) signals to the ESC, which in turn produces an AC power output to the brushless motors causing them to spin.

It is therefore very important to know how to generate PWM signals to send to the ESC's. In this demo, PWM signals are controlled by user inputs from a serial monitor prompt, and then sent to an ESC.

## Hardware
The following components were used to test this function:
1. **Controller** - [STM32F4 Discovery development board for STM32F407](https://www.digikey.com/product-detail/en/stmicroelectronics/STM32F407G-DISC1/497-16287-ND/5824404)
2. **Motor** - [EMAX Model MT2216 810KV Multirotor Motor](https://www.emaxmodel.com/emax-cooling-series-multicopter-motor-mt2216-kv810.html)
3. **ESC** - [EMAX Model Lightning 30A ESC](https://www.emaxmodel.com/lightning-30a-esc.html)
4. **Battery** - [E-flite 2800mAh 4S 14.8V 30C LiPo, 12 AWG EC3](http://www.e-fliterc.com/Products/Default.aspx?ProdID=EFLB28004S30)

## Software
The software was built using [ChibiOS open source RTOS](http://www.chibios.org/).
The main components of the software are:
1. PWM Driver
2. Serial-to-USB Driver
3. USB Driver
4. Shell Prompt Driver (to controll PWM duty cycle percentage)

## Pulse Width Modulation
The STM32F4 board sends a 400MHz PWM signal to the ESC, with the maximum and minimum pulse widths set to 2ms and 1ms respectively. This is in line with ESC specifications. Online research suggests a PWM frequency of 50Hz to 400Hz, I chose 400Hz because it's then easy to compute how long the pulse width is so that they range from 1ms to 2ms, and signal refreshing becomes so much smoother.

## Assembly
The demo uses PIN-B7 of the STM32F4 board to drive PWM signals to the ESC. You need jumper wires to connect the board and ESC.
1. Connect the ground (**GND**) pin of the STM32F4 board to the ground wire of the ESC.
2. Connect pin B7 (**PB7**) of the STM32F4 board to the signal wire of the ESC.
3. Connect the STM32F4 board to power, and connect the Serial interface as well using a Micro USB cable. 

## Build and loading into board
Compiling is the same as that of compiling the code in the `master` branch. Just run `make`.

[![asciicast](https://asciinema.org/a/3ino6qzffg7qr30fhmxxnvwpb.png)](https://asciinema.org/a/3ino6qzffg7qr30fhmxxnvwpb)

To load and run the code, you need **three** open terminal windows. In each window, do the following:
1. Run `openocd -f stm32f4.cfg`

[![asciicast](https://asciinema.org/a/4roy9inn2j0iu7bj7fkfijw29.png)](https://asciinema.org/a/4roy9inn2j0iu7bj7fkfijw29)

(**Don't kill the openocd process by pressing Ctrl+C! I just couldn't stop asciinema recording without doing so first, so just let openocd run and move on to another terminal window**)

2. Run `arm-none-eabi-gdb build/pwm_to_esc.elf`. This will bring you to a prompt that's the same as a regular GDB prompt. In the prompt, run:
    1. `tar ext :3333`
    2. `mon reset halt`
    3. `load` and then `run`

[![asciicast](https://asciinema.org/a/andtlq66899i74zgekc2e7cae.png)](https://asciinema.org/a/andtlq66899i74zgekc2e7cae)

(**Again, don't quit GDB. I really gotta learn how to cut asciinema videos...**)

3. Run `ls -cltr /dev/tty*` to find the associated serial interface of the board. We will want to connect to the one in the bottom-most line (aka the most recently modified one).

[![asciicast](https://asciinema.org/a/919svkwghdt3zx2av2hka8496.png)](https://asciinema.org/a/919svkwghdt3zx2av2hka8496)

For example, if what we get is `/dev/ttyACM1`, then we connect to that serial interace by running `sudo screen /dev/ttyACM1` (you can use **minicom** too if you want, whatever connects you to a serial interface).

## Shell Commands
After connecting to the serial interface, the prompt accepts the following commands. Type these commands in and press Enter:
* `max` - send the highest duty cycle percentage that is set (80%, or a 2ms pulse for a 400Hz signal)
* `min` - send the lowest duty cycle percentage that is set (40%, or 1ms pulse for a 400Hz signal)
* `inc` - increment the current duty cycle, depending on user settings (will NOT go over 80% though)
* `dec` - decrement the current duty cycle, depending on user settings (will NOT go under 40% though)
