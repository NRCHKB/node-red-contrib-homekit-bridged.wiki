## Properties

### Available Properties
To have a Temperature Sensor appear in the Home.app showing the temperature everywhere you have placed a measurement unit for that you can setup the flow displaying the value. The following characteristic properties are available:

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| CurrentTemperature | Required | Not needed for required characteristics. |
| StatusActive | Optional | `{"StatusActive":true}` |
| TemperatureDisplayUnits | Optional | `{"TemperatureDisplayUnits" : 1}` |


### Details

| Characteristic | Format | Accepted Values | Notes |
| --- | :---: | :---: | --- |
| CurrentTemperature | float | -100.0 - 100.00 | The current temperature measured by an accessory. The value is a float in degrees Celsius |
| StatusActive | bool | true/false | `{"StatusActive":true}` / `{"StatusActive":false}` |
| TemperatureDisplayUnits | uint8 | 0, 1 | Charactieristics property is accepted by HomeKit for that service type but has no effect. Values allowed 0=Celsius, 1=Fahrenheit `{"TemperatureDisplayUnits" : 0}`<br> Note the regional settings on your device dictate whether Celsius or Fahrenheit is displayed. |


## Example

### Simple Temperature Sensor
This is a simple example to be copied into your Node-RED system and to be adapted to your setup.

![bildschirmfoto 2019-03-07 um 08 51 30](https://user-images.githubusercontent.com/37173958/53940605-64bf6080-40b6-11e9-8fbc-c0dd84a3cfc6.png)

Copyable Node-RED flow:

```
[{"id":"551d04cf.db904c","type":"change","z":"755d7c8e.995f8c","name":"Set playoad to HkMsg Temperature","rules":[{"t":"move","p":"payload","pt":"msg","to":"payload.CurrentTemperature","tot":"msg"},{"t":"set","p":"payload.StatusActive","pt":"msg","to":"true","tot":"bool"}],"action":"","property":"","from":"","to":"","reg":false,"x":680,"y":460,"wires":[["1d25e931.f81077"]]},{"id":"1d25e931.f81077","type":"homekit-service","z":"755d7c8e.995f8c","bridge":"e933973b.f891d","name":"Temperature Sensor","serviceName":"TemperatureSensor","topic":"","manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"CurrentTemperature\" : 0,\n    \"StatusActive\" : true\n}","x":940,"y":460,"wires":[["ad845a09.a164e"]]},{"id":"575eb49e.792834","type":"comment","z":"755d7c8e.995f8c","name":"Set Payload according to HAP specification","info":"","x":710,"y":400,"wires":[]},{"id":"b8b0c8ca.23abd8","type":"comment","z":"755d7c8e.995f8c","name":"Simulate Temperature Level","info":"","x":220,"y":400,"wires":[]},{"id":"8aa8b3f6.dfbc68","type":"inject","z":"755d7c8e.995f8c","name":"Repeate every 10 sec","topic":"","payload":"true","payloadType":"bool","repeat":"10","crontab":"","once":false,"onceDelay":0.1,"x":200,"y":460,"wires":[["6d31fe18.2648c8"]]},{"id":"6d31fe18.2648c8","type":"random","z":"755d7c8e.995f8c","name":"Random Temperature","low":"-50","high":"50","inte":"false","property":"payload","x":420,"y":460,"wires":[["551d04cf.db904c"]]},{"id":"e933973b.f891d","type":"homekit-bridge","z":"","bridgeName":"Node-Red-HAP-Bridge-01","pinCode":"111-11-111","port":"","allowInsecureRequest":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number"}]
```

The example above is only showing the temperature value. The Home.app shows rounded values in the sensor icons with a precision of 0.5, while other HomeKit supporting apps (e. g. [EVE](https://itunes.apple.com/app/elgato-eve/id917695792?mt=8)) showing the precise value as injected in the flow. Unfortunately this setup doesn't allow to trigger any automation in the Home.app based on the temperature, since Home.app doesn't provide the temperature sensor as the initiator of a flow.

In real life the author of that example gathers the current temperature value from a [Netatmo weather stations](https://www.netatmo.com/en-eu/weather?force_locale=en-eu) by accessing the [Netatmo Connect API](https://dev.netatmo.com/en-US/resources/technical/introduction). This allows to bridge the gap of the missing HomeKit compatibility of Netatmo products.