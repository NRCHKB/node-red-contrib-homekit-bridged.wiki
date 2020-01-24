# Switch Service
Switch allow for implementing on/off logic to your devices.

## Properties

| Characteristic | Optional/Required | Accepted Values |
| --- | --- | --- |
| On | Required | `{"On":true}` / `{"On":false}` |

## Examples

These examples are meant to be copied into your Node-RED system and adapted to your setup.

### Simple on/off Switch

This is an example of a switch item. The input nodes are "On" and "Off". The debug node will return values when the switch is turned on or off via the Home app on an Apple device.

Home.app            |  node-red | YouTube
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://user-images.githubusercontent.com/2881159/73109648-07b5de80-3f04-11ea-9a74-5ec4af995b66.png" width="300" alt="Example Switch in Home.app"/>  |  ![Example Switch in node-red](https://user-images.githubusercontent.com/2881159/73109622-f240b480-3f03-11ea-94bc-066bf9715074.png) | [![Example Switch on YouTube](https://img.youtube.com/vi/kPuFKZWweCk/0.jpg)](https://www.youtube.com/watch?v=kPuFKZWweCk)

#### Copyable Node-RED flow:
<details>
<summary>Click to expand!</summary>
<p>

```javascript
[
    {
        "id": "b5ddb14d.9b1b7",
        "type": "homekit-service",
        "z": "6b32db20.0e96ec",
        "isParent": true,
        "bridge": "8beb463a.38b428",
        "parentService": "",
        "name": "Example Switch",
        "serviceName": "Switch",
        "topic": "",
        "filter": false,
        "manufacturer": "Default Manufacturer",
        "model": "Default Model",
        "serialNo": "Default Serial Number",
        "cameraConfigVideoProcessor": "",
        "cameraConfigSource": "",
        "cameraConfigStillImageSource": "",
        "cameraConfigMaxStreams": "",
        "cameraConfigMaxWidth": "",
        "cameraConfigMaxHeight": "",
        "cameraConfigMaxFPS": "",
        "cameraConfigMaxBitrate": "",
        "cameraConfigVideoCodec": "",
        "cameraConfigAudioCodec": "",
        "cameraConfigAudio": false,
        "cameraConfigPacketSize": "",
        "cameraConfigVerticalFlip": false,
        "cameraConfigHorizontalFlip": false,
        "cameraConfigMapVideo": "",
        "cameraConfigMapAudio": "",
        "cameraConfigVideoFilter": "",
        "cameraConfigAdditionalCommandLine": "",
        "cameraConfigDebug": false,
        "cameraConfigInterfaceName": "",
        "characteristicProperties": "{}",
        "x": 500,
        "y": 260,
        "wires": [
            [
                "e7ac2cf8.b0bea"
            ],
            []
        ]
    },
    {
        "id": "f4fcc0e4.99cf2",
        "type": "inject",
        "z": "6b32db20.0e96ec",
        "name": "On",
        "topic": "",
        "payload": "{\"On\":true}",
        "payloadType": "json",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 270,
        "y": 240,
        "wires": [
            [
                "b5ddb14d.9b1b7"
            ]
        ]
    },
    {
        "id": "e7ac2cf8.b0bea",
        "type": "debug",
        "z": "6b32db20.0e96ec",
        "name": "HomeKit Out",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "payload",
        "x": 690,
        "y": 260,
        "wires": []
    },
    {
        "id": "ff217df3.ebaed8",
        "type": "inject",
        "z": "6b32db20.0e96ec",
        "name": "Off",
        "topic": "",
        "payload": "{\"On\":false}",
        "payloadType": "json",
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "x": 270,
        "y": 280,
        "wires": [
            [
                "b5ddb14d.9b1b7"
            ]
        ]
    },
    {
        "id": "8beb463a.38b428",
        "type": "homekit-bridge",
        "z": "",
        "bridgeName": "Example Bridge",
        "pinCode": "111-11-111",
        "port": "",
        "allowInsecureRequest": false,
        "manufacturer": "Default Manufacturer",
        "model": "Default Model",
        "serialNo": "Default Serial Number"
    }
]
```

</p>
</details>