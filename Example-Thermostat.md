## Properties

### Available Properties

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| TargetHeatingCoolingState | Required | |
| CurrentHeatingCoolingState | Required| |
| TargetTemperature | Required| |
| CurrentTemperature | Required| |
| TemperatureDisplayUnits | Required| |
| CurrentRelativeHumidity| Optional | `{ "CurrentRelativeHumidity": true }` |
| TargetRelativeHumidity| Optional | `{ "TargetRelativeHumidity": true }` |
| CoolingThresholdTemperature| Optional | only relevant when HeatingCoolingState = 3 |
| HeatingThresholdTemperature | Optional | only relevant when HeatingCoolingState = 3 |

### Details

| Characteristic | Format | Accepted Values | Notes |
| --- | :---: | :---: | --- |
| TargetHeatingCoolingState | int | 0, 1, 2, 3| off = 0, heating = 1, cooling = 2, auto = 3; valid states can be defined in characteristics definition
| CurrentHeatingCoolingState | int | 0, 1, 2, 3| off = 0, heating = 1, cooling = 2, auto = 3; valid states can be defined in characteristics definition
| TargetTemperature | float | 10 - 38 | always in Degree Celsius; in mode _auto_ this is the average between cooling and heating thresholds
| CurrentTemperature | float | 10 - 38 | always in Degree Celsius
| TemperatureDisplayUnits | int | 0, 1 | Degree Celsius = 0, Degree Fahrenheit = 1; has no effect on displayed values, as these are controlled by regional settings in iOS
| CurrentRelativeHumidity| float | 0 - 100 |
| TargetRelativeHumidity| float | 0 - 100 |
| CoolingThresholdTemperature| float | 0 - 100 | defines down to which temperature the appliance will cool, only used in mode _auto_
| HeatingThresholdTemperature | float | 0 - 100 | defines up to which temperature the appliance will cool, only used in mode _auto_

## Examples

These examples are meant to be copied into your Node-RED system and adapted to your setup.

### Thermostats with only Heating and with Heating/Cooling

This flow contains two thermostats. One is only for heating and can be switched on/off, the other has all 4 operating modes.

The flow looks like this:

![image](https://user-images.githubusercontent.com/2277681/54551995-6559d000-49af-11e9-91f7-31ff49c7669e.png)

In Home.app, you will get this:

#### Heating thermostat

Icon view

![Icon Heating](https://user-images.githubusercontent.com/2277681/54556561-655ecd80-49b9-11e9-8a28-bc5d16e6f433.png)

Set temperature

![Set temperature](https://user-images.githubusercontent.com/2277681/54556708-bec6fc80-49b9-11e9-91fb-e0ef3455e4bd.png)

Choose mode

![Choose mode](https://user-images.githubusercontent.com/2277681/54556590-7ad3f780-49b9-11e9-88db-2139c1babab1.png)

Detailed view

![Detail Heating](https://user-images.githubusercontent.com/2277681/54556505-4829ff00-49b9-11e9-90b3-c6c8b97c5463.png)

#### Heating/cooling thermostat

Icon view

![image](https://user-images.githubusercontent.com/2277681/54556754-d9997100-49b9-11e9-8b4b-6755f98a223a.png)

Set temperatures

![image](https://user-images.githubusercontent.com/2277681/54556780-eb7b1400-49b9-11e9-83a4-5cc708989964.png)

Choose mode

![image](https://user-images.githubusercontent.com/2277681/54556801-fafa5d00-49b9-11e9-9731-2509fbbb8e26.png)


Copyable Node-RED flow:
```
[{"id":"71bb32de.e0b0ac","type":"inject","z":"aacd89c2.2cf708","name":"CurrentHeatingCoolingState off","topic":"","payload":"{\"CurrentHeatingCoolingState\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":620,"wires":[["eb3f7f35.275ed"]]},{"id":"120a8ce.c6a3373","type":"debug","z":"aacd89c2.2cf708","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":870,"y":960,"wires":[]},{"id":"f42d56a1.db50d8","type":"inject","z":"aacd89c2.2cf708","name":"TargetHeatingCoolingState off","topic":"","payload":"{\"TargetHeatingCoolingState\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":460,"y":620,"wires":[["eb3f7f35.275ed"]]},{"id":"7349e2ee.759fac","type":"inject","z":"aacd89c2.2cf708","name":"CurrentTemperature 10","topic":"","payload":"{\"CurrentTemperature\":10}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":800,"wires":[["eb3f7f35.275ed"]]},{"id":"8f22babf.1332a8","type":"inject","z":"aacd89c2.2cf708","name":"TargetTemperature 10","topic":"","payload":"{\"TargetTemperature\":10}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":420,"y":800,"wires":[["eb3f7f35.275ed"]]},{"id":"9c3496bd.fe8328","type":"inject","z":"aacd89c2.2cf708","name":"CurrentHeatingCoolingState heat","topic":"","payload":"{\"CurrentHeatingCoolingState\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":660,"wires":[["eb3f7f35.275ed"]]},{"id":"17b83efb.5df391","type":"inject","z":"aacd89c2.2cf708","name":"TargetHeatingCoolingState heat","topic":"","payload":"{\"TargetHeatingCoolingState\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":470,"y":660,"wires":[["eb3f7f35.275ed"]]},{"id":"2e02c54b.ee4eca","type":"inject","z":"aacd89c2.2cf708","name":"CurrentHeatingCoolingState cool","topic":"","payload":"{\"CurrentHeatingCoolingState\":2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":700,"wires":[["eb3f7f35.275ed"]]},{"id":"bdf35b08.d58578","type":"inject","z":"aacd89c2.2cf708","name":"TargetHeatingCoolingState cool","topic":"","payload":"{\"TargetHeatingCoolingState\":2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":470,"y":700,"wires":[["eb3f7f35.275ed"]]},{"id":"9f1612bb.200ea","type":"inject","z":"aacd89c2.2cf708","name":"CurrentTemperature 20","topic":"","payload":"{\"CurrentTemperature\":20}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":840,"wires":[["eb3f7f35.275ed"]]},{"id":"5ceff715.5df388","type":"inject","z":"aacd89c2.2cf708","name":"TargetTemperature 20","topic":"","payload":"{\"TargetTemperature\":20}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":420,"y":840,"wires":[["eb3f7f35.275ed"]]},{"id":"7e073e90.31c72","type":"inject","z":"aacd89c2.2cf708","name":"CurrentTemperature 30","topic":"","payload":"{\"CurrentTemperature\":30}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":140,"y":880,"wires":[["eb3f7f35.275ed"]]},{"id":"89402a3d.d581a8","type":"inject","z":"aacd89c2.2cf708","name":"TargetTemperature 30","topic":"","payload":"{\"TargetTemperature\":30}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":420,"y":880,"wires":[["eb3f7f35.275ed"]]},{"id":"f00041a2.ce66e","type":"inject","z":"aacd89c2.2cf708","name":"TemperatureDisplayUnits Celsius","topic":"","payload":"{\"TemperatureDisplayUnits\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":940,"wires":[["eb3f7f35.275ed"]]},{"id":"73c1a173.df287","type":"inject","z":"aacd89c2.2cf708","name":"TemperatureDisplayUnits Fahrenheit","topic":"","payload":"{\"TemperatureDisplayUnits\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":180,"y":980,"wires":[["eb3f7f35.275ed"]]},{"id":"9975b2ea.252e5","type":"inject","z":"aacd89c2.2cf708","name":"CurrentRelativeHumidity 20","topic":"","payload":"{\"CurrentRelativeHumidity\":20}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":160,"y":1040,"wires":[["eb3f7f35.275ed"]]},{"id":"e0b641c8.151a7","type":"inject","z":"aacd89c2.2cf708","name":"TargetRelativeHumidity 20","topic":"","payload":"{\"TargetRelativeHumidity\":20}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":430,"y":1040,"wires":[["eb3f7f35.275ed"]]},{"id":"173f83f.569c57c","type":"inject","z":"aacd89c2.2cf708","name":"CurrentRelativeHumidity 30","topic":"","payload":"{\"CurrentRelativeHumidity\":30}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":160,"y":1080,"wires":[["eb3f7f35.275ed"]]},{"id":"261af724.7d14e8","type":"inject","z":"aacd89c2.2cf708","name":"TargetRelativeHumidity 30","topic":"","payload":"{\"TargetRelativeHumidity\":30}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":430,"y":1080,"wires":[["eb3f7f35.275ed"]]},{"id":"f63235a2.c01fc8","type":"inject","z":"aacd89c2.2cf708","name":"CurrentRelativeHumidity 40","topic":"","payload":"{\"CurrentRelativeHumidity\":40}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":160,"y":1120,"wires":[["eb3f7f35.275ed"]]},{"id":"bc0b38d8.8b19a8","type":"inject","z":"aacd89c2.2cf708","name":"TargetRelativeHumidity 40","topic":"","payload":"{\"TargetRelativeHumidity\":40}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":430,"y":1120,"wires":[["eb3f7f35.275ed"]]},{"id":"e36bdcc9.32c29","type":"inject","z":"aacd89c2.2cf708","name":"CoolingThresholdTemperature 23","topic":"","payload":"{\"CoolingThresholdTemperature\":23}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":1220,"wires":[["eb3f7f35.275ed"]]},{"id":"91b5fbc2.81d1f8","type":"inject","z":"aacd89c2.2cf708","name":"HeatingThresholdTemperature 21","topic":"","payload":"{\"HeatingThresholdTemperature\":21}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":470,"y":1220,"wires":[["eb3f7f35.275ed"]]},{"id":"b52ecac9.c3f698","type":"inject","z":"aacd89c2.2cf708","name":"CoolingThresholdTemperature 25","topic":"","payload":"{\"CoolingThresholdTemperature\":25}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":1260,"wires":[["eb3f7f35.275ed"]]},{"id":"67476ce3.ae9c54","type":"inject","z":"aacd89c2.2cf708","name":"HeatingThresholdTemperature 22","topic":"","payload":"{\"HeatingThresholdTemperature\":22}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":470,"y":1260,"wires":[["eb3f7f35.275ed"]]},{"id":"7716264a.e09b98","type":"inject","z":"aacd89c2.2cf708","name":"HeatingThresholdTemperature 18","topic":"","payload":"{\"HeatingThresholdTemperature\":18}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":470,"y":1180,"wires":[["eb3f7f35.275ed"]]},{"id":"b60f3788.4adb68","type":"inject","z":"aacd89c2.2cf708","name":"CoolingThresholdTemperature 20","topic":"","payload":"{\"CoolingThresholdTemperature\":20}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":1180,"wires":[["eb3f7f35.275ed"]]},{"id":"29c352ee.0f465e","type":"inject","z":"aacd89c2.2cf708","name":"CurrentHeatingCoolingState auto","topic":"","payload":"{\"CurrentHeatingCoolingState\":3}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":170,"y":740,"wires":[["eb3f7f35.275ed"]]},{"id":"9102b724.964998","type":"inject","z":"aacd89c2.2cf708","name":"TargetHeatingCoolingState auto","topic":"","payload":"{\"TargetHeatingCoolingState\":3}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":470,"y":740,"wires":[["eb3f7f35.275ed"]]},{"id":"eb3f7f35.275ed","type":"function","z":"aacd89c2.2cf708","name":"","func":"\nreturn msg;","outputs":1,"noerr":0,"x":450,"y":960,"wires":[["a523fb3e.497ea8","f50c12fc.0eeeb"]]},{"id":"a523fb3e.497ea8","type":"homekit-service","z":"aacd89c2.2cf708","bridge":"27eae9d3.b636b6","name":"Heating/Cooling Thermostat","serviceName":"Thermostat","topic":"","manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n}","x":660,"y":1000,"wires":[["120a8ce.c6a3373"]]},{"id":"f50c12fc.0eeeb","type":"homekit-service","z":"aacd89c2.2cf708","bridge":"27eae9d3.b636b6","name":"Heating Thermostat","serviceName":"Thermostat","topic":"","manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"TargetHeatingCoolingState\": {\n        \"validValues\": [0, 1]\n    },\n    \"CurrentHeatingCoolingState\": {\n        \"validValues\": [0, 1]\n    }\n}","x":630,"y":940,"wires":[["120a8ce.c6a3373"]]},{"id":"27eae9d3.b636b6","type":"homekit-bridge","z":"","bridgeName":"4","pinCode":"111-11-111","port":"","allowInsecureRequest":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number"}]
```

#### Heating thermostat with auto ON/OFF
Example of thermostat (Heating only) logic below. It turns on (`TargetHeatingCoolingState 1`) and off (`TargetHeatingCoolingState 0`) depending of `CurrentTemperature`.

You _should_ save `TargetTemperature` somehow (DB is a good choice) to store it after NodeRED restart, or you can face serious troubles in real environment.

```
[{"id":"a4cdb4ee.5a6a98","type":"inject","z":"a8398f00.b6f78","name":"20 C","topic":"","payload":"{\"CurrentTemperature\": 20}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":200,"wires":[["3a835329.ea1704"]]},{"id":"f863c75c.17e4d8","type":"inject","z":"a8398f00.b6f78","name":"TT 23","topic":"","payload":"{\"TargetTemperature\": 23}","payloadType":"json","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":130,"y":280,"wires":[["3a835329.ea1704"]]},{"id":"7c6ec8.da050138","type":"inject","z":"a8398f00.b6f78","name":"TT 10","topic":"","payload":"{\"TargetTemperature\": 10}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":320,"wires":[["3a835329.ea1704"]]},{"id":"14d4aa9a.65a4fd","type":"inject","z":"a8398f00.b6f78","name":"15 C","topic":"","payload":"{\"CurrentTemperature\": 15}","payloadType":"json","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":130,"y":240,"wires":[["3a835329.ea1704"]]},{"id":"3a835329.ea1704","type":"homekit-service","z":"a8398f00.b6f78","isParent":true,"bridge":"1f4da0a9.4023c7","parentService":"","name":"CleverThermostat","serviceName":"Thermostat","topic":"","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"TargetHeatingCoolingState\": {\n        \"validValues\": [0, 1]\n    },\n    \"CurrentHeatingCoolingState\": {\n        \"validValues\": [0, 1]\n    }\n}","x":338,"y":176,"wires":[["d8356840.dc236","e4d5b6db.db8a2"]]},{"id":"d8356840.dc236","type":"function","z":"a8398f00.b6f78","name":"Save TEMP/HUM/TT","func":"var T1 = global.get(\"T1\");\n\nif (msg.payload.CurrentTemperature !== undefined) {\n    global.set(\"T1.temperature\", msg.payload.CurrentTemperature);\n}\n\nif (msg.payload.CurrentRelativeHumidity !== undefined) {\n    global.set(\"T1.humidity\", msg.payload.CurrentRelativeHumidity);\n}\n\nif (msg.payload.TargetTemperature !== undefined) {\n    global.set(\"T1.target_temperature\", msg.payload.TargetTemperature);\n}\n\n//node.warn(T1);\n\nif (T1.temperature >= T1.target_temperature) {\n    //node.warn(\"Stop cooling\");\n    var msg = { \n        TargetHeatingCoolingState: 0\n    }\n} else {\n    //node.warn(\"Too cold\");\n    var msg = { \n        TargetHeatingCoolingState: 1\n    }\n}\n\nvar msg = { payload: msg };\n\n//node.warn(msg);\nreturn msg;","outputs":1,"noerr":0,"x":484,"y":296,"wires":[["3a835329.ea1704"]]},{"id":"9c2c5079.b16b","type":"inject","z":"a8398f00.b6f78","name":"Check every 5 sec","topic":"","payload":"T1","payloadType":"global","repeat":"5","crontab":"","once":true,"onceDelay":0.1,"x":170,"y":392,"wires":[["d8356840.dc236"]]},{"id":"e4d5b6db.db8a2","type":"debug","z":"a8398f00.b6f78","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":814,"y":40,"wires":[]},{"id":"a5ee55e0.d63038","type":"function","z":"a8398f00.b6f78","name":"Default variables","func":"var T1 = {\n    target_temperature: 12,\n    temperature: 10,\n    humidity: 11\n}\nglobal.set(\"T1\", T1);\n\nnode.warn(T1);\n\nreturn [T1];","outputs":1,"noerr":0,"x":338,"y":56,"wires":[[]]},{"id":"4f709d78.afb93c","type":"inject","z":"a8398f00.b6f78","name":"","topic":"Setting T1 values on boot","payload":"","payloadType":"date","repeat":"","crontab":"","once":true,"onceDelay":0.1,"x":142,"y":56,"wires":[["a5ee55e0.d63038"]]},{"id":"1f4da0a9.4023c7","type":"homekit-bridge","z":"","bridgeName":"villa-test","pinCode":"111-11-111","port":"","allowInsecureRequest":false,"manufacturer":"ptath","model":"raspberry pi zeroW","serialNo":"12345678"}]
```