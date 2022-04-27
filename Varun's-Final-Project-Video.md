# Overview

This page provides an overview of Varun Mehta's contribution to the AESD Final Project - Smart Classroom

# Video Outline

See [video.](https://drive.google.com/file/d/1x8iDWLNr6DMLAuLsPzUKeWK90OXrw1Rg/view?usp=sharing)

The video demonstrates:

* Buildroot bringup on server board (Raspberry Pi 4) and enabling SSH functionality. 
* Implementing I2C driver to create an interface between temperature sensor TMP102 and Raspberry Pi board. 
* I2C device recognition by Buildroot system. 
* Temperature value displayed on 16x4 LCD. 
* Implementation of BlueZ stack to send values to and from android application using custom characteristic service.

# Challenges

My most difficult challenge when implementing this project were:

* Implementing BlueZ stack on Raspberry Pi and figuring out a way to create a custom characteristic service for temperature data display.  
* Synchronously updating temp.txt file with updated temperature value. 

# Lessons Learned

* Working of Embedded Linux software on a lower level.
* Installing required packages to create a custom OS for an embedded application. 
* Implementation of Bluetooth stack using BlueZ on BT-GATT layer.

