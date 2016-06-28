# Machinekit

Repository to work with machinekit in a BeagleBone Black with CRAMPS board. It is a fork from https://github.com/machinekit/machinekit and includes additions to work with a linear delta printer and a delta printer with a rotating nozzle plataform for multiple extruders.

## Setting up Machinekit 
### Flashing the BBB with the MicroSD card
The first step for getting started with Machinekit in a BegleBone is writing a Debian image to the Beaglebone using a MicroSD Card:

1. Downloading the image: You can download the image from http://beagleboard.org/latest-images using the command `wget`

2. Verifying the image: `sha256sum imageFile` 

3. Writting the image to the MicroSD Card: `xzcat imageFile.img.xz | sudo dd of=/dev/sdX` (where sdX is the path of the SD card) 

4. Flashing the BBB with the MicroSD card: insert the card in the BBB and power it with 5V power supply by connecting the board to the computer with an USB cable. The USB leds will start blinking randomly. Wait for a while, and the board will be flashed.

5. Now you can start the connection with the BBB:
`ssh -X machinekit@beaglebone.local` 
(It is needed to have xorg/x11 installed in order to open the emergent machinekit windows.
`sudo apt-get install xorg`)

Default user and password: machinekit:machinekit

More information can be found here:   
http://derekmolloy.ie/write-a-new-image-to-the-beaglebone-black/   
http://beagleboard.org/getting-started   

### Installing packages

1. Configure Apt for i686, amd64 and arm7 (Beaglebone) for wheezy
`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 43DDF224
sudo sh -c \
  "echo 'deb http://deb.machinekit.io/debian wheezy main' > \
  /etc/apt/sources.list.d/machinekit.list"
sudo apt-get update`

2. Install a realtime kernel 
//(Xenomai realtime kernel (i386, amd64 and Beaglebone))
sudo apt-get install linux-image-3.8.13-xenomai-r78

3. Install runtime packages
sudo apt-get install machinekit-xenomai machinekit-dev

This configuration is done with a Xenomai realtime kernel for i386, amd64 and Beaglebone. For more configuration or for another desired setup: https://github.com/machinekit/machinekit-docs/blob/f6167703fa4d353dedfcb973719ec8908eaa882b/machinekit-documentation/getting-started/installing-packages.asciidoc


## Linear delta

### Configuration
For the Linear delta configuration we have used the sample configs from:
https://designmakeshare.wordpress.com/2014/06/30/machinekit-delta-configuration-calibration/
https://github.com/brandonheller/linuxcnc

And we have updated some pins on CRAMPS.lineardelta.hal file in order to make it compatible with the actual Machinekit version.   

INI: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.ini   
HAL: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.hal  

### Calibration

### PID Parameters

### FDM Standard

## Linear delta with rotating nozzle platform

### Multiple Extruders

### Revolver Axis

### Tool table

