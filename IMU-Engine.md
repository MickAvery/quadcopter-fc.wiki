# Intro

The Inertial Measurement Unit (IMU) Engine is responsible for polling the IMU sensors (accelerometer, gyroscope, magnetometer, and altmeter) and makes them ready for data processing. The polling rate is 100Hz.

# Sensor Bus

Each of the sensors interface with the microcontroller (MCU) via an I2C bus with a frequency of 400kHz. An I2C bus helps simplifying the bus and minimizing the number of pins assigned on the MCU. I2C only needs an SDA data line and an SCL clock line, as opposed to an additional SDO data line and a CS line for EACH sensor when using SPI!