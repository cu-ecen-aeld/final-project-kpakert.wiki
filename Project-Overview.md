# Overview
This project will setup a remote home air quality monitor. It will use a raspberry pi connected to a spi or i2c air quality sensor and report values to a remote server. Some stretch goals will be to use MQTT/AWS to make the web interface disconnected. An additional stretch goal is to add and LCD and buttons to the raspberry pi setup in order to enable local monitoring as well.


## Motivation
The motivation of this project is to expand my understanding of setting up a yocto linux build. Additionally having a home air quality sensor has been one of my interests for home automation. I also want to setup a linux driver for spi or i2c so want a sensor that supports one of those protocols.

## Goals
* Develop a raspberry pi image using yocto
* Create driver to communicate to air quality sensor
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
* Home air quality sensor TBD
* LCD Screen (stretch)
* buttons (stretch)


# Open Source Projects Used
N/A

# Previously Discussed Content
* Yocto base
* AESDCHAR
* AESDSOCKET

# New Content
* Building custom image for Raspberry Pi using
* SPI/i2c driver
* IOT interface
* LCD control (stretch)

# Shared Material
[yocto base project](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki) and AESDCHAR/AESDSOCKET for initial payload

# Source Code Organization
TBD: Modify the content below:

Yocto Repository will be hosted at [Yocto Project](https://github.com/cu-ecen-aeld/final-project-kpakert)

Air quality code will be hosted at [App Code Project](https://github.com/kpakert/embedded-linux-final-project-kpakert)

Interface code will be hosted at TBD

# Team project members:
Karl Akert - Solo project

# Schedule Page
[Project Schedule](https://github.com/users/kpakert/projects/1/views/1)