# Overview

The micro controller currently makes use of HTTP protocol to commiunicate with the flask server. currently the three phase induction motor state can be manipulated physically and via the web server only

# Hardware requirements

### Components needed

| Name | Qty |
| :---: | :---: |
| Esp32 | 1 |
| Buzzer | 1 |
| led | 2 |
| jumper wire | * |
| Push button | 3 |
| 2.2k resistor | 3 | 
| Breadboard | 1 | 
| solid state relay | 3 | 


### GPIO Definition

| Esp32 digital pin | Custom name | Usage |
| :----:  | :----: | :----: |
| pin 26  |  stato | Three phase induction motor connected via solid state relay |
| pin 22 | emergency | Sends the micro-controller to emergency mode |
| pin 23 | R-emergency | Breaks the micro-controller out of the emergency state |
| pin 14 | alarm | To alert nearby technician of the emergency state |
| pin 27 | motorpb | Start and stop the motor physically via push button |

# Software 
## Server endpoint

| Endpoints | Method | Function Name | Usage |
| :----: | :----: | :----: | :----: |
| `*/api/synchardchanges` | `PUT` | syncHardChanges() | Synchronizes local on and off event triggered by the __motorpb *gpio* pin__ to the flask server |
| `*/api/emergency` | `PUT` | syncEmergency() | Reports the current emergency state to the flask server |
| `*/api/query` | `POST` | void loop() | Constantly retrives the state of the electic motor [**stato**] from the server |

## Detailed micro-controller function documentation

<!-- ## Usage 

- Download the project [zip](https://github.com/n1lby73/smart-watering-system/archive/refs/heads/main.zip)

- Extract the project and save it in a folder with any name of your choice 

- Open up the *.ino file with [arduino ide](https://www.arduino.cc/en/software)

- Upload and wire your circuit using the schematics below


![circuit diagram](https://user-images.githubusercontent.com/65239245/185811462-699d7f81-4db8-4ba8-acc4-001bdbfc1be7.png) -->
