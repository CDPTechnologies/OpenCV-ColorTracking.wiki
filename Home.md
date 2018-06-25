![CDP Studio logo](http://cdpstudio.com/Userfiles/Upload/images/logo.png)

Note: this page is work in progress

# Introduction

This project is a small demo of using OpenCV computer vision library with CDP Studio. It includes two projects:

* ComputerVision - contains pre-configured CDP Application that is ready to run
* ComputerVisionLib - contains the C++ code that uses OpenCV

Inside ComputerVisionLib two components are defined:

* Camera - displays image from webcam. If ColorFilter is added, then filters a specific color
* ColorTracking - displays image from webcam and tracks coordinates of a specific color

## Prerequisites

This project depends on OpenCV:

* Download OpenCV from http://download.cdpstudio.com/libs/opencv/3.4.1
* Follow the [Using OpenCV with CDP Studio](http://download.cdpstudio.com/libs/opencv/3.4.1/README.pdf) guide 

# Running the project

## ColorTracking component

1. Make sure OpenCV is downloaded and imported as described under **Prerequisites**
1. Open both ComputerVision and ComputerVisionLib projects with CDP Studio
1. First build the library project ComputerVisionLib. Then run the ComputerVision system

By default the system includes only the ColorTracking component. If successful, one should see three windows:

* Original Image - displays image from webcam. A red circle marks the tracked color (if found on image).
* Trackbars - here it is possible to specify the color to track
* Thresholded Image - highlights matching part of webcam image as a white area. Useful when specifying correct values in Trackbars window.

Next right click on the ComputerVision project and select Connect. Then open the ColorTracking component. There you will see in Signals table `xCoord` and `yCoord` CDP Signals. The mark the location of tracked color. This is the place of the red circle in the Original Image window. The signals could be used to write code that depends on tracking an object of specific color using webcam.

To see the implementation of ColorTracking component, go to Code Mode and open ComputerVisionLib -> Sources -> ColorTracking.cpp.

## Camera component

To test the Camera