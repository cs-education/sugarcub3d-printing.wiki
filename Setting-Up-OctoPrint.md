## Background

OctoPrint is a host software that provides a web interface and API allowing users to wirelessly interact with their 3D printers. OctoPrint is compatible with the Ultimaker 2 out-of-the-box. This includes the capability to track the status of, start, or stop a print job and download or upload gcode files via a REST API.

OctoPi is a Raspbian-based distribution that is installed on an SD card and operates on a Raspberry Pi. OctoPi contains all the packages needed to run OctoPrint while connected to a 3D printer.

We used a first generation Raspberry Pi Model B outfitted with a Wi-Pi wireless adapter and a 16GB SD card fitted with OctoPi.

## Installation

[Download and install OctoPi](http://octoprint.org/download/) onto the SD card of the Raspberry Pi.

## Setting Up Network Connectivity

OctoPi must have internet access in order for OctoPrint to work. To add network credentials, you will need to navigate the contents of the SD card. In the root directory, open **octoprint_network.txt** and modify/uncomment the lines for the configuration options needed.

Below is an example of adding a WPA2 secured network with SSID networkID and password sukeersdog. Spaces are allowed.

<img src="https://github.com/Sukeer/sugarcub3d-printing/blob/master/images/octoprint_network.png" width=480>

Your computer must be on the same network as the OctoPi in order for it to be accessible. As of right now, we do not believe that there is a way to get IllinoisNet to work with OctoPrint due to the extra layer of authentication. Look to use local routers and hotspots instead.

## Useful Links

[How to Flash an SD Card](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

[[Guide] Installing OctoPrint for the Ultimaker 2](https://ultimaker.com/en/community/6181-installing-octoprint-for-the-ultimaker-2)

[[Video] Getting started with OctoPrint](https://www.youtube.com/watch?v=MwsxO3ksxm4)