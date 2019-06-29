## Properties

### Available Properties
The stateless programmable switch is meant to replicate the function of a button similar to Logitech Pop or Phillips Hue Remote. It can be used to set scenes in the Home app. In a setup with mixed Node-RED HomeKit devices and authentic HomeKit devices, this setup can be used to control the official HomeKit devices from within Node-RED. The following characteristic properties are available:

**Single Button:**

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| ProgrammableSwitchEvent | Required |`{"ProgrammableSwitchEvent": 0}` |

**Multi Button (Parent Service)**

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| ServiceLabelNamespace | Required |`{"ServiceLabelNamespace": {"MinValue":1,"MaxValue":1}}` (sets namespace to numbers 1,2,3...) |
| ServiceLabelIndex | Required |`{"ServiceLabelIndex": {"MinValue":2,"MaxValue":2}}` (sets to "button 2") |
| ProgrammableSwitchEvent | Required |`{"ProgrammableSwitchEvent": 0}` |


### Details

| Characteristic | Format | Accepted Values | Notes |
| --- | :---: | :---: | --- |
| ProgrammableSwitchEvent | uint8 | 0, 1, 2 | 0 means single press, 1 means double press, 2 means long press |
| ServiceLabelNamespace | uint8 | 0, 1 | 0 means "Dot names", 1 means "numeral names 1, 2, 3" |
| ServiceLabelIndex | uint8 | 1, 2, 3, etc | Numbers the buttons in a multi button service |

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

For a multi-button example, each button gets up to 3 actions. My example will show 3 buttons each with 3 actions. The buttons are set up very similar to the above example - but with `ServiceLabel` as the Parent node and `StatelessProgrammableSwitch` as the linked node.

The required configurations will go in `Characteristic Properties` inside of the node configuration.

For the `ServiceLabel` node, the `ServiceLabelIndex` must be defined. `0` is "dot numbers" so the buttons will be called "one dot", "two dots", "three dots", etc. `1` is normal numbers so they will be called "Button 1", "Button 2", "Button 3", etc. This example will explain using numbered buttons.

Characteristic properties for `ServiceLabel` service:
```
{
    "ServiceLabelNamespace":
    {
        "minValue":1,
        "maxValue":1
    }
}
```

The buttons are configured the same as the previous example with some added information in the Characteristic Properties (example for button 2):
```
{
    "ServiceLabelIndex":
    {
        "minValue":2,
        "maxValue":2
    }
}
```

The `ServiceLabelIndex` is required so all buttons don't appear as "Button 1".

In the Home app, my example looks like this:

<img width="428" alt="Screen Shot 2019-06-29 at 11 21 23 AM" src="https://user-images.githubusercontent.com/38265886/60386830-0866bf00-9a60-11e9-9f82-576a2e56e640.png">

Node-RED flow looks like:

<img width="506" alt="Screen Shot 2019-06-29 at 11 21 55 AM" src="https://user-images.githubusercontent.com/38265886/60386832-1d435280-9a60-11e9-8e29-643c655b7e5f.png">

Copyable Node-RED flow:
```
[{"id":"cb200db5.a6b7d","type":"homekit-service","z":"821a2c87.afa08","isParent":true,"bridge":"fc1c5b0d.cd50f8","parentService":"","name":"Multi Button","serviceName":"ServiceLabel","topic":"","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ServiceLabelNamespace\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    }\n}","x":490,"y":660,"wires":[[]]},{"id":"7613def3.7d80d","type":"homekit-service","z":"821a2c87.afa08","isParent":false,"bridge":"","parentService":"cb200db5.a6b7d","name":"Button 1","serviceName":"StatelessProgrammableSwitch","topic":"","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ServiceLabelIndex\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    }\n}","x":480,"y":800,"wires":[[]]},{"id":"2b9112bc.f268ae","type":"homekit-service","z":"821a2c87.afa08","isParent":false,"bridge":"","parentService":"cb200db5.a6b7d","name":"Button 2","serviceName":"StatelessProgrammableSwitch","topic":"","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ServiceLabelIndex\":\n    {\n        \"minValue\":2,\n        \"maxValue\":2\n    }\n}","x":480,"y":860,"wires":[[]]},{"id":"e471bc3c.1151e","type":"homekit-service","z":"821a2c87.afa08","isParent":false,"bridge":"","parentService":"cb200db5.a6b7d","name":"Button 3","serviceName":"StatelessProgrammableSwitch","topic":"","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ServiceLabelIndex\":\n    {\n        \"minValue\":3,\n        \"maxValue\":3\n    }\n}","x":480,"y":920,"wires":[[]]},{"id":"64408457.fc1604","type":"inject","z":"821a2c87.afa08","name":"0","topic":"","payload":"{\"ProgrammableSwitchEvent\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":700,"wires":[["7613def3.7d80d"]]},{"id":"2eee0f62.a2f88","type":"inject","z":"821a2c87.afa08","name":"1","topic":"","payload":"{\"ProgrammableSwitchEvent\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":740,"wires":[["7613def3.7d80d"]]},{"id":"22d5965.1f5156a","type":"inject","z":"821a2c87.afa08","name":"2","topic":"","payload":"{\"ProgrammableSwitchEvent\":2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":780,"wires":[["7613def3.7d80d"]]},{"id":"2348cbc0.32e3c4","type":"inject","z":"821a2c87.afa08","name":"0","topic":"","payload":"{\"ProgrammableSwitchEvent\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":820,"wires":[["2b9112bc.f268ae"]]},{"id":"adde99d3.2a0838","type":"inject","z":"821a2c87.afa08","name":"1","topic":"","payload":"{\"ProgrammableSwitchEvent\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":860,"wires":[["2b9112bc.f268ae"]]},{"id":"ea7db176.764068","type":"inject","z":"821a2c87.afa08","name":"2","topic":"","payload":"{\"ProgrammableSwitchEvent\":2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":900,"wires":[["2b9112bc.f268ae"]]},{"id":"2cc3fa36.2adf8e","type":"inject","z":"821a2c87.afa08","name":"0","topic":"","payload":"{\"ProgrammableSwitchEvent\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":940,"wires":[["e471bc3c.1151e"]]},{"id":"feb803d2.f1e728","type":"inject","z":"821a2c87.afa08","name":"1","topic":"","payload":"{\"ProgrammableSwitchEvent\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":980,"wires":[["e471bc3c.1151e"]]},{"id":"ecad23a6.12434","type":"inject","z":"821a2c87.afa08","name":"2","topic":"","payload":"{\"ProgrammableSwitchEvent\":2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":1020,"wires":[["e471bc3c.1151e"]]},{"id":"fc1c5b0d.cd50f8","type":"homekit-bridge","z":"","bridgeName":"Irrigation","pinCode":"123-45-321","port":"","allowInsecureRequest":false,"manufacturer":"Garage","model":"Pi HAT","serialNo":"3Aplus","customMdnsConfig":false,"mdnsMulticast":true,"mdnsInterface":"","mdnsPort":"","mdnsIp":"","mdnsTtl":"","mdnsLoopback":true,"mdnsReuseAddr":true}]
```

**Note**: The number of press actions for each button can be limited by adding to the Characteristic Properties for `"ProgrammableSwitchEvent": {"validValues": [0,1,2]}}` - taking away 0, 1, or 2 to disable single, double, or long press respectively.

This example would only have double press and long press actions:
```
"ProgrammableSwitchEvent":
{
    "validValues": [1,2]
}
```