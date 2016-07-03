[◄ Previous (Linear Delta)](https://github.com/ilaro-org/machinekit/wiki/Linear-Delta) || [Next (G-code)►](https://github.com/ilaro-org/machinekit/wiki/Gcode)  

***  

# Multiple Extruders
In order to have multiple extruders -two in that case- it is needed to add a Thermistor channel, a pid and a limit1

1. Adding a new Thermistor channel   
    `loadusr -Wn Therm hal_temp_bbb -n Therm -c 04:epcos_B57560G1104,05:epcos_B57560G1104,06:epcos_B57560G1104 -b CRAMPS`   

    CRAMPS board uses analog inputs 3,4,5,and 6:   
    Thermistor 0 = Analog input 4   
    Thermistor 1 = Analog input 5   
    Thermistor 2 = Analog input 6   
    Thermistor 3 = Analog input 3 (shared with touchscreen)    

    Probably, to be able to use the analog input 6, you need to change in the file src/hal/user_comps/hal_temp_bbb.py line 195: `if ((pin.pin > 5) or (pin.pin < 0)):` by `if ((pin.pin > 6) or (pin.pin < 0)):`


2. Adding a pid, an extruder heater, and a limit1 (the same way it is done for extruder 0)   
       
        loadrt pid count=3
        loadrt limit1 count=3

        #THREADS
        addf pid.2.do-pid-calcs                   servo-thread
        addf limit1.2                             servo-thread

        # PWM and Temperature Signals
        newsig e1.temp.set   float
        newsig e1.temp.meas  float

        # PID for Extruder 1 temperature control
        net e1.temp.meas    <= Therm.ch-06.value
        net e1.temp.meas    => pid.2.feedback
		
        sets e1.temp.set  0
        net e1.temp.set     => pid.2.command
        net e1.heater  <= pid.2.output
        net e1.heater  => limit1.2.in
        net e1.heaterl <= limit1.2.out
        net e1.heaterl => hpg.pwmgen.00.out.02.value
	
        # Limit heater PWM to positive values
        # PWM mimics hm2 implementation, which generates output for negative values
        setp limit1.2.min 0
	
        # PID Parameters for adjusting temperature control
        # Extruder 1
        #setp pid.2.FF0      0
        #setp pid.2.FF1      0
        setp pid.2.FF2      0
        setp pid.2.Pgain  0.30
        setp pid.2.Igain  0.00001
        setp pid.2.Dgain  0.9375
        setp pid.2.maxerrorI 1.0
        setp pid.2.bias    0.5`

3. Multiplex the stepper pins depending of iocontrol.0.tool-number
   The stepper motor will change when changing the tool. In this case we use T1,T2 due to T0 is the default tool. To do it we use two multiplexors -one for direction pins and one for step pins- which will have the stepper pins as input.    

        #Loading components
        loadrt mux_generic config="s3u,s3u"
        loadrt conv_s32_u32
 
        #THREADS
        addf mux-gen.00                           servo-thread
        addf mux-gen.01                           servo-thread
        addf conv-s32-u32.0 			servo-thread
       
        #setp hpg.stepgen.03.step_type       0
        # P8.30 GPIO2.25
        # setp hpg.stepgen.03.steppin         83
        # P8.21 GPIO1.30
        #setp hpg.stepgen.03.dirpin          92
			
        newsig stool s32
        newsig utool u32
	
        net stool iocontrol.0.tool-number => conv-s32-u32.0.in
        net utool conv-s32-u32.0.out => mux-gen.00.sel-int
        net utool conv-s32-u32.0.out => mux-gen.01.sel-int
	
        newsig esteppin u32
        net esteppin mux-gen.00.out-u32 hpg.stepgen.03.steppin
        setp mux-gen.00.in-s32-01          83      #T1
        setp mux-gen.00.in-s32-02          37      #T2
			
        newsig edirpin u32
        net edirpin mux-gen.01.out-u32 hpg.stepgen.03.dirpin
        setp mux-gen.01.in-s32-01          92       #T1
        setp mux-gen.01.in-s32-02          36       #T2


# Revolver Axis
A new stepper motor is needed to be able to rotate the nozzle platform and change the extruders. A new angular axis (B) is added to control this stepper.   

INI file:   

    [AXIS_4]   
    TYPE = ANGULAR   

[...] Other parameters to determine
   
    HOME =                  0.000
    HOME_OFFSET =           0.00
    HOME_SEQUENCE =         0

    HOME_SEARCH_VEL =       -100.0
    HOME_LATCH_VEL =        100.0

Homming is needed to locate the different extruders. BEcause CRAMPS only have six limit pins we use the limit-x-min pin -our machine doesn't have min limits-.

HAL file:   
Add a new axis   
 
    B [4] Axis (Revolver)
    [...](Like axis 3)

In Limit Switches add:

    # revolver homming (provisionally limit-x-min)
    net limit-x-min => axis.4.home-sw-in


# Tool table

The amount of rotation of the revolver axis needed for each extruder have to be determined in the tool table (B axis).

    T1 P1 Z0 B0 D0.125 
    T2 P2 Z0.25 B0.3 D0.0625 
    T3 P3 Z0 B0.6 D0.201 

This table is also useful if it is needed to adjust the extruder position when changing tools (XYZ cartesian coord's) or specify the tool diameter D.

This file 'tool.tbl' is located in the same path than the configuration files (INI and HAL) and you can select it in the INI:

    [EMCIO]

    # tool table file
    TOOL_TABLE =            tool.tbl

You can also modify it throught some GUIs like AXIS.



***


[◄ Previous (Linear Delta)](https://github.com/ilaro-org/machinekit/wiki/Linear-Delta) || [Next (G-code)►](https://github.com/ilaro-org/machinekit/wiki/Gcode)  