# Overview

This page provide's an overview of Amey Dashaputre's contribution to the AESD Final Project - Smart Classroom

# Video Outline

See [video.](https://drive.google.com/file/d/10UupqmyhNajumrjONE_2I4ga74vIEW4q/view?usp=sharing)

The video demonstrates:

* Implementation of basic socket communication between server and client. 
* Reading data from two files, combining the data to create a small data packet and sending it to client over socket.
* Client reads the data and separates name and temperature values from the data packet and displays both values on 16x4 LCD display.
* Implementation of BlueZ stack for communication between android app and Client.
* Creating a GPIO driver using WiringPi to interface a 16x4 LCD display.

# Challenges

My most difficult challenge when implementing this project were:

* Reading from multiple files and creating a combined data packet that can be sent over socket.
* On the client side, separating two different data and printing it accordingly on a 16x4 LCD display.

# Lessons Learned

* Working of Embedded Linux software on a lower level.
* Installing required packages to create a custom OS for an embedded application. 
* Understanding open source resources like Buildroot documentation, GPIO library.



