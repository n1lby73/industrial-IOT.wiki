# Overview

<!-- The micro controller currently makes use of HTTP protocol to commiunicate with the flask server. currently the three phase induction motor state can be manipulated physically and via the web server only -->

The ESP32 Motor Control System is a microcontroller-based project designed to control a three-phase induction motor using an ESP32 development board. The system allows both physical manipulation of the motor's state via push buttons and remote control through a Flask server using HTTP requests. The system also includes emergency handling functionality to ensure safe operation.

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

## Variable documentation

### Global Variables
- `dt_out`: Delay timer out. Specifies the delay time at the end of the void loop() function.

- `minDt`: Minimum timer. Specifies the minimum delay time.

- `wifiDt`: Delay timer for Wi-Fi connection attempts.

- `motor`: Pin connected to the three-phase induction motor.

- `motorPb`: Pin connected to the three-phase induction motor push button.

- `emergency`: Flag indicating the emergency state of the system.

- `emergencybtn`: Pin connected to the emergency push button.

- `resetEmergencybtn`: Pin connected to the reset emergency push button.

- `emergencyLed`: Pin connected to the emergency LED.

- `pbStateOld`: Previous state of the motor control push button.

- `pbStateNew`: Current state of the motor control push button.

- `localMotorState`: Local state of the motor (0 - Off, 1 - On, 2 - Remote On, 3 - Remote Off).

- `motorState`: State of the motor retrieved from the server.


### Wi-Fi Configu
## Detailed micro-controller function documentation

<!-- ## Usage 

- Download the project [zip](https://github.com/n1lby73/smart-watering-system/archive/refs/heads/main.zip)

- Extract the project and save it in a folder with any name of your choice 

- Open up the *.ino file with [arduino ide](https://www.arduino.cc/en/software)

- Upload and wire your circuit using the schematics below


![circuit diagram](https://user-images.githubusercontent.com/65239245/185811462-699d7f81-4db8-4ba8-acc4-001bdbfc1be7.png) -->
