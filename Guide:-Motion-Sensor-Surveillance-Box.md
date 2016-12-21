## Overview
BuzzFeed Open Lab develops free and open source projects to support innovative reporting and storytelling in newsrooms and communities. Surveillance Box is a cost efficient way to tell a story with video snippets which have been triggered by sensors as opposed to traditional human interaction. The snippets can be captured in one sitting or over the course of several days. Later, the footage can be edited together and set to music to share the story of a family or friendly gathering. The prototype here is housed in holiday packaging for subtle documentation near a Christmas tree.

A complete instructional (including set-by-step photos and budget) to build your own Motion-Sensor Surveillance Box will be linked in coming days.

### How it Works
The Surveillance Box is a tier of gift boxes housing a microcomputer which powers a connected infrared camera. The quarter-sized camera module is taped to the side of the middle box and rests against a pin-hole cut out. The computer runs a python script using image arithmetic to detect motion within a specified range. The image arithmetic eliminates the need for physical sensors and instead makes the camera do the detection through a math equation. The camera looks for a delta between images until it calculates reaches assigned threshold. At the threshold, it considers this a detection of motion, launches into preview mode and records that preview for 40 seconds. Else, it continues the same calculation infinitely.

### How One Connects
The microcomputer can run without a display, keyboard and mouse (known as “headless”) following initial configuration in a new location. The accessories are initially required in order to connect to the new location’s WiFi network and institute remote access. Once remote access has been established all functions of the microcomputer will be executable from a designated desktop or notebook on the same network. Remotely sharing a computer’s desktop is achieved through a process called virtual network computing (VNC).

VNC requires a client, host and viewer. The client is usually a web application or a piece of software while the host and viewer refer to the connecting computer and destination computer, respectively. VNC allows full operation of the hosting machine as if it were one of the many desktops on your own computer. With VNC there is little concerns around digital storage on the host machine because files can seamlessly be transferred between host and viewer.

### Project Goals
This project was created with the following questions in mind:
* What kind of storytelling can happen when recording is sensor-triggered instead of human-triggered? 
* With sensor-triggered video, what is the quality and consistency? How does it compare to other footage?
* What is the human-user experience of sensor-triggered video? Does the user feel empowered or helpless? What is it like interfacing and interacting with project?

### Project Specifications
* Raspberry Pi 3 Model B + power supply
* Raspberry Pi NoIR Camera V2 
* 32 Gb Micro SD card + Adapter
* Bluetooth Keyboard & Mouse
* LCD Color Monitor (miniature) 
* "Rainbow Pibow" Raspberry Pi Enclosure
* Cardboard boxes and wrapping paper

## User Guide

###Establish VNC Connection over WiFi between your machine and Raspberry Pi (RPi).

1. Download & install RealVNC Viewer.
2. Identify camera pinhole in middle box. Place gift set under the tree with a good view and near an outlet.
3. Plug in the gift set, monitor and accessories. Connect RPi to WiFi network.
4. Launch VNC Server from upper right corner.
5. Launch terminal and enter commands to start VNC server and determine RPi’s IP address (below).
6. On your computer launch VNC Viewer and begin a new session.
7. Enter the RPi’s IP address to connect.

###Launching the motion detection script.

1. With RPi accessories removed, VNC to the RPi desktop.
2. Navigate to folders. PATH:user/pi/santa_cam/raspxmas.py
3. Double click the python script to open (raspxmas.py).
4. From the Run menu, select 'Run Module'.
5. The script will initially detect a false positive and launch into record and preview mode for 1 minute. (Preview mode only happens when launching the script directly from the Raspberry Pi.)
6. Next, the program will record for one minute following detection of motion. Video files will save to that same folder.

###Deleting Files

1. With VNC Viewer you are able to select any file on the host and use the drop menu to move them to the waste basket. You can also empty the wastebasket afterwards.

###Moving Files

1. Over VNC use the VNC software to navigate the the Transfer files menu from the bottom, right drop menu.*
2. Select transfer files —> Select the files to transfer
3. You may follow above directions to delete the video files when you are done.

###Viewing Files

1. Project files are output in a .h264 format. You may need a special media player to view them.
2. If so, download & install VLC (http://www.videolan.org/vlc/download-macosx.html)
3. Launch VLC and drag the .h264 videos to watch.

###Suggested Software for converting .h264 files 

- Adobe Premiere (adobe.com)
- MPEG Streamclip (squared5.com)
- FFMpeg (ffmpegx.com) 

###Troubleshooting
A list of common issues (read: things that drove me crazy during this project) will be added in coming days.

###VNC Server Commands (For use on Host/RPi)
`if config`

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install` 

`realvnc-vnc-server`

`vncserver`