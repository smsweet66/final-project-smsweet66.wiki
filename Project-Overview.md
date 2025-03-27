# Overview
The goal of this project is to create a working network-attached thermometer that is able to upload temperature data to a Home Assistant server.
![Raspberry Pi 0W](https://github.com/user-attachments/assets/40696f4c-eefd-43e8-8b75-2546858e4b7e)
# Target Build System
This project will be using the Yocto build system, specifically the scarthgap branch as it is very recent.
# Hardware Platform
This project targets the Raspberry Pi 0W device, which is supported by yocto.
# Open Source Projects Used
* [poky](https://git.yoctoproject.org/)
  - Yocto build system
* [meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi)
  - Provides support for the different Raspberry Pi devices
* [meta-openembedded](https://github.com/openembedded/meta-openembedded)
  - Provides support for networking and multimedia
# Previously Discussed Content
This project will borrow from assignment 6 for the build.sh file and the base layer structure, as well as assignment 8 for the basic device driver structure.
# New Content
* REST API (Used for sending data to the Home Assistant server)
* Rust (both the client and driver will be written in Rust)
# Shared Material
The basis for the build system portion of this project and the build script were both made from my assignment 6 implementation.
# Source Code Organization
* [build-repo](https://github.com/cu-ecen-aeld/final-project-smsweet66)
  * Holds the build configuration for the project
* [thermometer-client](https://github.com/smsweet66/thermometer-client)
  * Reads data from thermometer-device-driver and sends data to Home Assistant server
* [thermometer-device-driver](https://github.com/smsweet66/thermometer-device-driver)
  * Measures temperature from external NTC thermistor
# Schedule Page
[schedule](https://github.com/users/smsweet66/projects/1)