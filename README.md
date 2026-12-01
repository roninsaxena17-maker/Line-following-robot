# Line Following Robot

An autonomous robot designed to follow a black line on a white surface without manual control.It uses an ESP32,QTR-8A eight-channel IR sensor array,TB6612FNG motor driver and two N20 geared DC motors.The custom chassis and motor mounting brackets were designed in autodesk fusion 360.

<img width="649" height="661" alt="Screenshot 2026-11-09 at 10 30 42 PM" src="https://github.com/user-attachments/assets/1c01f55c-54cc-4a4f-9d7c-d9153b8642bc" />


**Project status:** CAD design completed,firmware written but not tested,physical assembly and testing are pending.

## Why I Made This Project

I want to start building robots especially autonomous ones but I do not have much experience with robotics yet so I thought a line-following robot would be a good project to start with because it would help me understand how sensors,microcontrollers and motors work together to make a robot move on its own

I also want to gain hands on experience with electronics,programming and mechanical design.My goal is to build a working robot and use what I learn from this project to make more advanced robots in the future

## Planned Features

- Autonomous black-line following on a white surface
- Eight-channel analog IR sensing
- PID-based steering with adjustable gains
- Independent speed and direction control of both motors
- Custom lightweight,compact chassis and motor brackets
- Serial debugging for sensor position, steering error and motor speeds

## How It Works

The QTR-8A sensor array is intended to detect the difference in reflectivity between the black line and the white background.The ESP32 firmware reads all eight analog channels and estimates the line position using a weighted average.A PID style controller calculates a steering correction from the difference between the estimated position and the centre position.The motor driver is intended to adjust the two motor speeds independently so that the robot follows the line.

The current firmware uses proportional and derivative gains, with the integral gain set to zero.Sensor response,steering behaviour and control parameters still need to be validated on the physical robot.

## CAD Design

All custom mechanical parts were designed using Autodesk Fusion 360. PLA is the intended material for the custom printed parts.

### Main Chassis

I chose a T-shaped chassis to keep the robot compact and reduce unnecessary material and weight,with the aim of improving movement.The design includes mounting locations for the electronics and motors,a front section for the sensor array and a central cutout. These design goals have not yet been validated through physical testing.

<img width="1470" height="956" alt="Screenshot 2026-11-09 at 10 11 13 PM" src="https://github.com/user-attachments/assets/bd9c6403-cce6-4d5a-9aca-3c5ed7394839" />


[Chassis CAD files](./Chassis)

### Motor Mounting Brackets

I designed custom brackets to hold the N20 geared motors on either side of the chassis.The bracket design includes two mounting holes for securing it to the chassis

<img width="1470" height="956" alt="Screenshot 2026-11-09 at 10 11 02 PM" src="https://github.com/user-attachments/assets/2cb3cd89-644d-46f0-8179-74d754be5e35" />


[Bracket CAD files](./Bracket)

### Current Assembly

The CAD assembly shows the intended placement of the battery holder,controller,motordriver,sensor array and two motors.The wheels are not yet shown in the current model.

<img width="1470" height="956" alt="Screenshot 2026-11-09 at 9 54 35 PM" src="https://github.com/user-attachments/assets/ff44e870-f43c-48e8-8fad-42f92ea21a33" />


[Assembly CAD files](./Assembly)

## Electronics and Firmware

The planned electronics consist of a NodeMCU-38 ESP32,QTR-8A sensor array,TB6612FNG motor driver and two N20 12GA geared motors.The Arduino firmware is available in [CODE.ino](./CODE.ino).It has been written but has not been tested on hardware.

The circuit diagram and power design still require verification against the actual components and firmware before physical construction.A verified wiring diagram will be added in a later revision

## Circuit Design

The circuit uses an ESP32 as the main microcontroller,QTR-8A IR sensor array for line detection,and TB6612FNG motor driver to control two N20 geared DC motors.

The ESP32 processes the analog readings from the sensor array and uses a PID control algorithm to adjust the speed and direction of both motors.

### QTR-8A to ESP32 Connections

| QTR-8A Pin | ESP32 Pin |
| --- | --- |
| OUT 1 | GPIO 32 |
| OUT 2 | GPIO 33 |
| OUT 3 | GPIO 34 |
| OUT 4 | GPIO 35 |
| OUT 5 | GPIO 36 |
| OUT 6 | GPIO 39 (VN) |
| OUT 7 | GPIO 25 |
| OUT 8 | GPIO 26 |
| GND | GND |
| VCC | Compatible regulated supply |

### TB6612FNG to ESP32 Connections

| TB6612FNG Pin | ESP32 Pin | Function |
| --- | --- | --- |
| PWMA | GPIO 14 | Left motor speed |
| AIN1 | GPIO 27 | Left motor direction |
| AIN2 | GPIO 13 | Left motor direction |
| PWMB | GPIO 4 | Right motor speed |
| BIN1 | GPIO 18 | Right motor direction |
| BIN2 | GPIO 19 | Right motor direction |
| STBY | GPIO 23 | Standby control |
| VCC | 3.3V | Logic power |
| GND | GND | Common ground |
| VM | Motor power supply | Motor power |

### Motor Connections

| TB6612FNG Pin | Connection |
| --- | --- |
| AO1 | Left motor terminal 1 |
| AO2 | Left motor terminal 2 |
| BO1 | Right motor terminal 1 |
| BO2 | Right motor terminal 2 |

### Power Supply

The robot will be powered by a rechargeable battery.All components will share a common ground.The final power distribution and voltage regulation will be determined after verifying the battery and motor voltage ratings.

### Circuit Diagram

<img width="1316" height="611" alt="Screenshot 2026-12-01 at 10 00 05 AM" src="https://github.com/user-attachments/assets/bb75160b-bcda-4422-84fa-7d89f5e409bb" />

### Design Status

- GPIO mapping completed
- Firmware written
- Circuit design in progress
- Power supply verification pending
- Physical testing pending


## Repository Structure

| File or folder | Description |
| --- | --- |
| [Assembly](./Assembly) | Current assembly CAD files |
| [Chassis](./Chassis) | Main chassis CAD files |
| [Bracket](./Bracket) | Motor mounting bracket CAD files |
| [CODE.ino](./CODE.ino) | Untested ESP32 firmware |
| [BOM.csv](./BOM.csv) | Preliminary component list and purchasing links |
| [images](./images) | CAD screenshots used in this README |

## Current Limitations and Future Work

- Finalize wheel placement and any required supporting components
- review the electrical design with an experienced electronics mentor
- manufacture the custom parts and assemble the robot
- validate sensor readings, calibrate the sensors and tune the steering controller
- Improve line-loss handling: the current firmware returns the centre position when the sensor signal is below its threshold
- Document assembly, firmware upload and physical testing once completed

## Credits

- [GrabCAD](https://grabcad.com/) — reference component CAD models used in the assembly
- Autodesk Fusion 360 — CAD design software.

## Bill of Materials (BOM)

The following is the preliminary BOM from my component list

| Component | Quantity | Listed cost (USD) | Reference |
| --- | ---: | ---: | --- |
| NodeMCU-38 with ESP32 socket | 1 | $5.64 | [Component listing](https://amzn.in/d/0haOTwkf) |
| QTR-8A 8-channel IR sensor array | 1 | $2.12 | [Component listing](https://amzn.in/d/0dFFWu9L) |
| TB6612FNG motor driver | 1 | $3.13 | [Component listing](https://amzn.in/d/01rnGW7D) |
| N20 12GA geared DC motors | 2 | $4.79 | [Component listing](https://amzn.in/d/0d3ukZ7F) |
| Battery holder and rechargeable battery | Listed set | $3.17 | [Component listing](https://amzn.in/d/0dfyDj6b) |
| Jumper wires | Listed set | $1.57 | [Component listing](https://amzn.in/d/0he5ZxW2) |
| **Total listed cost** | | **$20.42** | |

