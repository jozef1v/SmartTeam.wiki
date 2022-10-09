All MATLAB scripts are revived to be transparent and more efficient. Controllers and actuators are made as external functions in separate files.

***

# Fan
The cooling and ventilation control file can be found in script named fanM.m. In M-file is an external function. It provides the value of the control output of the controller “fan act” and the current value of the sampling period “countN” as output parameters. It requires a series of input parameters that are used to perform a control output (setting) of temperature reduction and ventilation. The system control is two-position (on/off).

### Constants of "fanM.m" script
T_avg - average temperature of the greenhouse 

t_max - maximal temperature 

fan_on - fan is on

fan_off - fan is off

fanS - output of property value

***
# Temperature
Vesna greenhouse temperature control file. M-file consists of an external function that provides the value of the control output of the controller 't_act' and the mean value of the temperature 't_val' as output parameters. It requires a series of input parameters that are used to perform a control output (setting) of temperature regulation. The system uses the PID controller and therefore it is important to correctly set the discrete values of the previous control errors 'e_p' and the control outputs 'u_p'.

### Constants of "heatM.m" script

T_top - temperature at the end

T_bot - temperature in origin

t_h - set-point

t_val - average temperature

w_day - it is day

w_night - it is night

e - control error

temp_S - output of property value

time_down - 

time_up - 


***
# Humidity
Humidity control file consists of an external function that provides the mean value of the humidity 'hum_val' and the control output of the humidity controller (pump) 'pump_act' as output parameters. It requires a series of input parameters that are used to perform a control output (settings) of the humidity of the greenhouse interior. The system control is two-position (on/off).

### Constants of "humidM.m" script

HUM_bme - 

HUM_dht - 

h_max - maximum rpm

h_min - ninimum rpm

hum_on - fan on

hum_off - fan off

hum_S - output of property value

