[◄ Previous (Rotating nozzle platform)](https://github.com/ilaro-org/machinekit/wiki/Rotating-nozzle-platform)   

***

For slicing, we use KISSlicer. We tried also Slic3r but it gives undesired blobs when printing so we changed.    
To generate the G-code we have the have some issues into account:

#####AXIS: X Y Z A B
With machinekit the extruder axis is A instead of E -used in Marlin and RepRap-. With KISSlicer there is an option to set the Gcode flavour to Machinekit, and this change is done automatically.

On rotating nozzle platform configuration (CRAMPS.lineardelta.revolver) we use axis B to rotate de nozzle platform. The easiest way to use it is by specifying the amount of rotation in the tool table instead of adding it to the gcode file. However, in order to make it work properly we need to add some gcode lines when changing tools:

    T1 M6 G43 ; M6 is needed to afectuate the tool change
    G92 A0 ; Restart the extruder axis
    G1 B0 ; Go to extruding position

In the tool table it is specified the position of the desired tool in the revolver axis, when we change the tool we need to situate this extruder to B0 which is the extruding position: `G1 B0`.

You should use T1,T2 and T3, T0 is the default one and doesn't wotk on this configuration because it is not possible to add offsets in the tool table)


#####M104
Sets the target temperature for the extruder in Celsius. Usage: 
`M104 Pxxx Tx`
- `Pxxx`: desired temperature. On Marlin gcode flavour is Sxxx. In KISSlicer you can change S by P.
- `Tx`: (optional) select the desired extruder to heat. (With configuration CRAMPS.lineardelta.revolver use T1 for extruder0 and T2 for extruder1)

#####M109
Sets the target temperature for the extruder in Celsius, then waits for it to get there before responding. Usage: 
`M109 Pxxx Tx`   

- `Pxxx`: -mandatory parameter- select the desired temperature. On Marlin gcode flavour is Sxxx. In KISSlicer you can change S by P.
- `Tx`: -optional parameter- select the desired extruder to heat.(With configuration CRAMPS.lineardelta.revolver use T1 for extruder0 and T2 for extruder1)

#####M106
Turn on the cooling fan at xxx speed. Usage: 
`M106 Pxxx`

Turn off the cooling fan. Usage: 
`M106 P0`

- `Pxxx` -mandatory parameter- declares the PWM value (0-255).

KISSlicer is using M106 -turn onn- and M107 -turn off- but our Machinekit is not suporting this codes so it is needed to change it manually.







***   

[◄ Previous (Rotating nozzle platform)](https://github.com/ilaro-org/machinekit/wiki/Rotating-nozzle-platform)   