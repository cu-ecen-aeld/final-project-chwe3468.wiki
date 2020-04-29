# Overview
This page provide's an overview of Chutao's contribution to the AESD Final Project

# Video Outline
See [Demo Video](https://drive.google.com/open?id=1MMHPBQ5dEhMo3sCL5-5VTV0HKqpEAxCz)

The video demonstrates
* Image Capturing using Raspberry Pi 4
* Image Send over Socket through WiFi to Sam's Server
* Diagram and design

## Challenges
The hardest challenges of this project came from figuring out the complex dependency for graphics application and driver. I once tried to setup a GUI desktop(like xorg X11) on my RPi 4 with Buildroot. Unfortunately I don't have enough information to figure out where the issue is exactly. I came to a backup plan where I can just use other graphics application that can view images. I spent most of my time reading documentations about graphics application, drivers and related open source project.
* Adding support for graphics driver and 
* Adding support for USB Video Class (UVC) camera 

## Lessons Learned
* I should have used a package manager.
* Read more about the content/documentation before you just use the package/use open-source project. 