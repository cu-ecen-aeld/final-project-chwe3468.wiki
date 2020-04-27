
# Overview
This page provide's an overview of Sam's contribution to the AESD Final Project

# Video Outline
See [Demo Video](https://drive.google.com/file/d/1vRnnouWTrPxy_3cO3SjNs9QxMqHNwLRu/view?usp=sharing)

The video demonstrates
* Log creation/display and image creation/display when clients are connected
* Diagram and design

## Challenges
The hardest challenges of this project came from interfacing with the LCD screen. The physical hardware required specific configuration and interfacing which was determined through extensive research and trial/error.
* Adding support for the 2.2" LCD PiTFT HAT via device tree overlay.
* Correctly writing to the LCD framebuffer.
* Extracting PPM file data and mapping it to the LCD screen. 

## Lessons Learned
* If you can't find a suitable tool for the task you need, write your own. Depending on what this is, it may even save resources.
* Don't make assumptions about hardware, i.e. specifications, needed drivers, implementation.