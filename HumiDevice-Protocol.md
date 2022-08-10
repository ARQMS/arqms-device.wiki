# MQTT HumiDevice Protocol
## Topics
**/devices/\<_SerialNumber_\>/status**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| BatteryLevel                 | [%]                         | float 0..100                |
| ConnectivityStrength         | [%]                         | float 0..100                |


**/devices/\<_SerialNumber_\>/room/humidity**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| RelativeHumidity             | [%]                         | float 0..100                |


**/devices/\<_SerialNumber_\>/room/pressure**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| Pressure                     | [hPa]                       | float                       |


**/devices/\<_SerialNumber_\>/room/temperature**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| temperature                  | [°C]                        | float                       |


**/devices/\<_SerialNumber_\>/room/voc**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| TBD                          |                             |                             |


**/devices/\<_SerialNumber_\>/room/co2**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| TBD                          |                             |                             |

**/devices/\<_SerialNumber_\>/config**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| Role                         | char[32]                    | Role name is used for different update states. eg a role can be DEVELOPMENT, PRODUCTION, BETA etc |

**/devices/\<_Role_\>/updates**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| DownloadURI                  | char[255]                   |                             |