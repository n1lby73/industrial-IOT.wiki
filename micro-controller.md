# Overview

The micro controller currently makes use of HTTP protocol to commiunicate with the flask server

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
| Esp32 digital pin | Custom name | usage |
| :----:  | :----: | :----: |
| pin 26  |  stato | Three phase induction motor connected via solid state relay |
| pin 22 | emergency | Sends the microcontroller to emergency mode |
| pin 23 | R-emergency | Breaks the esp32 out of the emergency state |
| pin 14 | alarm | To alert nearby technician of the emergency state |
| pin 27 | motorpb | Start and stop the motor physically |


## Usage 

- Download the project [zip](https://github.com/n1lby73/smart-watering-system/archive/refs/heads/main.zip)

- Extract the project and save it in a folder with any name of your choice 

- Open up the *.ino file with [arduino ide](https://www.arduino.cc/en/software)

- Upload and wire your circuit using the schematics below


![circuit diagram](https://user-images.githubusercontent.com/65239245/185811462-699d7f81-4db8-4ba8-acc4-001bdbfc1be7.png)
