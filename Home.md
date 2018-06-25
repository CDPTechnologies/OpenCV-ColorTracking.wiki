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

1. Open both ComputerVision and ComputerVisionLib with CDP Studio
1. First build the library project ComputerVisionLib