## Multi-node architecture
So we have multiple ways to create the system:
* Store the data locally on each node (difficult and time-consuming)
* Store the data on a "Parrent node" or "Base node" (good for low power)
## Parrent/Child vs decentralized

## Communications
There are a couple of ways to communicate with the nodes:
* WiFi but this is only possible if it is in close range with Dave's router
* RF (2.4 GHz) This is a low range communication module (NRF24L01)
* LoRa (868 MHz) A low power (around 100mA when sending data), long-range (1500 - 3000m) method to send data between modules (Ebyte E32-868T30D)
### Child-Parrent communication
LoRa is the most attractive method to communicate between the child and parent nodes. The module specified above uses a package buffer size of 512 bytes, divided into frames of 58 bytes. And that's big enough to fit all the data (in string format). 
### Parrent-User communication
We propose to use a web-based system to show all of the data to the end-user in graphs and roses. But this is still open for debate. 