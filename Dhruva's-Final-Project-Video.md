# Overview
This page provides and overview of Dhruva Koley's contribution to the AESD Final Project.

# Video Outline
[Demo Video](https://drive.google.com/open?id=1cpVPiDxicAnLgMKQ8H-xiHPd31mz-3vs)

This video demonstrates:

* Sensor and client shared resource I/O
* Sensor and client data log and status output
* Raspberry Pi 3 B hardware

# Challenges
My most difficult challenges when implementing this project were:

* Implementing the wifi functionality with sparse documentation involving buildroot
* Interprocess synchronization of shared resources through the inotify interface

# Lessons Learned
The most important topics I learned from this project were:

* Make sure that all shared resources are protected by critical sections