The HDP protocol is a JSON based protocol. Each topic represents a JSON object with given attributes


## Topics
**/devices/\<_SerialNumber_\>/status**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| BatteryLevel                 | float 0..100 [%]            |                             |
| WifiRssi                     | float                       | RSSI                        |
| RunningTime                  | uint [s]                    | Time needs for all processes until it goes back to sleep mode |


**/devices/\<_SerialNumber_\>/room/info**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| Humidity                     | float 0..100 [%]            |                             |
| Pressure                     | float [hPa]                 |                             |
| Temperature                  | float [°C]                  |                             |
| GasResistance                | float [Ohm]                 |                             |

>
> Advanced values like CO2 concentration or VOC2 are calculated on the server.
>

**/devices/\<_SerialNumber_\>/config**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| Channel                      | char[32]                    | Channel name is used for different update states. eg a role can be DEVELOPMENT, PRODUCTION, BETA etc |
| Interval                     | uint                        |                             |

**/devices/\<_Role_\>/updates**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| DownloadURI                  | char[255]                   |                             |
| Version                      | int                         |                             |