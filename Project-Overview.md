# Overview
This project will setup a remote home air quality monitor. It will use a raspberry pi connected to a ~~spi or~~ i2c air quality sensor and report values to a remote server. Some stretch goals will be to use MQTT/AWS to make the web interface disconnected. An additional stretch goal is to add and LCD and buttons to the raspberry pi setup in order to enable local monitoring as well.


## Motivation
The motivation of this project is to expand my understanding of setting up a yocto linux build. Additionally having a home air quality sensor has been one of my interests for home automation. I also want to setup a linux driver for ~~SPI or~~ I2C so want a sensor that supports one of those protocols. EDIT: Selected device is I2C

## Goals
* Develop a raspberry pi image using yocto
* Use I2C to communicate to air quality sensor
* Use sockets in order to utilize remote monitoring of sensor

## Stretch goals
* Use MQTT for server
* Setup LCD output for local monitoring
* Setup buttons for local control

## Diagram
![image](https://github.com/cu-ecen-aeld/final-project-kpakert/assets/1631339/a2e91a8b-441b-4bda-a732-ab55e510c738)



# Target Build System
Yocto

# Hardware Platform
* Raspberry Pi 4 
* PMSA003I Air Quality Sensor Unit
* LCD Screen (stretch)
* buttons (stretch)


# Open Source Projects Used
* https://circuitpython.org/
* sensor library https://github.com/adafruit/Adafruit_CircuitPython_PM25
  * required packages
  * https://github.com/adafruit/Adafruit_Blinka
  * https://github.com/adafruit/Adafruit_CircuitPython_BusDevice
* Helpful guides:
  * https://learn.adafruit.com/pmsa003i?view=all#python-circuitpython
  * https://blog.scphillips.com/posts/2013/07/getting-a-python-script-to-run-in-the-background-as-a-service-on-boot/



# Previously Discussed Content
* Yocto base
* ~~AESDCHAR~~ Removed from scope
* ~~AESDSOCKET~~ Removed from scope
* ~~Embedded UI Course Project (not currently in a public repository, may create a repo to link here)~~ removed from scope

# New Content
* Building custom image for Raspberry Pi using
* I2C Communication
* IOT interface
* LCD control (stretch)

# Shared Material
[yocto base project](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki) and AESDCHAR/AESDSOCKET for initial payload

# Source Code Organization

Yocto Repository will be hosted at [Yocto Project](https://github.com/cu-ecen-aeld/final-project-kpakert)

Air quality code will be hosted at [App Code Project](https://github.com/kpakert/embedded-linux-final-project-kpakert)

~~Interface code will be hosted at TBD~~ Determined interface code will be in a shared repo with the app code

# Team project members:
Karl Akert - Solo project

# Schedule Page
[Project Schedule](https://github.com/users/kpakert/projects/1/views/1)

# Sprint Edits/Summary

## Sprint 1
* Successfully got a raspberry pi 4 SD card image created using Yocto Poky
* Picked out the PMSA003I air quality sensor, updating relevant sections above as it is an I2C device

## Sprint 2
* Enabled Wifi on the raspberry pi image, currently still running on ethernet
* Enabled I2C on the RPI and was able to read values from the actual sensor
* Determined how I plan to make the application image and display values from the sensor using Python, so planned sprint 3 to include setting up the python environment and brought MQTT in scope.
* Determined I will not be using previous project code from this class, but will be referencing project code from the Embedded UI class I took previously. Will update those references in the next sprint.

## Sprint 3
* Overall getting circtuitpython going was a bigger challenge than expected, ran into a dependency issue with libgpiod for the blinka package. Basically it expected version 1.x.x, but version 2.x.x was being built and the provided recipe did not have any version requirements on it. Being new to this it took me more time to troubleshoot than I would like
* updating reference to circuitpython and related packages for opensource code
* adding some used guides/code
* in the end networking was removed (updated above) and it is currently just reading the log file through ssh to the RPi