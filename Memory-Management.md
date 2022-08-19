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