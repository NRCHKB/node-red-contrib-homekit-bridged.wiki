0. Follow the install instructions on the [read me page](https://github.com/NRCHKB/node-red-contrib-homekit-bridged/blob/master/README.md)

1. Copy and paste the following into node red to have a bridge and on/off [switch](https://github.com/NRCHKB/node-red-contrib-homekit-bridged/wiki/Example-Switch#simple-onoff-switch):

```
[{"id":"ed2d8340.e1d5d8","type":"homekit-service","z":"7b43483c.39305","bridge":"d334490b.40dac","name":"Example Switch","serviceName":"Switch","topic":"","manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number","characteristicProperties":"{}","x":360,"y":160,"wires":[["5844674e.178708"]]},{"id":"8db975bc.c2e9d","type":"inject","z":"7b43483c.39305","name":"On","topic":"","payload":"{\"On\":true}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":120,"wires":[["ed2d8340.e1d5d8"]]},{"id":"5844674e.178708","type":"debug","z":"7b43483c.39305","name":"HomeKit Out","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":550,"y":160,"wires":[]},{"id":"629771.da7c409","type":"inject","z":"7b43483c.39305","name":"Off","topic":"","payload":"{\"On\":false}","payloadType":"json","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":130,"y":180,"wires":[["ed2d8340.e1d5d8"]]},{"id":"d334490b.40dac","type":"homekit-bridge","z":"","bridgeName":"Example Bridge","pinCode":"111-11-111","port":"","allowInsecureRequest":false,"manufacturer":"Default Manufacturer","model":"Default Model","serialNo":"Default Serial Number"}]
```

2. Click **Deploy** in Node-RED (please note it is [recommended](https://github.com/NRCHKB/node-red-contrib-homekit-bridged/wiki/Known-Issues) to deploy only modified nodes)

3. Once the flow has been deployed, open the Home app on an iOS device and click "Add Accessory". 

4. Click "Don't Have a Code or Can't Scan?". 

5. At this point you should see "Example Bridge" on your screen - click that and enter the code `111-11-111`. 

Congratulations! You should now be able to press the "on" and "off" inject nodes in Node-RED to see the switch change in the Home app. You can also change the switch in your Home app and watch the debug screen in Node-RED to see `{"On":true}` and `{"On":false}` messages come in.

**### Important!**
After you deploy changes in Node-RED with a "Full" Deploy or deploy changes within one of your HomeKit nodes, always restart your Node-RED instance before testing. Unfortunately there is a bug in the current version, which causes this. Sorry for the inconvenience we are working on a fix for this.
So if something is not working after you apply some changes (eg.: accessory not appearing in Home.app or not working as it should) you should always try first to restart Node-RED. You can do this easily if your system uses systemctl:

`sudo systemctl restart nodered`

Head over to our other examples for more!