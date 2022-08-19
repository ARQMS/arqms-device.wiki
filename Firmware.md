# Architecture 
## Decomposition
The following decoposition shows an overview about Layer 1 and Layer 2:
![decomposition](https://user-images.githubusercontent.com/4846634/183588728-d1e5a885-8913-4db4-9242-f9f3beca359d.png)



**Software Items**
| Element                        | Description |
|------------------------------|----------------------------------------------------------|
| Humi.Main                 | The application which is decomposed in this view |
| CloudLink                 | This item is responsible for connection to cloud |
| Control                   | This item is responsible for central logic and status of the device |
| MeasSensor                | This item is responsible for sensor measurements (opt. sensor calibration) |

**Software Units**
| Element                        | Description |
|------------------------------|----------------------------------------------------------|
| PushButtons                 | This unit is called in the case of a push button event |
| MeasurementFilter                 | This unit filters the measurements |
| GuiUpdater                   | This unit updates all user interface components |
| PowerMgmt                | This unit manages the power supply and battery state |
| WiFi                  | This unit uses a internal state machine to control wifi component and services |
| ConfigurationService | This unit provides a configuration service to change settings without any cloud connection |
| MqttService          | This unit receives and sends mqtt messages to cloud. See also [MQTT Protocol](#topics) |
| Persistency           | This unit reads and writes to EEPROM. See [Layout](#persistency-configuration-layout) for detailed description |
| CoreSM                | This unit controls the device including boot and shutdown event |
| BME680SM              | This unit is responsible for reading and calibrating [BME680 sensor](https://github.com/ARQMS/arqms-device/files/9315130/bst-bme680-ds001.pdf)  |

## Dataflow
This view shows the FreeRTOS tasks and interrupts and how the interacts with each other
![Concept](https://user-images.githubusercontent.com/4846634/181116967-246a2ee5-b239-484f-835d-a630a4000d7d.png)



**Task**
| Element                        | Description |
|------------------------------|----------------------------------------------------------|
| MeasurementFilter                 | The measurement filter receives new measurement values from _MeasSensor_ and receives DevicesInfo from _Control_. The measurement data will be filterd (eg moving average filter) and notifies all subscribers |
| MeasSensor | The _MeasSensor_ receives a snapshot signal that starts reading out all sensor data. The data is passed on to the _MeasurementFilter_ as soon as possible. |
| GuiUpdater | This tasks is updates the ui components like wifi indicator and air quality indicator if needed. It is called each 20ms to support led animation  |
| CloudLink | The _CloudLink_ task is responsible for all WiFi communication. <ul><li>When connection is lost, a notification is send to _Control_</li></ul> |
|Control | The _Control_ task manages the [Main StateMachine](#main-statemachine). This includes following responsibilities: <ul><li>Startup, Standby and Running</li><li>Read/Write data from persistency</li><li>Control BootUp and Shutdown</li><li>[OTA](#ota-update) Software update</li></ul> |
| PowerMgmt | This task is responsible for battery management. It sends battery status periodically to _Control_ task |

**Queue**
| Queue Name | Size | Description |
|--------------------|----------|----------------------------------------------------------|
|Measurement|10| ToDo |


### Main StateMachine
![sm](https://user-images.githubusercontent.com/4846634/180572045-11a21ddc-eb28-4508-bd13-7740c5c7dc86.png)

### Wifi StateMachine
![wifi_sm](https://user-images.githubusercontent.com/4846634/183588445-e8df7b51-c682-4738-858c-b92d66a31667.png)



## Rational for architecture
Espressif provides a IoT framework for ESP32-C3 mcu which allows an easy and efficient development process. It's called 
[IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/index.html) (IoT Development Framework) and supports
most used drivers for all ESP32 family devices. Under the hood [FreeRTOS](https://freertos.org/) is used and can be also 
reused in Humi Device Firmware.


# Memory Management
## Partition Table
For HumiDevice a custom partition is used named `cfg`. See [partition.csv](https://github.com/ARQMS/arqms-device/blob/develop/firmware/partitions.csv) for detailed information.

> **TBD**
> Device contains two OTA memory sections, when firmware downloads bin into inactive section and make it bootable. 
> After some checks inactive partition is marked as active and device starts from there. For next update vic-a-verse

## Persistency Configuration Layout
To save and load persistent data EEPROM is read/written as Key-Value based approach. ESP-IDF Framework already support this concept by [NVS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/storage/nvs_flash.html) (Non-volatile Storage Library). For backward compatibility a version is always stored to same location, so we can easly upgrade older layouts. Downgrade a layout is not supported! All key-value based elements are stored into same [partition](#partition-table).

> **Security issue**
> NVS Encryption is not implemented and therefore all passwords are stored as plain text in EEPROM.

### Data
| Key _(1)_ | Type | Description | Default _(2)_ |
|--|--|--|--|
|version | uint8_t | The layout version which is stored to EEPROM | LATEST_VERSION |
|wifi.ssid| char8_t[32] | The SSID which is used to connect to Wi-Fi. If it's empty, device starts in service mode | _empty_ |
|wifi.pwd | char8_t[64] | The Wi-Fi password |_empty_ |
|dev.sn | char8_t[32] | The Device SerialNumber | AR-xxxx |
|dev.broker | char8_t[64] | The broker url where MQTT data is sent to| mqtt://192.168.0.16:8883 |
|dev.room | char8_t[32] | The room in which devices records data | Office |
|dev.interval  | int32_t | The interval in minutes which is used to send data periodically to cloud | 15 |

1. Key name can not be longer than NVS_KEY_NAME_MAX_SIZE-1=15
    1. char8_t types must be Null-Terminated
2. Default values can be changed by [SDK project configuration](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/kconfig.html)

# Workflows
## First Use
The following sequenz diagram shows the first use - use case. When a Device was never connected by a user to the MQTT broker. 
As start condition:
- The device must be in the ServiceMode 
- The app must be started on any smartphone with a valid logged in user
![device_first_usage_sequenz](https://user-images.githubusercontent.com/4846634/180508984-3a9113d0-530d-4364-8847-44b37bf09705.png)

## Publish Data
TBD

## OTA Update
> **Security Feature:** 
> Only downloads firmware when HTTPS certificate is valid. The certificate is flahsed onto device memory and can not changed over ota!

# Cloud MQTT Protocol
[HDP (HumiDevice Protocol)](https://github.com/ARQMS/arqms-device/wiki/HumiDevice-Protocol)
