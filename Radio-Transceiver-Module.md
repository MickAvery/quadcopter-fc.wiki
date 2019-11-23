# Intro

The Radio Transceiver Module is responsible for parsing the PPM input coming from the external radio transceiver.

# [Pulse Position Modulation (PPM)](Pulse-Position-Modulation)

PPM allows multiple channels to be represented in a single signal, as opposed to a traditional Pulse Width Modulated (PWM) signal that only represents a single channel. The channels are sent in PPM frames that are 20ms long. Each channel has a pulse width range from 0.6ms to 1.6ms. The final pulse can be up to 10ms long, and signals the end of the frame. In the case of an FS-i6 remote control communicating with an FS-iA6B transceiver, 8 channels are sent in a single PPM frame.

For more details, visit the link above in the PPM header.

# Input Capture

The Radio Transceiver Module takes advantage of ChibiOS' [Input Capture Unit (ICU) API](http://chibios.sourceforge.net/docs3/hal/group___i_c_u.html). Since PPM frames are active-high, a callback is invoked on the falling edge of the signal and the pulse width can be calculated.