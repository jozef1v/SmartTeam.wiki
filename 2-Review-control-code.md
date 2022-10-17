All MATLAB scripts are revived to be transparent and more efficient. Controllers and actuators are made as external functions in separate files. Variables used in the M-files are in a separate section named [List of variables](https://github.com/jozef1v/SmartTeam/wiki/List-of-variables). 

***
# Door

Vesna greenhouse door position detection file includes [variables](https://github.com/jozef1v/SmartTeam/wiki/List-of-variables#door). DoorM file consists of a function that provides the command 'skip' to turn off the control in the greenhouse as an output parameter. It requires an input parameter 'door_val' which numerically indicates the position of the door. If the door is ajar, in such case the control is switched to stand-by mode - temperature, humidity and ventilation control are switched off, light stays on.

### List of used functions
*    send_data     - send data to Arduino API Cloud - control inputs, door
                   position.

*    email2        - send notification e-mail about detected opened door. It
                   requires email 'door' id parameter.


***

# Fan
The cooling and ventilation control file can be found in script named fanM.m with [variables](https://github.com/jozef1v/SmartTeam/wiki/List-of-variables#fan). In M-file is an external function. It provides the value of the control output of the controller “fan act” and the current value of the sampling period “countN” as output parameters. It requires a series of input parameters that are used to perform a control output (setting) of temperature reduction and ventilation. The system control is two-position (on/off).


***
# Temperature
Vesna greenhouse temperature control file. M-file consists of [variables](https://github.com/jozef1v/SmartTeam/wiki/List-of-variables#temperature) and a function that provides the value of the control input 'temp_S' and the mean value of the temperature 't_val', as well as current sample control error 'e_pN' and input 'u_pN' as output parameters. It requires a series of input parameters that are used to perform a control input of temperature regulation. System uses the PID type of controller.

### List of used functions
*   PID_con       - proportional-integral-derivative type of controller.



***
# Humidity
M-file consists of [variables](https://github.com/jozef1v/SmartTeam/wiki/List-of-variables#humidity) and a function that provides the mean value of the humidity 'hum_val' and the control input 'pump_act' as output parameters. It requires a series of input parameters that are used to perform a control input of humidity control. The system controller is two-position (on/off), based on the minimal & maximal required humidity.


***
# Light
M-file consists of [variables](https://github.com/jozef1v/SmartTeam/wiki/List-of-variables#light) and a function that provides the control input 'light_S' as output parameter. It requires a series of input parameters that are used to perform a control input of the lighting control. The system controller is two-position (on/off), based on the external light intensity as well as daytime/nighttime lighting mode.



***
# Anomalies
M-file detects the anomalies that have arisen. M-file consists of [variables](https://github.com/jozef1v/SmartTeam/wiki/List-of-variables#anomalies) and a function that does not provide any output parameter. It requires a series of input parameters that are used to detect unexpected errors (anomalies) associated with Vesna control.
### List of used functions
*   anomaly_d     - send notification e-mail. It requires specific error
                   identificator.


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