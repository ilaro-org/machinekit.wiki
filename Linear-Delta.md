[◄ Previous (Setting up Machinekit)](https://github.com/ilaro-org/machinekit/wiki/Setting-up-Machinekit) || [Next (Rotating nozzle platform)►](https://github.com/ilaro-org/machinekit/wiki/Rotating-nozzle-platform)  

***  

# Start

To start using machinekit you simply have to run `machinekit` on terminal. Then it will apear a GUI with a configurations selection. In this case select: ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta

# Configuration

Machinekit is based on the HAL component architecture, an intuitive and easy to use circuit model that includes over 150 building blocks for digital logic, motion, control loops, signal processing, and hardware drivers. 

Each configuration is composed of two main files: .ini and .hal. 

On INI file you can find diferent configuration parameters such as the type of kinematics, display, number of axis and some values related to each axis:    
    
    [DISPLAY]
    DISPLAY = axis

    [AXIS_0]
    TYPE =              LINEAR
    MAX_VELOCITY =       350.0
    MAX_ACCELERATION =   3000.0
    ...

On HAL is done all the machine structure: which components it will have ad how they will be connected. For a detailed information about how HAL works see [here](http://www.machinekit.io/docs/hal/intro/#hal-introduction)


For the Linear delta configuration we have used the sample configs from:   https://designmakeshare.wordpress.com/2014/06/30/machinekit-delta-configuration-calibration/    https://github.com/brandonheller/linuxcnc

And we have updated some pins on CRAMPS.lineardelta.hal file in order to make it compatible with the actual Machinekit version.

INI: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.ini   
HAL: https://github.com/ilaro-org/machinekit/blob/master/configs/ARM/BeagleBone/CRAMPS/CRAMPS.lineardelta.hal

# Calibration
In the following URL there is a good explanation about which values you will need to adjust in the INI file and how to do it in order to calibrate your delta machine:   
http://basdebruijn.com/2014/06/setting-up-your-linear-delta-printer-for-machinekit/2/

# FDM Standard
Work on a common Machinekit FMD standard including GCode and naming of HAL components. [Source](https://github.com/strahlex/Machinekit-FDM-Standard)

The codes are implemented using remaps done with O codes, for more information about O codes click [here](http://linuxcnc.org/docs/html/gcode/o-code.html). O codes are write in files of .ngc format, to use this files you need to specify it in the INI file:   

    [RS274NGC]

    # File containing interpreter variables
    PARAMETER_FILE =        pru-stepper.var

    #Path where ngc files containing Ocodes are
    SUBROUTINE_PATH = delta

    # Add FDM-Standard Gx and Mx codes
    REMAP=G22 modalgroup=1 ngc=g22
    REMAP=G23 modalgroup=1 ngc=g23
    REMAP=G28 modalgroup=1 argspec=xyza ngc=g28
    ...

#####M104
Sets the target temperature for the extruder in Celsius. Usage: 
`M104 Pxxx Tx`
- `Pxxx`: (mandatory parameter) desired temperature. On Marlin gcode flavour is Sxxx. In KISSlicer you can change S by P.
- `Tx`: (optional parameter) select the desired extruder to heat. 
    
Ocode:    
    
    o<m104> sub
    #500=0; extruder io start index
    #501=0; not synchronized
    #502=#500
    o100 if [EXISTS[#<i>]]
        o110 if [#<i> EQ 1]
            #501=0
        o110 endif
    o100 endif
    o101 if [EXISTS[#<t>]]
        #502=[#<t>+#500]
    o101 endif
    o102 if [#501 EQ 1]
        M67 E#502 Q#<P>
    o102 else
        M68 E#502 Q#<P>
    o102 endif
    o<m104> end sub 
  
See that it is using M67 and M68, these codes use the hal pin `motion.analog-out-nn` so we need to connect it to an input in hal file:    
    
    sets e0.temp.set  0
    net e0.temp.set motion.analog-out-00 => pid.0.command

In m104.ngc file we changed the extruder io start index from 2 to 0 in order to be able to use more than two extruders. Now we can use the four analog output pins for extruders.  

#####M109
Sets the target temperature for the extruder in Celsius, then waits for it to get there before responding. Usage: 
`M109 Pxxx Tx`   

- `Pxxx`: (mandatory parameter) select the desired temperature. On Marlin gcode flavour is Sxxx. In KISSlicer you can change S by P.
- `Tx`: (optional parameter) select the desired extruder to heat.
   
Ocode:    
    
    o<m109> sub
    #500=0; extruder io start index
    #502=#500
    o100 if [EXISTS[#<t>]]
        #502=[#<t>+#500]
    o100 endif
    M68 E#502 Q#<P>
    M66 P#502 L3 Q1000
    o<m109> end sub

See that it is using M66, this code uses the hal pin `motion.digital-in-nn` so we need to connect it to an input in hal file:   
   
    net e0.temp.meas => comp.0.in1
    net e0.temp.set => comp.0.in0
    net a comp.0.out => motion.digital-in-00

We added a new component 'comp', a two input comparator component with hysteresis. It compares the temperature target (e0.temp.set) with the temperature measure (e0.temp.meas), when the measure reaches the target the output is true and the parser stops to wait.

#####M106
Turn on the cooling fan at xxx speed. Usage: 
`M106 Pxxx`

Turn off the cooling fan. Usage: 
`M106 P0`

- `Pxxx` (mandatory parameter) declares the PWM value (0-255).

Not working yet: M107   
    
Not tested yet: G22, G23, G28, G29, G29.1, G29.2, G30, M140, M141, M190, M191, M200, M207, M221, M226, M280, M300, M400, M420, M700, M701, M702, M710.   



***

[◄ Previous (Setting up Machinekit)](https://github.com/ilaro-org/machinekit/wiki/Setting-up-Machinekit) || [Next (Rotating nozzle platform)►](https://github.com/ilaro-org/machinekit/wiki/Rotating-nozzle-platform)  

