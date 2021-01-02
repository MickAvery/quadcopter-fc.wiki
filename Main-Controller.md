# Intro

The main controller module constitutes the main logical loop of the system. It is responsible for getting data from the [IMU Engine](IMU-Engine) and the [Radio Transceiver](Radio-Transceiver), for running the PID controll loop for flight stabalization, and for providing information to the [Motor Driver](Motor-Driver-Module) on how to drive each of the brushless motors.

# PID Control Loop

There are three PID loops corresponding to roll, pitch, and yaw. Roll and pitch setpoints are angles in order to achieve level flight on neutral RC stick positions. Maximum body tilt about roll and pitch is 45 degrees, and can be configured with `BODY_TILT_MAX` in `fcconf.h`

Yaw setpoint is angular velocity. Configuring change in rate based on yaw stick position can be configured by `RC_EXPO`, `RC_RATE`, `SUPER_RATE`, and `RC_RATE_INCREMENTAL` in `fcconf.h`.

PID coefficients can also be configured in `fcconf.h`.