# Welcome to my scale
## Introduction
This are a point of sale made for our shops at www.tulsa.eu.
This is desinged to be multipoint of sale working together. 
One of point of sale contain a webservice and a minimal desktop for run firefox in kiosk mode. 
The others points of sale just contain a minimal desktop running firefox in kiosk mode to. 
In a large instalation a server without scale can be used

## Hardware Components
### At least one computer. 
I do it with a raspberry pi4 in a scructure for comercial scale and all componets see photos. I install a archlinux 64 with standard nginx php and mariadb services and zsh, lxqt, firefox and inkscape for userspace 

### A comercial scale. 
It's a point of sale intended to work with a scale named DIBAL DPOS 400.
This Dibal's scale is usb controled with a bash script that put product price in dibal display and save weight to a mysql memory table.

### A multitouch little display
I chose this display due their size 