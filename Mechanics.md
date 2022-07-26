# Mechanics
All step files for 3D printer stored in [housing folder](https://github.com/ARQMS/arqms-device/tree/master/housing)

## HMI Interface
HumiDevice is a IoT device, so any human interfaces are very simple
![device_hmi](https://user-images.githubusercontent.com/4846634/180511109-17cc92e3-c8bf-4baa-92ad-bc1de363d5f8.png)

| No  | Description                 |
|-----|-----------------------------|
| 1   | Shows the WiFi quality. <ul><li>Blue blinking 500ms: search for WiFi connection</li><li>Yellow blinking 50ms: send data</li><li>Red blinking 500ms: connection failed</li><li>None: Device in sleep state </li></ul> |
| 2   | Shows the air quality when usr butten is pressed (3) <ul><li>Good: Good humidity quality, no airing required</li><li>Moderate: Air quality is going worst, airing is required in future</li><li>Poor: Airing is highly recommended, mould can form</li></ul> |
| 3   | Usr Button, shows the air quality |
| 4   | USB-C connector to charge device or debugging/flashing|
| 5   | Reset button, resets device to factory defaults|