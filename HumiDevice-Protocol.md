The HDP protocol is a JSON based protocol. Each topic represents a JSON object with given attributes


## Topics
**/devices/\<_SerialNumber_\>/status**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| BatteryLevel                 | [%]                         | float 0..100                |
| ConnectivityStrength         | [%]                         | float 0..100                |


**/devices/\<_SerialNumber_\>/room/info**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| Humidity             | [%]                         | float 0..100                |
| Pressure                     | [hPa]                       | float                       |
| Temperature                  | [°C]                        | float                       |
| VOC                          | TBD                         | TBD                        |
| CO2                          | TBD                         | TBD                        |

**/devices/\<_SerialNumber_\>/config**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| Role                         | char[32]                    | Role name is used for different update states. eg a role can be DEVELOPMENT, PRODUCTION, BETA etc |

**/devices/\<_Role_\>/updates**
| Field                        | Unit                        | Remarks                     |
|------------------------------|-----------------------------|-----------------------------|
| DownloadURI                  | char[255]                   |                             |