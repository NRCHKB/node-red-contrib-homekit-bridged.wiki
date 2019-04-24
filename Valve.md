## Properties

### Available Properties
Valve item has 2 required properties: `Active` and `InUse`. `Active` determines whether it is meant to be on and `InUse` determines whether it is currently flowing water.

| Characteristic | Optional/Required | Characteristic Properties (to enable property) |
| --- | --- | --- |
| Active | Required |  |
| InUse | Required |  |
| SetDuration | Optional | `{"SetDuration":{"minValue":300, "maxValue":1200}` |
| RemainingDuration | Optional | Incoming property only |
| ValveType | Optional | `{"ValveType":{"minValue":1,"maxValue":1}` sets as "sprinkler" |

**SetDuration** will control and be set by this in the Home app:

![Screen Shot 2019-04-24 at 6 35 08 AM](https://user-images.githubusercontent.com/38265886/56656498-4a881480-665b-11e9-8abe-32806c120934.png)

**RemainingDuration** will control and be set by this in the Home app:

![Screen Shot 2019-04-24 at 6 35 53 AM](https://user-images.githubusercontent.com/38265886/56656509-4fe55f00-665b-11e9-9eb7-2a3667ea70e8.png)

### Details

| Characteristic | Format | Accepted Values | Notes |
| --- | :---: | :---: | --- |
| Active | int | 0, 1 | `{"Active":0}` / `{"Active":1}` |
| InUse | int | 0, 1 | `{"InUse":0}` / `{"InUse":1}` |
| SetDuration | int | 0 - (unknown) | Seconds, step value = 1 |
| RemainingDuration | int | 0 - (unknown) | Seconds, step value = 1 |
| ValveType | int | 0 - (unknown) | Known values: 0=generic valve, 1=sprinkler; step value=1 |

### Possible Combinations
The combination of `Active` and `InUse` characteristics will determine what the Home app shows for the valve item. Here is a table showing all combinations:

| Active | InUse | Home app Shows |
| --- | --- | --- |
| `{"Active":0}` | `{"InUse":0}` | Off |
| `{"Active":0}` | `{"InUse":1}` | Stopping |
| `{"Active":1}` | `{"InUse":0}` | Idle |
| `{"Active":1}` | `{"InUse":1}` | Running |

## Examples

These examples are meant to be copied into your Node-RED system and adapted to your setup.

### 4 Zone Sprinkler connected to OpenSprinkler

This is a fully functional sprinkler system with 4 zones which is connected to [OpenSprinkler](https://opensprinkler.com) running on the same Raspberry Pi as Node-RED. The example is set up so that each of 4 zones can be turned on independently. If any zone is running, the "whole yard" zone will also show that it is running. When turning on a zone, a default is set for 10 minutes (600 seconds). This can be changed with the `Default Time` inject node.

Functions:
- "Hey Siri, turn on Front Yard for 15 minutes" will water the front yard for 15 minutes
- Turning on "Whole Yard" will run OpenSprinkler program number 1
- "Whole Yard" remaining duration is a sum of each queued zone
- Does not interfere with normal operation of OpenSprinkler, only shows status and allows control from HomeKit

<img width="1325" alt="Screen Shot 2019-04-22 at 6 50 11 PM" src="https://user-images.githubusercontent.com/38265886/56540833-77d7a400-652f-11e9-9c6f-54a3e247cea3.png">

#### Characteristic Properties

These properties define the sprinkler to show as a "sprinkler" in HomeKit (rather than a generic faucet) and define that the zone show with a "SetDuration" option (so the duration may be set from HomeKit).

```json
{
    "ValveType":
    {
        "minValue":1,
        "maxValue":1
    },
    "SetDuration":
    {
        "minValue":300,
        "maxValue":1800
    }
}
```


Copyable Node-RED flow:
```
[{"id":"c5bf6240.4c7f78","type":"function","z":"d58d7d15.df3be8","name":"Sprinkler -> HK","func":"var out = {}\nfor (i = 0; i < 4; i++) {\n    out[i] = {\n        \"payload\": {\n            \"Active\":Math.min(1,msg.payload.settings.ps[i][0]),\n            \"InUse\":msg.payload.status.sn[i],\n            \"RemainingDuration\":msg.payload.settings.ps[i][1]\n        }\n    }\n}\nout[4] = {\n    \"payload\": {\n        \"Active\":Math.max(\n            out[0].payload.Active,\n            out[1].payload.Active,\n            out[2].payload.Active,\n            out[3].payload.Active\n            ),\n        \"InUse\":Math.max(\n            out[0].payload.InUse,\n            out[1].payload.InUse,\n            out[2].payload.InUse,\n            out[3].payload.InUse\n            ),\n        \"RemainingDuration\":(\n            out[0].payload.RemainingDuration +\n            out[1].payload.RemainingDuration +\n            out[2].payload.RemainingDuration +\n            out[3].payload.RemainingDuration\n            )\n    }\n}\nreturn [out[0],out[1],out[2],out[3],out[4]]\n","outputs":5,"noerr":0,"x":500,"y":460,"wires":[["98b18608.c4e1d"],["94f2b4d.0161548"],["4189875.f0bf5f8"],["9753b71e.6ec2c8"],["393d1646.03ae62"]]},{"id":"972fe2e4.b830e8","type":"http request","z":"d58d7d15.df3be8","name":"GET all","method":"GET","ret":"obj","paytoqs":false,"url":"http://localhost:8080/ja","tls":"","proxy":"","authType":"basic","x":340,"y":460,"wires":[["c5bf6240.4c7f78"]]},{"id":"98b18608.c4e1d","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":340,"wires":[["9f1112f8.bcec38"]]},{"id":"94f2b4d.0161548","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":400,"wires":[["b4c04a5a.94dc6"]]},{"id":"4189875.f0bf5f8","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":460,"wires":[["4a61c969.7498e"]]},{"id":"9753b71e.6ec2c8","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":520,"wires":[["41a98348.87c93c"]]},{"id":"393d1646.03ae62","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":580,"wires":[["af1afae5.f437f8"]]},{"id":"c61a0975.d8116","type":"inject","z":"d58d7d15.df3be8","name":"Cron","topic":"","payload":"","payloadType":"date","repeat":"2","crontab":"","once":false,"onceDelay":0.1,"x":190,"y":460,"wires":[["972fe2e4.b830e8"]]},{"id":"9f1112f8.bcec38","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Butterfly Garden","serviceName":"Valve","topic":"0","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":940,"y":340,"wires":[["3f49c0d.c9f03c"]]},{"id":"b4c04a5a.94dc6","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Driveway","serviceName":"Valve","topic":"1","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":920,"y":400,"wires":[["3f49c0d.c9f03c"]]},{"id":"4a61c969.7498e","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Front Yard","serviceName":"Valve","topic":"2","filter":false,"manufacturer":"Rainbird 500","model":"Default Model","serialNo":"Zone 3","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":930,"y":460,"wires":[["3f49c0d.c9f03c"]]},{"id":"41a98348.87c93c","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Back Yard","serviceName":"Valve","topic":"3","filter":false,"manufacturer":"RainBird 500","model":"Default Model","serialNo":"Zone 4","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":930,"y":520,"wires":[["3f49c0d.c9f03c"]]},{"id":"af1afae5.f437f8","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Whole Yard","serviceName":"Valve","topic":"4","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    }\n}","x":930,"y":580,"wires":[["3f49c0d.c9f03c"]]},{"id":"3f49c0d.c9f03c","type":"function","z":"d58d7d15.df3be8","name":"HK -> OS","func":"const Zone = parseInt(msg.topic) // Zone = zone number - 1\n\nvar duration = flow.get(\"duration\")||{\n    0:300,\n    1:300,\n    2:300,\n    3:300\n}\n\nif (msg.payload.SetDuration) {\n    duration[Zone]=msg.payload.SetDuration\n}\n\nflow.set(\"duration\",duration)\n\nvar OutMsg={}\nif (msg.hap !== undefined && msg.hap.context!== undefined && msg.payload.Active !== undefined){\n    if (Zone !== 4){\n        OutMsg.url = \"http://localhost:8080/cm?sid=\"+Zone+\"&en=\"+msg.payload.Active+\"&t=\"+duration[Zone]\n    } else if (Zone == 4){\n        if (msg.payload.Active == 1){\n            OutMsg.url = \"http://localhost:8080/mp?pid=0&uwt=1\"\n        } else if (msg.payload.Active === 0){\n            OutMsg.url = \"http://localhost:8080/cv?rsn=1\"\n        }\n    }\n    return OutMsg\n}\n","outputs":1,"noerr":0,"x":1160,"y":460,"wires":[["73635ba2.3827c4"]]},{"id":"746fa9fe.5a7c5","type":"inject","z":"d58d7d15.df3be8","name":"Default Time","topic":"","payload":"{\"SetDuration\":600}","payloadType":"json","repeat":"21600","crontab":"","once":true,"onceDelay":"10","x":720,"y":300,"wires":[["9f1112f8.bcec38","b4c04a5a.94dc6","4a61c969.7498e","41a98348.87c93c"]]},{"id":"73635ba2.3827c4","type":"http request","z":"d58d7d15.df3be8","name":"HTTP command","method":"GET","ret":"obj","paytoqs":false,"url":"","tls":"","proxy":"","authType":"basic","x":1340,"y":460,"wires":[[]]},{"id":"6a8d3ef1.88061","type":"homekit-bridge","z":"","bridgeName":"Garage","pinCode":"111-11-111","port":"","allowInsecureRequest":false,"manufacturer":"Garrett","model":"Pi HAT","serialNo":"3","customMdnsConfig":false,"mdnsMulticast":true,"mdnsInterface":"","mdnsPort":"","mdnsIp":"","mdnsTtl":"","mdnsLoopback":true,"mdnsReuseAddr":true}]
```