## Properties

### Available Properties
The stateless programmable switch is meant to replicate the function of a button similar to Logitech Pop or Phillips Hue Remote. It can be used to set scenes in the Home app. In a setup with mixed Node-RED HomeKit devices and authentic HomeKit devices, this setup can be used to control the official HomeKit devices from within Node-RED. The following characteristic properties are available:

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| ProgrammableSwitchEvent | Required |`{"ProgrammableSwitchEvent": 0}` |

### Details

| Characteristic | Format | Accepted Values | Notes |
| --- | :---: | :---: | --- |
| ProgrammableSwitchEvent | uint8 | 0, 1, 2 | 0 means single press, 1 means double press, 2 means long press |

## Examples

These examples are meant to be copied into your Node-RED system and adapted to your setup.

### Single Button

This example is a single button with 3 press options: "Single Press", "Double Press", or "Long Press". Each of these can be set in the Home app to set a scene. Note the scene settings for these buttons is done from within the button settings in the Home app rather than the automation screen.

In the Home app, this example appears as a single button with 3 press actions:

<img width="442" alt="Screen Shot 2019-06-29 at 10 41 45 AM" src="https://user-images.githubusercontent.com/38265886/60386452-7f00be00-9a5a-11e9-9a88-6493163822c9.png">

In Node-RED it will look like:

<img width="436" alt="Screen Shot 2019-06-29 at 10 42 19 AM" src="https://user-images.githubusercontent.com/38265886/60386459-95a71500-9a5a-11e9-931b-ef8a835fcc18.png">

Copyable Node-RED Flow:
```
[{"id":"7d1c7028.435a78","type":"homekit-service","z":"821a2c87.afa08","isParent":true,"bridge":"fc1c5b0d.cd50f8","parentService":"","name":"State Less","serviceName":"StatelessProgrammableSwitch","topic":"","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{}","x":490,"y":480,"wires":[[]]},{"id":"f24f73b8.99fcd8","type":"inject","z":"821a2c87.afa08","name":"0","topic":"","payload":"{\"ProgrammableSwitchEvent\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":250,"y":460,"wires":[["7d1c7028.435a78"]]},{"id":"f120536.bb629b","type":"inject","z":"821a2c87.afa08","name":"1","topic":"","payload":"{\"ProgrammableSwitchEvent\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":250,"y":500,"wires":[["7d1c7028.435a78"]]},{"id":"cc75a2e8.032db","type":"inject","z":"821a2c87.afa08","name":"2","topic":"","payload":"{\"ProgrammableSwitchEvent\":2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":250,"y":540,"wires":[["7d1c7028.435a78"]]},{"id":"fc1c5b0d.cd50f8","type":"homekit-bridge","z":"","bridgeName":"Irrigation","pinCode":"123-45-321","port":"","allowInsecureRequest":false,"manufacturer":"Garage","model":"Pi HAT","serialNo":"3Aplus","customMdnsConfig":false,"mdnsMulticast":true,"mdnsInterface":"","mdnsPort":"","mdnsIp":"","mdnsTtl":"","mdnsLoopback":true,"mdnsReuseAddr":true}]
```

### Multi-button Example

**COMING SOON**

Copyable Node-RED flow:
```
```
