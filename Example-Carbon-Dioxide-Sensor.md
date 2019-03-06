## Properties

### Available Properties
To have a Carbon Dioxide Sensor appear in the Home.app showing a peak level you can setup the flow as carbon dioxide is detected. The following characteristic properties are available:

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| CarbonDioxideLevel | Optional | `{"CarbonDioxideLevel": 579}` |
| CarbonDioxidePeakLevel | Optional | `{"CarbonDioxidePeakLevel": 1000}` |
| CarbonDioxideDetected | Required |`{"CarbonDioxideDetected": 0}` |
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

**Please note:** Different from other HomeKit services (e. g. temperature sensor) the Home.app is not showing the carbon dioxide level on the device icon. To view the current value you have to open the preferences of the device in the Home.app. This works as designed by Apple and can't be changed with characteristics properties. 

### Simple CO2 Sensor

This example is a simple CO2 sensor that is only ever "triggered" or "normal". The msg.payload going in is either `{"CarbonDioxideDetected":1}` or `{"CarbonDioxideDetected":0}` where 1 is "carbon dioxide detected" and 0 is "normal conditions".

![screen shot 2019-03-06 at 9 51 04 am](https://user-images.githubusercontent.com/38265886/53894230-5cebb780-3ff5-11e9-81d8-fb1ec6fad816.png)

```
[{"id":"abf13091.ebbd38","type":"homekit-service","z":"54339415.36f384","bridge":"b070e578.4eca1","name":"Simple CO2","serviceName":"CarbonDioxideSensor","topic":"","manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{}","x":870,"y":380,"wires":[["e1bd6875.39b18"]]},{"id":"e1bd6875.39b18","type":"debug","z":"54339415.36f384","name":"CO2 Debug","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":1050,"y":380,"wires":[]},{"id":"46f9e422.63a86c","type":"inject","z":"54339415.36f384","name":"Detected","topic":"","payload":"{\"CarbonDioxideDetected\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":680,"y":360,"wires":[["abf13091.ebbd38"]]},{"id":"ea1120d0.634c88","type":"inject","z":"54339415.36f384","name":"Not Detected","topic":"","payload":"{\"CarbonDioxideDetected\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":670,"y":400,"wires":[["abf13091.ebbd38"]]},{"id":"b070e578.4eca1","type":"homekit-bridge","z":"","bridgeName":"Node-Red-Homekit-Bridge","pinCode":"270-21-969","port":"34567","allowInsecureRequest":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number"}]
```

### Full Featured CO2 Sensor

This is a example of a CO2 Sensor that triggers an event message in the Home.app in case the CO2 level is above a threshold level of 1000. In this example the input nodes is a inject node just for a value of an assumed carbon dioxide level. In real life the author of that example gather the current value from a [Netatmo weather stations](https://www.netatmo.com/en-eu/weather?force_locale=en-eu) by accessing the [Netatmo Connect API](https://dev.netatmo.com/en-US/resources/technical/introduction). The debug node will return values set in the payload as it available in the Home.app on an Apple device.

![bildschirmfoto 2019-03-06 um 14 29 28](https://user-images.githubusercontent.com/37173958/53884669-6b00fe80-401c-11e9-8709-2cee51974111.png)


Copyable Node-RED flow:
```
[{"id":"8770fe88.65de18","type":"switch","z":"755d7c8e.995f8c","name":"Check CO2 Peaklevel","property":"payload","propertyType":"msg","rules":[{"t":"gt","v":"1000","vt":"str"},{"t":"else"}],"checkall":"true","repair":false,"outputs":2,"x":480,"y":680,"wires":[["3cf3572b.dd77f"],["aab3e31b.79b0e8"]]},{"id":"3cf3572b.dd77f","type":"change","z":"755d7c8e.995f8c","name":"Set HkMsg CO2 PeakLevel Detected","rules":[{"t":"set","p":"payload.CarbonDioxidePeakLevel","pt":"msg","to":"payload","tot":"msg"},{"t":"move","p":"payload","pt":"msg","to":"payload.CarbonDioxideLevel","tot":"msg"},{"t":"set","p":"payload.CarbonDioxideDetected","pt":"msg","to":"1","tot":"num"},{"t":"set","p":"payload.StatusActive","pt":"msg","to":"true","tot":"bool"}],"action":"","property":"","from":"","to":"","reg":false,"x":790,"y":660,"wires":[["b447171f.8d65d"]]},{"id":"aab3e31b.79b0e8","type":"change","z":"755d7c8e.995f8c","name":"Set HkMsg CO2 No PeakLevel Detected","rules":[{"t":"set","p":"payload.CarbonDioxidePeakLevel","pt":"msg","to":"payload","tot":"msg"},{"t":"move","p":"payload","pt":"msg","to":"payload.CarbonDioxideLevel","tot":"msg"},{"t":"set","p":"payload.CarbonDioxideDetected","pt":"msg","to":"0","tot":"num"},{"t":"set","p":"payload.StatusActive","pt":"msg","to":"true","tot":"bool"}],"action":"","property":"","from":"","to":"","reg":false,"x":780,"y":700,"wires":[["b447171f.8d65d"]]},{"id":"ad845a09.a164e","type":"debug","z":"755d7c8e.995f8c","name":"CO2 Debug","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":1210,"y":680,"wires":[]},{"id":"aae48b15.370328","type":"inject","z":"755d7c8e.995f8c","name":"Inject 567 ppm","topic":"","payload":"567","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":260,"y":660,"wires":[["8770fe88.65de18"]]},{"id":"ac3f99c0.5a69b","type":"inject","z":"755d7c8e.995f8c","name":"Inject 1357 ppm (above peak level)","topic":"","payload":"1357","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":200,"y":700,"wires":[["8770fe88.65de18"]]},{"id":"b447171f.8d65d","type":"homekit-service","z":"755d7c8e.995f8c","bridge":"62369164.fea14","name":"CO2","serviceName":"CarbonDioxideSensor","topic":"","manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"StatusActive\" : true,\n    \"CarbonDioxideLevel\" : 0,\n    \"CarbonDioxidePeakLevel\" : 1000,\n    \"CarbonDioxideDetected\" : 0\n}","x":1050,"y":680,"wires":[["ad845a09.a164e"]]},{"id":"e974015c.28036","type":"comment","z":"755d7c8e.995f8c","name":"Simulate CO2 Level","info":"","x":130,"y":600,"wires":[]},{"id":"2bf9335e.50b4a4","type":"comment","z":"755d7c8e.995f8c","name":"Set and Check Peak Level","info":"","x":490,"y":600,"wires":[]},{"id":"d9d67e9b.e3bdd8","type":"comment","z":"755d7c8e.995f8c","name":"Set Payload according to HAP specification","info":"","x":790,"y":600,"wires":[]},{"id":"62369164.fea14","type":"homekit-bridge","z":"","bridgeName":"Node-Red-Homekit-Bridge","pinCode":"270-21-969","port":"34567","allowInsecureRequest":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number"}]
```
This example triggers a message in iOS if the carbon dioxide level raises above 1000 ppm an set the status of the device in the Home.app to _peak level detected_. You can now use that to create an automation in the Home.app triggered by carbon dioxide peak level. If the level would fall below the selected peak level, the Peak level detection will be deactivated. In addition to that you can now ask Siri what the carbon dioxide level in the room you assign the sensor in the Home.app. But most important, if you are using Netatmo Weather Station as the source of your in and outdoor climatic measurement you can now bridge the gap of the missing HomeKit compatibility of Netatmo. 