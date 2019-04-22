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
[{"id":"98b18608.c4e1d","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":340,"wires":[["9f1112f8.bcec38"]]},{"id":"c5bf6240.4c7f78","type":"function","z":"d58d7d15.df3be8","name":"OpenSprinkler -> HK","func":"var z1 = {}\nvar z2 = {}\nvar z3 = {}\nvar z4 = {}\nvar group = {}\nvar programSum = 0\nvar z1Time = msg.payload.settings.ps[0][1]\nvar z2Time = msg.payload.settings.ps[1][1]\nvar z3Time = msg.payload.settings.ps[2][1]\nvar z4Time = msg.payload.settings.ps[3][1]\nvar TotalTime = z1Time+z2Time+z3Time+z4Time\nvar z1state = msg.payload.status.sn[0]\nvar z2state = msg.payload.status.sn[1]\nvar z3state = msg.payload.status.sn[2]\nvar z4state = msg.payload.status.sn[3]\nif (msg.payload.settings.ps[0][0] > 0) programSum++\nif (msg.payload.settings.ps[1][0] > 0) programSum++\nif (msg.payload.settings.ps[2][0] > 0) programSum++\nif (msg.payload.settings.ps[3][0] > 0) programSum++\n\nz1.payload = {\n    \"Active\":z1state,\n    \"InUse\":z1state,\n    \"RemainingDuration\":z1Time\n}\nz2.payload = {\n    \"Active\":z2state,\n    \"InUse\":z2state,\n    \"RemainingDuration\":z2Time\n}\nz3.payload = {\n    \"Active\":z3state,\n    \"InUse\":z3state,\n    \"RemainingDuration\":z3Time\n}\nz4.payload = {\n    \"Active\":z4state,\n    \"InUse\":z4state,\n    \"RemainingDuration\":z4Time\n}\nif (programSum > 0) {\n    group.payload = {\n        \"Active\":1,\n        \"InUse\":1,\n        \"RemainingDuration\":TotalTime\n    }\n} else group.payload = {\n        \"Active\":0,\n        \"InUse\":0\n}\nreturn [z1,z2,z3,z4,group]\n","outputs":5,"noerr":0,"x":520,"y":460,"wires":[["98b18608.c4e1d"],["94f2b4d.0161548"],["4189875.f0bf5f8"],["9753b71e.6ec2c8"],["393d1646.03ae62"]]},{"id":"9f1112f8.bcec38","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Butterfly Garden","serviceName":"Valve","topic":"0","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":940,"y":340,"wires":[["3f49c0d.c9f03c"]]},{"id":"94f2b4d.0161548","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":400,"wires":[["b4c04a5a.94dc6"]]},{"id":"4189875.f0bf5f8","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":460,"wires":[["4a61c969.7498e"]]},{"id":"9753b71e.6ec2c8","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":520,"wires":[["41a98348.87c93c"]]},{"id":"393d1646.03ae62","type":"rbe","z":"d58d7d15.df3be8","name":"","func":"rbe","gap":"","start":"","inout":"out","property":"payload","x":750,"y":580,"wires":[["af1afae5.f437f8"]]},{"id":"972fe2e4.b830e8","type":"http request","z":"d58d7d15.df3be8","name":"GET all","method":"GET","ret":"obj","paytoqs":false,"url":"http://localhost:8080/ja","tls":"","proxy":"","authType":"basic","x":340,"y":460,"wires":[["c5bf6240.4c7f78"]]},{"id":"3f49c0d.c9f03c","type":"function","z":"d58d7d15.df3be8","name":"HK -> OS","func":"const Zone = parseInt(msg.topic) // Zone = zone number - 1\n\nvar z1time = context.get('z1time')||300\nvar z2time = context.get('z2time')||300\nvar z3time = context.get('z3time')||300\nvar z4time = context.get('z4time')||300\nvar duration = [z1time,z2time,z3time,z4time]\nvar OutMsg={}\n\nif (msg.payload.SetDuration) {\n    duration[Zone]=msg.payload.SetDuration\n}\n\ncontext.set(['z1time','z2time','z3time','z4time'],duration)\n\nif (msg.hap !== undefined){\n    if(msg.hap.context !== undefined){\n        if(msg.payload.Active !== undefined){\n            if (Zone !== 4){\n                OutMsg.url = \"http://localhost:8080/cm?sid=\"+Zone+\"&en=\"+msg.payload.Active+\"&t=\"+duration[Zone]\n            }\n            if (Zone == 4){\n                if (msg.payload.Active == 1){\n                    OutMsg.url = \"http://localhost:8080/mp?pid=0&uwt=1\";\n                }\n                if (msg.payload.Active === 0){\n                    OutMsg.url = \"http://localhost:8080/cv?rsn=1\";\n                }\n            }\n            return OutMsg\n        }\n    }\n}\n","outputs":1,"noerr":0,"x":1160,"y":460,"wires":[["73635ba2.3827c4"]]},{"id":"746fa9fe.5a7c5","type":"inject","z":"d58d7d15.df3be8","name":"Default Time","topic":"","payload":"{\"SetDuration\":600}","payloadType":"json","repeat":"86400","crontab":"","once":true,"onceDelay":"10","x":720,"y":300,"wires":[["9f1112f8.bcec38","b4c04a5a.94dc6","4a61c969.7498e","41a98348.87c93c"]]},{"id":"b4c04a5a.94dc6","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Driveway","serviceName":"Valve","topic":"1","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":920,"y":400,"wires":[["3f49c0d.c9f03c"]]},{"id":"4a61c969.7498e","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Back Yard","serviceName":"Valve","topic":"2","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":930,"y":460,"wires":[["3f49c0d.c9f03c"]]},{"id":"41a98348.87c93c","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Front Yard","serviceName":"Valve","topic":"3","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    },\n    \"SetDuration\":\n    {\n        \"minValue\":300,\n        \"maxValue\":1800\n    }\n}","x":930,"y":520,"wires":[["3f49c0d.c9f03c"]]},{"id":"af1afae5.f437f8","type":"homekit-service","z":"d58d7d15.df3be8","isParent":true,"bridge":"6a8d3ef1.88061","parentService":"","name":"Whole Yard","serviceName":"Valve","topic":"4","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{\n    \"ValveType\":\n    {\n        \"minValue\":1,\n        \"maxValue\":1\n    }\n}","x":930,"y":580,"wires":[["3f49c0d.c9f03c"]]},{"id":"c61a0975.d8116","type":"inject","z":"d58d7d15.df3be8","name":"Cron","topic":"","payload":"","payloadType":"date","repeat":"2","crontab":"","once":false,"onceDelay":0.1,"x":210,"y":460,"wires":[["972fe2e4.b830e8"]]},{"id":"73635ba2.3827c4","type":"http request","z":"d58d7d15.df3be8","name":"HTTP command","method":"GET","ret":"obj","paytoqs":false,"url":"","tls":"","proxy":"","authType":"basic","x":1340,"y":460,"wires":[[]]},{"id":"6a8d3ef1.88061","type":"homekit-bridge","z":"","bridgeName":"Garage","pinCode":"111-11-111","port":"","allowInsecureRequest":false,"manufacturer":"Garrett","model":"Pi HAT","serialNo":"3","customMdnsConfig":false,"mdnsMulticast":true,"mdnsInterface":"","mdnsPort":"","mdnsIp":"","mdnsTtl":"","mdnsLoopback":true,"mdnsReuseAddr":true}]
```