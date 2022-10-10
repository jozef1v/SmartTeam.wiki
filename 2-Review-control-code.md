All MATLAB scripts are revived to be transparent and more efficient. Controllers and actuators are made as external functions in separate files.

***
# Door
Vesna greenhouse door position detection file. The script consists of an external function that provides the current door position value 'door_val'. It requires a series of input parameters that are used to send a notification e-mail, alerting the admin of a faulty (anomalous) position of the door. In this case, the control is switched to stand-by mode - temperature, humidity and ventilation control are switched off, lighting is switched on.

### Constants of "DoorM.m" script
door_val - Position of the door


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

w_day - Daytime temperature set-point

w_night - Nighttime temperature set-point

e - control error

temp_S - output of property value

time_down - Day start

time_up - Day end


***
# Humidity
Humidity control file consists of an external function that provides the mean value of the humidity 'hum_val' and the control output of the humidity controller (pump) 'pump_act' as output parameters. It requires a series of input parameters that are used to perform a control output (settings) of the humidity of the greenhouse interior. The system control is two-position (on/off).

### Constants of "humidM.m" script

HUM_bme - sensor 1

HUM_dht - sensor 2

h_max - maximum humidity

h_min - ninimum humidity

hum_on - pump is on

hum_off - pump is off

hum_S - output of property value

***
# Light
M-file consists of an external function that provides the value of the light intensity 'light_val' and
the control output of the lighting controller 'light_act' as output parameters. It requires a series of input parameters that are used to
perform a control output (settings) of the lighting of the greenhouse interior. The system control is two-position (on/off).

### Constants of "LightM.m" script

light_val - light intensity

time_up - Day end

time_down - Day start

light_int - Minimum light intensity

light_on - light is on

light_off - light is off

t_h - Current time

light_S - output of property value