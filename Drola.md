# Introduction
DroLa is a Secured Drone Monitering System using LORA.
Nowadays Drones are flying here and their and this may cause a security and privacy issue. No authority to monitor and and identified the drones who flying and where. There is a significant requirement by authorities to know who are flying and whether they are registered or unregistered. This should be a secure system otherwise others may take the sensitive details of drones. Then it may cause for a drone hijack. Nowadays there are many kinds of commercial and noncommercial drones, then it required a common way to get drone id and location without accessing to the drone firmware. So we are introducing a simple secured system to monitor drones. This contains  separate Hardware units for drones which can easily mount on any kind of commercial or non-commercial drones. Then there is a server system and  Web base application for authorities to monitor drones. 

# LoRa for Drone
Lora is a low power communication mechanism which is available long communication range more than 10 meters. It is easy to setup a LoRa WAN and cover a large area. Some countries already have LoRa Networks which covers whole country. We are going to separately power this modules. So power consumption is a more considerable and LoRa is a good option for Low power Long Range Communication.

# Secure Message protocol
## Why AES
To monitor the drones End node modules transmit their id and location. This is a one way communication. We are using a micro-controller which has a low processing power and low memory, as the central processing unit of end node. So it is hard to run a heavy security protocol like RSA. At the current stage we are not using separate processing unit for security requirements, so AES is the greedy solution with currently available resources. But we can use a dedicated hardware for security purposes as a further development.
## Secure message flow
Each drone has a public unique id. At the Base station A private unique is key is generate for each drone using base station master key and drone's unique id. drone sends unique id as plain text and sensitive data as cipher text. Base station can identify the drone using unique id and then decrypt data by generating the same key. This provides both encryption and authentication.
## Payload structure
We are using a Ebyte E45-TTL-100_EN LoRa module. We configured module as describe in sections "Base station" and "End Node", but this is not the optimized selection. Ebyte LoRa enables 56 bytes of payload for a packet. So we think to pack the sensitive data to a single packet. packet payload structure is describes below.
![packet payload structure](../blob/master/LoRa_End_Node/drola_packet.png?raw=true "Optional Title0")

We are using AES 256 CBC to encrypt sensitive data it allows 32 bytes per a cycle. So we encrypt 32 bytes except unique id. So this takes only one cycle to encrypt the whole packet.

# End Point Nodes
This is the Hardware module prototype for the Drola End Node which is designed to mount on a Drone.
![End Node hardware module](../blob/master/LoRa_End_Node/Drola_end_node.jpg?raw=true "Optional Title")
This is the Lora module Parameters currently set for the Drola end node, but this is not the optimized parameter selection.
![End Node Lora Params](../blob/master/LoRa_End_Node/lora_end_node_param.PNG?raw=true "Optional Title1.1")

This is shematic of the end node circuit design.
![End Node Shematic](../blob/master/LoRa_End_Node/drola_end_node.png?raw=true "Optional Title1")

You can get the shematic file for the Drola End Node, designed using eagle [here](../blob/master/LoRa_End_Node/drola_end_node.sch).

you can access the firmware for Drole end node [here](../blob/master/LoRa_End_Node/end_node_mcu/end_node_mcu.ino)

# Drola Base Station
This is the current parameter settings for the Drola base node LoRA module. But this is not the optimized selection of parameters.
![Base node Loara params](../blob/master/Drola_Base_Node/hardware/lora_base_node_param.PNG?raw=true "Optional Title2.1")

This the shematic for the circuit design of Lora Base node. You can just use a ttl module or rs232 module. but note that you need to pull up the M0 and M1 pins for Ebyte Lora Modules or you can use the the USB TTL provided with Ebyte LoRa modules.
![Drola Base schematic](../blob/master/Drola_Base_Node/hardware/drola_base_node.png?raw=true "Optional Title2")

You can get the shematic file for the Drola Base node, designed using eagle
[here](../blob/master/Drola_Base_Node/hardware/drola_base_node.sch).
## Web Server
## Web Client
## API
### Socket Server
### Socket Client
# Drola Demo
![Drola Base schematic](../blob/master/Drola_Base_Node/Drola_snap_4.png?raw=true "Optional Title3")
[Demo Videos](https://www.youtube.com/watch?v=1I--f2gv1WM&list=UUuT-aJUcxQLe6E5IRniEX6A&index=1)




