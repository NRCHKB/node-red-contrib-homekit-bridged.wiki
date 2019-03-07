## Characteristics

| Characteristic | Optional/<br>Required | Accepted<br>Values | Description |
| --- | --- | --- | --- |
| Active | Required | `{"On":true}` or `{"On":false}` | Whether the user wants the air purifier "on" or "off" |
| CurrentAirPurifierState | Required | `{"On":true}` or `{"On":false}` | Whether the air purifier is actually "on" "off" or "idle" |
| TargetAirPurifierState | Required | `{"TargetAirPurifierState":0}`<br> `{"TargetAirPurifierState":1}` | Whether the air purifier is manual or automatic mode (manual=0, automatic=1) |
| LockPhysicalControls | Optional | | * unknown * |
| SwingMode | Optional | 0, 1 | Swing disabled=0, swing enabled=1 |
| RotationSpeed | Optional | 0 - 100  | Percentage of total speed, step value = 1  |

### Possible combinations

The display in the Home app on iOS/MacOS depends on the pair of values sent to the Characteristics `Active` and `CurrentAirPurifierState`. This table shows each of the 6 possible combinations of these two properties along with what the Home app display will show. In order to have the Home app display properly, it is important to send the correct pair of values to the HomeKit service node.

The node will output `{"Active":1}` or `{"Active":0}` when the user switches the purifier on and off. The node will output `{"TargetAirPurifierState":0}` or `{"TargetAirPurifierState":1}` when the user changes between Manual and Automatic operation in the Home app. The  `TargetAirPurifierState` property can also be passed into the HomeKit node to dictate when the purifier is in manual or automatic operation mode.

| Active | CurrentAirPurifierState | Home app Shows |
| --- | --- | --- |
| `{"Active":0}` | `{"CurrentAirPurifierState":0}` | Off |
| `{"Active":0}` | `{"CurrentAirPurifierState":1}` | Turning Off |
| `{"Active":0}` | `{"CurrentAirPurifierState":2}` | Turning Off |
||||
| `{"Active":1}` | `{"CurrentAirPurifierState":0}` | Turning On |
| `{"Active":1}` | `{"CurrentAirPurifierState":1}` | Idle |
| `{"Active":1}` | `{"CurrentAirPurifierState":2}` | On |

## Examples

These examples are meant to be copied into your Node-RED system and adapted to your setup.

### Simple on/off Switch

This is an example of a simple air purifier item. There are 3 sets of input nodes.

**Auto/Manual mode** will determine whether the Home app displays that the purifier is in automatic or manual mode. This is set by sending a value of 0 or 1 to `TargetAirPurifierState`.

**Set target state** will dictate whether the user wants the purifier to be on or off. This is set by sending a value of 0 or 1 to `Active`.

**Set actual state off/idle/on** this will dictate whether the air purifier is actually off, idle, or on. This is set by sending a value of 0, 1, or 2 to `CurrentAirPurifierState`.

See the table above for a matrix explaining all 6 combinations and what will appear in the Home app.

<img width="594" alt="screen shot 2019-03-06 at 3 56 33 pm" src="https://user-images.githubusercontent.com/38265886/53916694-6d695580-4028-11e9-92d0-09ef7542116e.png">

Copyable Node-RED flow:
```
[{"id":"23658c6b.4bf7fc","type":"debug","z":"3e0d11cf.29e996","name":"Output","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":570,"y":220,"wires":[]},{"id":"48715e2b.edde4","type":"inject","z":"3e0d11cf.29e996","name":"Target state: on","topic":"","payload":"{\"Active\":true}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":180,"y":280,"wires":[["b76a15e.cbd98e8"]]},{"id":"6c58b865.cbe098","type":"inject","z":"3e0d11cf.29e996","name":"Target state: off","topic":"","payload":"{\"Active\":false}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":180,"y":320,"wires":[["b76a15e.cbd98e8"]]},{"id":"c80db304.c4e","type":"inject","z":"3e0d11cf.29e996","name":"Auto mode","topic":"","payload":"{\"TargetAirPurifierState\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":440,"y":100,"wires":[["b76a15e.cbd98e8"]]},{"id":"2188d196.d711e6","type":"inject","z":"3e0d11cf.29e996","name":"Current State: ON","topic":"","payload":"{\"CurrentAirPurifierState\":2}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":410,"y":500,"wires":[["b76a15e.cbd98e8"]]},{"id":"b76a15e.cbd98e8","type":"homekit-service","z":"3e0d11cf.29e996","bridge":"f0825aeb.9064a8","name":"Pure 2","serviceName":"AirPurifier","topic":"","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{}","x":430,"y":220,"wires":[["23658c6b.4bf7fc"]]},{"id":"5c80309d.22e278","type":"inject","z":"3e0d11cf.29e996","name":"Manual Mode","topic":"","payload":"{\"TargetAirPurifierState\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":430,"y":140,"wires":[["b76a15e.cbd98e8"]]},{"id":"44a8a93d.b0b51","type":"inject","z":"3e0d11cf.29e996","name":"Current State: OFF","topic":"","payload":"{\"CurrentAirPurifierState\":0}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":410,"y":420,"wires":[["b76a15e.cbd98e8"]]},{"id":"e090d2b0.110df8","type":"inject","z":"3e0d11cf.29e996","name":"Current State: IDLE","topic":"","payload":"{\"CurrentAirPurifierState\":1}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":410,"y":460,"wires":[["b76a15e.cbd98e8"]]},{"id":"633c58dd.2f2dc8","type":"comment","z":"3e0d11cf.29e996","name":"Auto/Manual mode","info":"","x":250,"y":100,"wires":[]},{"id":"9a55b755.665a2","type":"comment","z":"3e0d11cf.29e996","name":"Set target state","info":"","x":160,"y":240,"wires":[]},{"id":"6d243594.778f14","type":"comment","z":"3e0d11cf.29e996","name":"Set actual state off/idle/on","info":"","x":410,"y":380,"wires":[]},{"id":"f0825aeb.9064a8","type":"homekit-bridge","z":"","bridgeName":"Dev","pinCode":"111-11-111","port":"","allowInsecureRequest":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number"}]
```