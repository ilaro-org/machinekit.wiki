[◄ Previous (Setting up Machinekit)](https://github.com/ilaro-org/machinekit/wiki/Setting-up-Machinekit) || [Next (Rotating nozzle platform)►](https://github.com/ilaro-org/machinekit/wiki/Rotating-nozzle-platform)  

***  

# Configuration

For the Linear delta configuration we have used the sample configs from:   https://designmakeshare.wordpress.com/2014/06/30/machinekit-delta-configuration-calibration/    https://github.com/brandonheller/linuxcnc

And we have updated some pins on CRAMPS.lineardelta.hal file in order to make it compatible with the actual Machinekit version.

INI: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.ini   
HAL: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.hal

# Calibration
In the following URL there is a good explanation about which values you will need to adjust in the INI file and how to do it in order to calibrate your delta machine:   
http://basdebruijn.com/2014/06/setting-up-your-linear-delta-printer-for-machinekit/2/

# FDM Standard
Work on a common Machinekit FMD standard including GCode and naming of HAL components
Source: https://github.com/strahlex/Machinekit-FDM-Standard

#####M104

#####M109

#####M106

Not working yet: M107   
Not tested yet: G22, G23, G28, G29, G29.1, G29.2, G30, M140, M141, M190, M191, M200, M207, M221, M226, M280, M300, M400, M420, M700, M701, M702, M710.   



***

[◄ Previous (Setting up Machinekit)](https://github.com/ilaro-org/machinekit/wiki/Setting-up-Machinekit) || [Next (Rotating nozzle platform)►](https://github.com/ilaro-org/machinekit/wiki/Rotating-nozzle-platform)  

