var characteristic = {};
if (msg.payload === "0100020002")
{
    characteristic.StatusActive = true;
}
else if (msg.payload === "0100020002")
{
    characteristic.StatusActive = false;
}
msg.payload = characteristic;
node.status({fill:"green",shape:"ring","text": "On: "+msg.payload.StatusActive});
return msg;