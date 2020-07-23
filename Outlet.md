## Characteristics

| Characteristic | Optional/<br>Required | Accepted<br>Values | Description |
| --- | --- | --- | --- |
|On|Required|`true`, `false`|Active status. Default: `false`|
|OutletInUse|Required|`true`, `false`|In use status. Default: `false`|

## Using an outlet as an Internet Down detector and reset your modem automatically when internet access is lost.

For this use case, I have an outlet module ( in my case a WION Outlet ) that has my router plugged in to it and flashed with TASMOTA.

In TASMOTA I have this config

```
PowerOnState 1
SetOption55 1
WifiConfig 4
rule1 on wifi#disconnected do backlog power 0;delay 150;power 1; delay 1800 endon
rule2 on system#boot do ruletimer1 600 endon on Rules#Timer=1 do backlog power 1; ruletimer1 600 endon
rule3 on Mqtt#Disconnected do MqttHost 0 endon
rule1 1
rule2 1
rule3 1
```

rule1 : upon disconnect, switch router off, wait 15 seconds (think it's enough for 'cold boot'), power router on, and wait 180 seconds for router to boot (if no waiting - sonoff will reboot router in loop, because router cannot start WIFI immediately upon powering on).

rule 2: just power router ON every 10 minutes. That's in case someone (or you) incidentally switch off router remotely - you cannot issue the command for powering it on back. So even if you powered off your router, it will be back ON for less than 10 minutes.. YOU CAN OBEY THIS RULE - router will be powered ON back due to rule1 in case you power it off.

rule 3: If Mqtt is disconnected, reset and use mDNS to discover MQTT host again.

SetOption55 1 - Enable mDNS

Wificonfig 5 - that issued command to don't try to access other AP, but just wait and connect to AP in interest... Otherwise Sonoff can connect to other AP and thinkink WIFI is OK even if router is not working...

And my node-red / HomeKit-bridged flow to monitor the internet connect and restart as needed.  Besides the HomeKit-bridged node, it also uses the `ping` node.

```
[{"id":"c79871eb.d84de","type":"mqtt in","z":"ede2ad6b.eb9378","name":"Internet Down","topic":"+/sonoff-1790/#","qos":"0","datatype":"auto","broker":"c393578c.2b768","x":170,"y":140,"wires":[["953d18a4.5bc418","deb82fb7.a69fe8"]]},{"id":"46de49ce.60d47","type":"mqtt out","z":"ede2ad6b.eb9378","name":"Internet Down","topic":"","qos":"0","retain":"","broker":"c393578c.2b768","x":900,"y":360,"wires":[]},{"id":"83884009.090bb","type":"function","z":"ede2ad6b.eb9378","name":"HB to Tasmota","func":"var result;\nfor (var characteristic in msg.payload) {\n  console.log(\"characteristic\", characteristic, msg.payload[characteristic]);\n  switch (characteristic.toLowerCase()) {\n    case \"rotationspeed\":\n    case \"brightness\":\n      result = msg.payload[characteristic];\n      msg.topic = msg.topic + \"DIMMER\";\n      break;\n    case \"on\":\n      // msg.payload = ( msg.payload.On ? \"ON\" : \"OFF\" );\n      result = (msg.payload.On ? \"ON\" : \"OFF\");\n      msg.topic = msg.topic + \"POWER\";\n      break;\n    default:\n      console.log(\"Unhandled characteristic\", characteristic);\n  }\n}\nmsg.payload = result;\nreturn msg;","outputs":1,"noerr":0,"x":680,"y":360,"wires":[["832ec5b1.00e808","46de49ce.60d47"]]},{"id":"7db0debf.f2fb7","type":"debug","z":"ede2ad6b.eb9378","name":"Output","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","targetType":"msg","x":650,"y":420,"wires":[]},{"id":"ee9cfb70.deba28","type":"debug","z":"ede2ad6b.eb9378","name":"HomeKit","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","targetType":"msg","x":820,"y":80,"wires":[]},{"id":"832ec5b1.00e808","type":"debug","z":"ede2ad6b.eb9378","name":"sonoff","active":true,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","targetType":"msg","x":870,"y":420,"wires":[]},{"id":"3f69fc81.0676f4","type":"inject","z":"ede2ad6b.eb9378","name":"status","topic":"cmnd/sonoff-1790/status","payload":"11","payloadType":"num","repeat":"","crontab":"","once":true,"onceDelay":"1","x":670,"y":300,"wires":[["46de49ce.60d47","af294b9b.f32508"]]},{"id":"953d18a4.5bc418","type":"debug","z":"ede2ad6b.eb9378","name":"Status","active":false,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","targetType":"msg","x":350,"y":80,"wires":[]},{"id":"1559fab9.d256ed","type":"function","z":"ede2ad6b.eb9378","name":"sonoffToHomeKit","func":"var result = {};\nvar input = JSON.parse(msg.payload);\nif (input.StatusSTS) {\n  input = input.StatusSTS;\n}\nfor (var characteristic in input) {\n  // console.log(\"characteristic\", characteristic, msg.payload[characteristic]);\n  switch (characteristic.toLowerCase()) {\n    case \"dimmer\":\n      result[\"RotationSpeed\"] = input[characteristic];\n      break;\n    case \"power\":\n      // ( msg.payload === \"ON\" ? { \"On\": 1 } : { \"On\": 0 } );\n      result[\"On\"] = (input[characteristic] === \"ON\" ? 1 : 0);\n      break;\n    default:\n      // console.log(\"Unhandled characteristic\", characteristic);\n  }\n}\nmsg.payload = result;\nreturn msg;","outputs":1,"noerr":0,"x":590,"y":140,"wires":[["ee9cfb70.deba28","d1f07fee.a25fd","11062fb4.155738"]]},{"id":"deb82fb7.a69fe8","type":"switch","z":"ede2ad6b.eb9378","name":"Topic Router","property":"topic","propertyType":"msg","rules":[{"t":"regex","v":"(stat|tele)\\/.*\\/(RESULT|STATE|STATUS11)","vt":"str","case":true}],"checkall":"false","repair":false,"outputs":1,"x":370,"y":140,"wires":[["84c486c3.efc848","1559fab9.d256ed","af294b9b.f32508"]]},{"id":"84c486c3.efc848","type":"debug","z":"ede2ad6b.eb9378","name":"Match","active":false,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","targetType":"msg","x":570,"y":80,"wires":[]},{"id":"d1f07fee.a25fd","type":"homekit-service","z":"ede2ad6b.eb9378","isParent":true,"bridge":"cc234500.cbcc3","parentService":"","name":"Internet Down","serviceName":"Outlet","topic":"cmnd/sonoff-1790/","filter":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"","x":460,"y":360,"wires":[["83884009.090bb","7db0debf.f2fb7"]]},{"id":"af294b9b.f32508","type":"trigger","z":"ede2ad6b.eb9378","op1":"","op2":"0","op1type":"nul","op2type":"json","duration":"11","extend":true,"units":"min","reset":"","bytopic":"all","name":"","x":390,"y":240,"wires":[["2ed09cea.9ed98c"]]},{"id":"2ed09cea.9ed98c","type":"function","z":"ede2ad6b.eb9378","name":"No Response","func":"msg.payload = {On: 'NO_RESPONSE'};\nreturn msg;","outputs":1,"noerr":0,"x":580,"y":240,"wires":[["d1f07fee.a25fd","ee9cfb70.deba28","af294b9b.f32508"]]},{"id":"423a92e6.9a92cc","type":"ping","z":"ede2ad6b.eb9378","name":"Google","host":"8.8.8.8","timer":"20","x":130,"y":540,"wires":[["d58deeed.2f22f"]]},{"id":"d58deeed.2f22f","type":"function","z":"ede2ad6b.eb9378","name":"If Down","func":"if (msg.payload === false) {\n    msg.topic = \"cmnd/sonoff-1790/\";\n    msg.payload = { \"On\": false };\n    return msg;\n    }","outputs":1,"noerr":0,"x":280,"y":540,"wires":[["798e51db.e6a2b8","49be8524.29572c"]]},{"id":"798e51db.e6a2b8","type":"debug","z":"ede2ad6b.eb9378","name":"","active":false,"tosidebar":true,"console":false,"tostatus":true,"complete":"payload","targetType":"msg","x":450,"y":640,"wires":[]},{"id":"49be8524.29572c","type":"trigger","z":"ede2ad6b.eb9378","op1":"","op2":"","op1type":"pay","op2type":"nul","duration":"15","extend":false,"units":"min","reset":"","bytopic":"all","name":"15 Minutes","x":450,"y":460,"wires":[["83884009.090bb","926ae511.e80af"]]},{"id":"11062fb4.155738","type":"function","z":"ede2ad6b.eb9378","name":"Toggle","func":"if ( msg.payload.On === 0 ) {\n    msg.payload.On = 1;\n    return msg;\n}","outputs":1,"noerr":0,"x":150,"y":300,"wires":[["7b5e4f5f.8524"]]},{"id":"7b5e4f5f.8524","type":"trigger","z":"ede2ad6b.eb9378","op1":"","op2":"","op1type":"nul","op2type":"payl","duration":"1","extend":false,"units":"min","reset":"","bytopic":"all","name":"Wait 1","x":270,"y":300,"wires":[["d1f07fee.a25fd"]]},{"id":"151517c3.eaa46","type":"e-mail","z":"ede2ad6b.eb9378","server":"smtp.gmail.com","port":"465","secure":true,"tls":true,"name":"internetdown@internetdown.com","dname":"Internet Down","x":840,"y":500,"wires":[]},{"id":"ee20f713.422808","type":"inject","z":"ede2ad6b.eb9378","name":"Mail","topic":"","payload":"{\"On\":false}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":470,"y":540,"wires":[["926ae511.e80af"]]},{"id":"926ae511.e80af","type":"trigger","z":"ede2ad6b.eb9378","op1":"Internet down was triggered","op2":"","op1type":"str","op2type":"pay","duration":"20","extend":false,"units":"min","reset":"","bytopic":"all","name":"","x":630,"y":500,"wires":[["151517c3.eaa46"]]},{"id":"c393578c.2b768","type":"mqtt-broker","z":"","name":"Sheldon","broker":"sheldon.local","port":"1883","clientid":"","usetls":false,"compatmode":false,"keepalive":"60","cleansession":true,"birthTopic":"","birthQos":"0","birthRetain":"false","birthPayload":"","closeTopic":"","closeQos":"0","closeRetain":"false","closePayload":"","willTopic":"","willQos":"0","willRetain":"false","willPayload":""},{"id":"cc234500.cbcc3","type":"homekit-bridge","z":"","bridgeName":"Sheldon-NodeRed","pinCode":"031-45-154","port":"51831","allowInsecureRequest":true,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","customMdnsConfig":false,"mdnsMulticast":true,"mdnsInterface":"","mdnsPort":"","mdnsIp":"","mdnsTtl":"","mdnsLoopback":true,"mdnsReuseAddr":true}]
```

Once you import this flow you need to change these nodes for you environment.

1 - MQTT -> Internet Down - Update server and topic for your MQTT server and topic of your outlet.

2 - HOMEKIT -> Internet Down - Update bridge for you HomeKit bridge and topic for your outlet.

3 - EMAIL -> Internet Down - Update the email address to your email address.

4 - FUNCTION -> If down - Edit function to use your outlets topic.

5 - INJECT -> Status - Update topic to your outlet




