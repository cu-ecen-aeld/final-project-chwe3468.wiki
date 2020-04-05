# Project Goals and Motivation
Our project consists of two client devices reading hardware sensor data and communicating it to a single server device for display to the user. This project has applications within the Industrial Internet-of-Things (IIoT) field. This system could be set up in a factory, where a process engineer is observing multiple machine diagnostics from a single control point. 

We will have a many-to-one star network configuration over TCP sockets. Two sensor clients would periodically communicate sensor data to a central server which parses and displays the information for the end-user. The first client device (a Raspberry Pi 3B) will use the built-in SoC temperature sensor to output the current GPU temperature of the device to a file. A file would then be used to periodically log and store that data. A separate task will then read from that file using the inotify interface whenever it has been modified and send the data over TCP sockets to the server device (a Raspberry Pi 2). The server device will display the received data in the order that it is received from the TCP sockets on a screen.

The second client device (a Raspberry Pi 4) will interface with a Logitech C270 webcam via USB and receive image data periodically. A process will then shrink down the image and send it to the server device via TCP sockets whenever the inotify interface detects a change in the image file. The server device will display the received data in the order that it is received from the TCP sockets on a screen.


# Build System
We used Buildroot as our Linux System bring-up tool on each Raspberry Pi.

# Hardware Platform

We will be using the Raspberry Pi (Raspberry Pi 3 B, Raspberry Pi 4, and Raspberry Pi 2 B) for this project. The Raspberry Pi can be used with buildroot. For details about supporting the Raspberry Pi, please visit 
https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Supported-Hardware

# Open Source Projects
We will be referencing the linux device driver source code for implementing device drivers. [lld3](https://github.com/cu-ecen-5013/ldd3)

We will be referencing the OpenCV library for image processing, especially image compression and scaling. [OpenCV](https://opencv.org/)

# Previous Assignment Content
We will be using the following assignment content:
1. buildroot bring-up from assignment 4
2. aesdsocket application from assignment 5,
3. aesdchar kernel module from assignment 8.


# Previously Discussed Course Content
We will be using the following content for our final project:
1. Buildroot
2. Socket server-client implementations
3. Multithreading
4. Timers
5. Char device drivers


# New Content
We will be using IPC and process handling via the inotify interface, task schedulers, timers, etc.

This project will also incorporate additional hardware. The server device will be interfacing with an external display, the Adafruit 2.PiTFT 2.2” HAT. The server device will also interface with a Wi-Fi dongle. In the course, we have not worked with drivers for physical hardware. 

[PiTFT HAT](https://www.adafruit.com/product/2315)

[Edimax USB Wireless Adapter](https://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/in/wireless_adapters_n150/ew-7811un/)

# Shared material
So far, we don’t have any shared material with the class. However, we plan to share our experience using OpenCV for buildroot. This is still work in progress.

# Source Organization
[Project Overview](https://github.com/cu-ecen-5013/final-project-chwe3468/wiki/Project-Overview-Wiki)

[Project Schedule](https://github.com/cu-ecen-5013/final-project-chwe3468/wiki/Schedule)

[Sam's Repo](https://github.com/cu-ecen-5013/final-project-SamSolondz)

[Chutao's Repo](https://github.com/cu-ecen-5013/final-project-chwe3468)

[Dhruva's Repo](https://github.com/cu-ecen-5013/final-project-D-KG5)

# Group Overview
## Team Members
Dhruva Koley - Client 1 buildroot, temperature sensor interface, TCP socket client

Sam Solondz - Server buildroot, SPI-controlled display, USB WiFi adapter, TCP socket server

Chutao Wei - Client 2 buildroot, webcam interface, TCP socket client


# Schedule
[Project Schedule](https://github.com/cu-ecen-5013/final-project-chwe3468/wiki/Schedule)