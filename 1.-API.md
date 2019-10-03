## API commands

Commands are colon separated an can be send via USB/Serial

|Command|Description|
|:------|:----------|
|`info`|returns a colon separated string with all parameters (see below)|
|`version`|returns the software version|
|`on:<0/1>`|switch stirren on|
|`off:<0/1>`|switch stirren off|
|`bon:<0/1>`|switch boost mode on|
|`boff:<0/1>`|switch boost mode off|
|`speed:<0/1>:<rpm>`|set stirrer speed (FANMIN-FANMAX rpm)|
|`bspeed:<0/1>:<rpm>`|set stirrer boost speed (speed-FANMAX rpm)|
|`btime:<0/1>:<min>`|set boost time (0-60)|
|`con:<0/1>`|switch catch mode on|
|`coff:<0/1>`|switch catch mode off|
|`ctime:<0/1>:<min>`|set catch mode interval (60-240 min)|
|`rtime:<0/1>:<sec>`|set speed rise time (0-240 sec)|
|`rnval:<0/1>:<rpm>`|set randon value range (0-1000 rpm)|
|`otime:<0/1>:<hour>`|switch stirrer off after time in hours (1-99 hour, 0 deactivates switch off)|

All commands return a colon separated string with all current parameters:

|Element|Stirrer|Variable in stir.ino|Description|
|:------|:------|:-------------------|:----------|
| 0|0|`F[0]`     |state (0=on, 1=off)|
| 1|0|`v[0]`     |speed (rpm)|
| 2|0|`b[0]`     |boost speed (rpm)|
| 3|0|`rpm[0]`   |rpm|
| 4|0|`xpm[0]`   |averaged rpm|
| 5|0|`r[0]`     |regulation value|
| 6|0|`bstate[0]`|boost state (0=on, 1=off)|
| 7|0|`btime[0]` |boost time (min)|
| 8|0|`cat[0]`   |fish catch mode state (0=on, 1=off)|
| 9|0|`ctime[0]` |fish catch time interval (min)|
|10|0|`rtime[0]` |speed rise time (sec)|
|11|0|`otime[0]` |switch off time (hour)|
|12|0|`rnval[0]` |random value range (rpm)|
|13|0|`rnd[0]`   |current random value (rpm)|
|14|0|           |boost remain (sec)|
|15|0|           |off timer remain (sec)|
|16|1|`F[1]`     |state (0=on, 1=off)|
|17|1|`v[1]`     |speed (rpm)|
|18|1|`b[1]`     |boost speed (rpm)|
|19|1|`rpm[1]`   |rpm|
|20|1|`xpm[1]`   |averaged rpm|
|21|1|`r[1]`     |regulation value|
|22|1|`bstate[1]`|boost state (0=on, 1=off)|
|23|1|`btime[1]` |boost time (min)|
|24|1|`cat[1]`   |fish catch mode state (0=on, 1=off)|
|25|1|`ctime[1]` |fish catch time interval (min)|
|26|1|`rtime[1]` |speed rise time (sec)|
|27|1|`otime[1]` |switch off time (hour)|
|28|1|`rnval[1]` |random value range (rpm)|
|29|1|`rnd[1]`   |current random value (rpm)|
|30|1|           |boost remain (sec)|
|31|1|           |off timer remain (sec)|
|32| |           |software version|
|33| |           |uptime (ms)|
|34| |           |0=ok, 1=error|
