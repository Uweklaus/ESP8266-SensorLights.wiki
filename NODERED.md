# MQTT-SERVER
My MQTT Server is running on a PI ZERO. Very stable!

# NODE-RED
Node-Red is running on thesame PI Zero.

!Sometimes there are Problems with the connection between Node-Red an homekit. If you have a look at the node-red library for homekit, there are some hints why.
I use [node-red-contrib-homekit-bridged](https://github.com/NRCHKB/node-red-contrib-homekit-bridged) as library nodes.

# Flow
Here is the flow for communication to homekit.
![Flow](https://github.com/Uweklaus/ESP8266-SensorLights/blob/master/flow.PNG)
In the middle are the homekit nodes for lamps (lightbulbs) and Motion sensors.
Left are the nodes to convert the mqqt msgs of the ESP.
Right are the nodes to convert the homekit requests to http sending to the ESP.

#FlowCode