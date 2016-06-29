# Multiple Extruders
In order to have multiple extruders -two in that case- it is needed to add a Thermistor channel, a pid and a limit1

1. Adding a new Thermistor channel
    `loadusr -Wn Therm hal_temp_bbb -n Therm -c 04:epcos_B57560G1104,05:epcos_B57560G1104,06:epcos_B57560G1104 -b CRAMPS`   

    CRAMPS board uses analog inputs 3,4,5,and 6:   
    Thermistor 0 = Analog input 4   
    Thermistor 1 = Analog input 5   
    Thermistor 2 = Analog input 6   
    Thermistor 3 = Analog input 3 (shared with touchscreen)    

    Probably to be able to use the analog input 6 you need to change in the file src/hal/user_comps/hal_temp_bbb.py line 195 `if ((pin.pin > 5) or (pin.pin < 0)):` by `if ((pin.pin > 6) or (pin.pin < 0)):`


###2. Adding a pid

# Revolver Axis

# Tool table
