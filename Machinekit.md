# Machinekit

Repository to work with machinekit in a BeagleBone Black with CRAMPS board. It is a fork from https://github.com/machinekit/machinekit and includes additions to work with a linear delta printer and a delta printer with a rotating nozzle plataform for multiple extruders.

## Setting up Machinekit 

The first step for getting started with Machinekit in a BegleBone is writing a Debian image to the Beaglebone using a MicroSD Card:

1. Downloading the image: You can download the image from http://beagleboard.org/latest-images using the command `wget`

2. Verifying the image: `sha256sum imageFile` 

3. Writting the image to the MicroSD Card: `xzcat imageFile.img.xz | sudo dd of=/dev/sdX` (where sdX is the path of the SD card) 

4. Flashing the BBB with the MicroSD card

More information can be found here:   
http://derekmolloy.ie/write-a-new-image-to-the-beaglebone-black/   
http://beagleboard.org/getting-started   


## Linear delta

### Configuration
INI: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.ini   
HAL: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.hal

For the Linear delta configuration we have used the sample configs from:
https://designmakeshare.wordpress.com/2014/06/30/machinekit-delta-configuration-calibration/
https://github.com/brandonheller/linuxcnc

And we have updated some pins on CRAMPS.lineardelta.hal file in order to make it compatible with the actual Machinekit version. 

### Calibration

### PID Parameters

### FDM Standard

## Linear delta with rotating nozzle platform

### Multiple Extruders

### Revolver Axis

### Tool table

