## Properties

### Available Properties
To have a Carbon Dioxide Sensor appear in the Home.app showing a peak level you can setup the flow as carbon dioxide is detected. The following characteristic properties are available:

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| CarbonDioxideDetected | Required | |
| CarbonDioxideLevel | Optional | `{"CarbonDioxideDetected": 579}` |
| CarbonDioxidePeakLevel | Optional | `{"CarbonDioxidePeakLevel": 1000}` |
| StatusActive | Optional | `{"StatusActive":true}` |


### Details

| Characteristic | Format | Accepted Values | Notes |
| --- | :---: | :---: | --- |
| CarbonDioxideLevel | float | 0 - 100,000 | Sets current carbon dioxide level in PPM |
| CarbonDioxidePeakLevel | float | 0 - 100,000 | This is the peak level detected. It could be used as a 24-hour maximum or an all time maximum depending on the Node-RED programming. |
| CarbonDioxideDetected | uint8 | 0, 1 | Value of 0 indicates carbon dioxide levels are normal |
| StatusActive | bool | true/false | `{"StatusActive":true}` / `{"StatusActive":false}` |


## Example

These examples are meant to be copied into your Node-RED system and adapted to your setup.

**Please note:** Different from other HomeKit services (e. g. temperature) the Home.app is not showing the carbon dioxide level on the device icon. To view the current value you have to open the preferences of the device in the Home.app. This works as designed by Apple and can't be changed with characteristics properties. 

### CO2 Sensor

This is a example of a CO2 Sensor that triggers an event message in the Home.app in case the CO2 level is above a peak level. In this example the input nodes is a inject node just for a value of an assumed carbon dioxide level. In real life the author of that example gather the current value from a [Netatmo weather stations](https://www.netatmo.com/en-eu/weather?force_locale=en-eu) by accessing the [Netatmo Connect API](https://dev.netatmo.com/en-US/resources/technical/introduction). The debug node will return values set in the payload as it available in the Home.app on an Apple device.

![bildschirmfoto 2019-03-06 um 10 26 59](https://user-images.githubusercontent.com/37173958/53870816-3597e900-3ffb-11e9-8df7-1dc6074cf7f1.png)

Copyable Node-RED flow:
```
[{"id":"7abf3730.ada2f","type":"homekit-service","z":"755d7c8e.995f8c","bridge":"62369164.fea14","name":"CO2 Livingroom","serviceName":"CarbonDioxideSensor","topic":"","manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{}","x":1000,"y":700,"wires":[["9e41bfe5.062598"]]},{"id":"84ea3e5f.d57fd8","type":"switch","z":"755d7c8e.995f8c","name":"Set CO2 Peaklevel Livingroom","property":"payload","propertyType":"msg","rules":[{"t":"gt","v":"1000","vt":"str"},{"t":"else"}],"checkall":"true","repair":false,"outputs":2,"x":390,"y":700,"wires":[["30818a27.38538e"],["dbd5bfff.4fbff8"]]},{"id":"30818a27.38538e","type":"change","z":"755d7c8e.995f8c","name":"Set HkMsg CO2 PeakLevel Detected","rules":[{"t":"set","p":"payload.CarbonDioxidePeakLevel","pt":"msg","to":"payload","tot":"msg"},{"t":"move","p":"payload","pt":"msg","to":"payload.CarbonDioxideLevel","tot":"msg"},{"t":"set","p":"payload.CarbonDioxideDetected","pt":"msg","to":"1","tot":"num"},{"t":"set","p":"payload.StatusActive","pt":"msg","to":"true","tot":"bool"}],"action":"","property":"","from":"","to":"","reg":false,"x":710,"y":680,"wires":[["7abf3730.ada2f"]]},{"id":"dbd5bfff.4fbff8","type":"change","z":"755d7c8e.995f8c","name":"Set HkMsg CO2 No PeakLevel Detected","rules":[{"t":"set","p":"payload.CarbonDioxidePeakLevel","pt":"msg","to":"payload","tot":"msg"},{"t":"move","p":"payload","pt":"msg","to":"payload.CarbonDioxideLevel","tot":"msg"},{"t":"set","p":"payload.CarbonDioxideDetected","pt":"msg","to":"0","tot":"num"},{"t":"set","p":"payload.StatusActive","pt":"msg","to":"true","tot":"bool"}],"action":"","property":"","from":"","to":"","reg":false,"x":720,"y":720,"wires":[["7abf3730.ada2f"]]},{"id":"9e41bfe5.062598","type":"debug","z":"755d7c8e.995f8c","name":"CO2 Debug","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":1190,"y":700,"wires":[]},{"id":"dfaf00a1.dc4f08","type":"inject","z":"755d7c8e.995f8c","name":"Inject CO2","topic":"","payload":"579","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":160,"y":700,"wires":[["84ea3e5f.d57fd8"]]},{"id":"62369164.fea14","type":"homekit-bridge","z":"","bridgeName":"Node-Red-Homekit-Bridge","pinCode":"270-21-969","port":"34567","allowInsecureRequest":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number"}]
```
This example triggers a message in iOS if the carbon dioxide level raises above 1000 ppm an set the status of the device in the Home.app to _peak level detected_. You can now use that to create an automation in the Home.app triggered by carbon dioxide peak level. If the level would fall below the selected peak level, the Peak level detection will be deactivated (in this example there is no inject node for that). In addition to that you can now ask Siri what the carbon dioxide level in the room you assign the sensor in the Home.app. But most important, if you are using Netatmo Weather Station as the source of your in and outdoor climatic measurement you can now bridge the gap of the missing HomeKit compatibility of Netatmo. 