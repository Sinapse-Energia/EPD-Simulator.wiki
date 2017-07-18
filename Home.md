# Welcome to the Sinapse EPD-Simulator wiki!

## Introduction

This simulator is a Ruby on Rails application that enable the simulation of Sinapse Devices. The Sinapse Devices can implement different APIs in order to communicate with them. The APIs and messages available are explained in the APIs section

The simulator is divided basically in two parts:

1. Devices Manager: 
* It is possible to create devices providing an ID and a Nominal Power
* It is possible to View the devices or delete them
* In the "View" it is possible to ACT over them with basic commands (Turn ON, Turn OFF and Dimming)
* In the "View" it is possible to see the actual status and send it to the Broker if it is connected to a MQTT Broker

2. MQTT Client
* This MQTT client is shared by all the simulated devices
* Through the MQTT Client it is possible to connect to any MQTT Broker (Without SSL)
* When the MQTT Client connects, automatically subscribes to the required topics per device
* When a command is received through a subscribed topic, the message is analyzed and applied
* All the possible communications with the devices could be done through the MQTT Client

## APIS Available

### Sinapse - Vodafone API

The devices implementing this API use MQTT and the following topics:

- Subscription: SC/ES/RI/LI/SI/ACT/**DEVICE_ID**
- Publish measurements: SC/ES/RI/LI/SI/SEN 
- Publish alerts: SC/ES/RI/LI/SI/ALE

Through the above topics the simulated devices can receive & send the following messages

**Subscription - Input messages** 
* Pull measurement: `1;` 
* Apply lighting profile: `2;DIMMING1;HH1:MM1;DIMMING2;HH2:MM2;..;DIMMINGn;HHn:MMn;` where 0 <= DIMMING <= 100
* Act on demand: `3;X;` where  0 <= X <= 100 
* Pull lighting profile: `201;` 

**Publication of measurements - Output messages**
* Actual Status - response to the command 1;
`DEVICE_ID;TEMP;STAT;DSTAT;A;V;P;Q;S;EP;EQ;ES;F;`

* Actual lighting profile - response to the command 201;
`DEVICE_ID;DIMMING1;HH1:MM1;DIMMING2;HH2:MM2;..;DIMMINGn;HHn:MMn;`

**Publication of alerts - Output messages**   
TODO