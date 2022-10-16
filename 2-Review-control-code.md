All MATLAB scripts are revived to be transparent and more efficient. Controllers and actuators are made as external functions in separate files.

***
# Door

Vesna greenhouse door position detection file. doorM file consists of a function that provides the command 'skip' to turn off the control in the greenhouse as an output parameter. It requires an input parameter 'door_val' which numerically indicates the position of the door. If the door is ajar, in such case the control is switched to stand-by mode - temperature, humidity and ventilation control are switched off, light stays on.

### List of used functions
   send_data     - send data to Arduino API Cloud - control inputs, door
                   position.

   email2        - send notification e-mail about detected opened door. It
                   requires email 'door' id parameter.

### List of input variables
   door_val      - door opening position.

### List of output variables
   skip          - command to turn off the Vesna regulation (activated by
                   the presence of an open door).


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

h_max - maximum permitted humidity in the greenhouse (regulated by humidifier).

h_min - minimum permitted humidity in the greenhouse (regulated by humidifier).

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

***
# Anomalies
file detects the anomalies that have arisen. M-file consists of a function that does not provide any output parameter. It requires a series of input parameters that are used to detect unexpected errors (anomalies) associated with Vesna control.
### List of used functions
   anomaly_d     - send notification e-mail. It requires specific error
                   identificator

other variables are described in previous scripts 

***
# Anomaly_d
File for sending notification e-mails when data faults (anomalies) are detected. M-file consists of a function that does not provide any output parameter. It requires an 'id' input parameter that is used to detect unexpected faults (anomalies) associated with Vesna control.

### List of used functions

   email2        - send notification e-mail about detected control
                   anomaly. It requires email 'id' parameter.

### List of input variables

   id            - identifier of the emerged fault (anomaly). Specifies
                  the type of e-mail to send about the corresponding
                   anomaly.

***
# Email

File for sending error e-mail messages. M-file consists of a function that does not provide an output parameter. It requires an 'id' input parameter that is used to detect errors associated with Vesna control.

### List of used functions
  errors        - check the type of error that occurred. If an error
                   occurs, it tries to resolve it and informs the user. It
                   requires error 'id' and 'spec' parameters.

   sendolmail    - specifies the structure of sending an e-mail. It
                   requires parameters 'to' (recipient's e-mail address),
                   'subject' (e-mail subject), 'body' (e-mail message).

### List of input variables
   id            - identifier of the emerged error. Specifies the type of
                   e-mail to send about the corresponding error.

### List of local variables
   subj          - type of the detected error (e-mail subject).

   msg           - description of the detected error (e-mail message).

   source        - sender's e-mail address.

   destination   - recipient's e-mail address.

   password      - sender's password.

   setpref       - set preference of Outlook SMTP.

   props         - set Outlook server properties.

***
# Email2

File for sending anomaly e-mail messages. M-file consists of a function that does not provide an output parameter. It requires an 'id' input parameter that is used to detect unexpected faults (anomalies) associated with Vesna control.

### List of used functions
   errors        - check the type of error that occurred. If an error
                   occurs, it tries to resolve it and informs the user. It
                   requires error 'id' and 'spec' parameters.

   sendolmail    - specifies the structure of sending an e-mail. It
                   requires parameters 'to' (recipient's e-mail address),
                   'subject' (e-mail subject), 'body' (e-mail message).

### List of input variables
   id            - identifier of the emerged fault (anomaly). Specifies
                   the type of e-mail to send about the corresponding
                   anomaly.

### List of local variables
   subj          - type of the detected anomaly (e-mail subject).

   msg           - description of the detected anomaly (e-mail message).

   source        - sender's e-mail address.

   destination   - recipient's e-mail address.

   password      - sender's password.

   setpref       - set preference of Outlook SMTP.

   props         - set Outlook server properties.