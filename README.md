# Line Following Robot

An autonomous robot designed to follow a black line on a white surface without manual control. It uses an ESP32, a QTR-8A eight-channel IR sensor array, a TB6612FNG motor driver and two N20 geared DC motors. The custom chassis and motor mounting brackets were designed in Autodesk Fusion 360.

![Current CAD assembly](images/assembly-angle.png)

**Project status:** CAD design completed; firmware written but not tested. Physical assembly and testing are pending.

## Why I Made This Project

I wanted to start building robots, especially autonomous ones, but I do not have much experience with robotics yet. I thought a line-following robot would be a good project to start with because it would help me understand how sensors, microcontrollers and motors work together to make a robot move on its own.

I also wanted to gain hands-on experience with electronics, programming and mechanical design. My goal is to build a working robot and use what I learn from this project to make more advanced robots in the future.

## Planned Features

- Autonomous black-line following on a white surface
- Eight-channel analog IR sensing
- PID-based steering with adjustable gains
- Independent speed and direction control of both motors
- Custom lightweight, compact chassis and motor brackets
- Serial debugging for sensor position, steering error and motor speeds

## How It Works

The QTR-8A sensor array is intended to detect the difference in reflectivity between the black line and the white background. The ESP32 firmware reads all eight analog channels and estimates the line position using a weighted average. A PID-style controller calculates a steering correction from the difference between the estimated position and the centre position. The motor driver is intended to adjust the two motor speeds independently so that the robot follows the line.

The current firmware uses proportional and derivative gains, with the integral gain set to zero. Sensor response, steering behaviour and control parameters still need to be validated on the physical robot.

```mermaid
flowchart TD
    A[Initialize controller] --> B[Read eight sensor channels]
    B --> C[Estimate line position]
    C --> D[Calculate steering error]
    D --> E[Calculate PID correction]
    E --> F[Calculate and limit motor speeds]
    F --> G[Update motors and serial output]
    G --> B
```

*Flowchart summarizing the current firmware logic; not a tested performance claim.*

## CAD Design

All custom mechanical parts were designed using Autodesk Fusion 360. PLA is the intended material for the custom printed parts.

### Main Chassis

I chose a T-shaped chassis to keep the robot compact and reduce unnecessary material and weight, with the aim of improving movement. The design includes mounting locations for the electronics and motors, a front section for the sensor array and a central cutout. These design goals have not yet been validated through physical testing.

![T-shaped chassis](images/chassis.png)

[Chassis CAD files](./Chassis)

### Motor Mounting Brackets

I designed custom brackets to hold the N20 geared motors on either side of the chassis. The bracket design includes two mounting holes for securing it to the chassis.

![Motor mounting bracket](images/motor-bracket.png)

<details>
<summary>Earlier bracket design</summary>

![Earlier bracket design](images/bracket-initial.png)

</details>

[Bracket CAD files](./Bracket)

### Current Assembly

The CAD assembly shows the intended placement of the battery holder, controller, motor driver, sensor array and two motors. The wheels are not yet shown in the current model.

![Top view of the current assembly](images/assembly-top.png)

[Assembly CAD files](./Assembly)

## Electronics and Firmware

The planned electronics consist of a NodeMCU-38 ESP32, QTR-8A sensor array, TB6612FNG motor driver and two N20 12GA geared motors. The Arduino firmware is available in [CODE.ino](./CODE.ino). It has been written but has not been tested on hardware.

The circuit diagram and power design still require verification against the actual components and firmware before physical construction. A verified wiring diagram will be added in a later revision.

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

- Finalize wheel placement and any required supporting components.
- Review the electrical design with an experienced electronics mentor.
- Manufacture the custom parts and assemble the robot.
- Validate sensor readings, calibrate the sensors and tune the steering controller.
- Improve line-loss handling: the current firmware returns the centre position when the sensor signal is below its threshold.
- Document assembly, firmware upload and physical testing once completed.

## Credits

- [GrabCAD](https://grabcad.com/) — reference component CAD models used in the assembly. Individual model links and creator credits will be added when available.
- Autodesk Fusion 360 — mechanical CAD design software.

## Bill of Materials (BOM)

The following is the preliminary BOM from my component list. Prices are recorded estimates in USD, not verified current prices.

| Component | Quantity | Listed cost (USD) | Reference |
| --- | ---: | ---: | --- |
| NodeMCU-38 with ESP32 socket | 1 | $5.64 | [Component listing](https://amzn.in/d/0haOTwkf) |
| QTR-8A 8-channel IR sensor array | 1 | $2.12 | [Component listing](https://amzn.in/d/0dFFWu9L) |
| TB6612FNG motor driver | 1 | $3.13 | [Component listing](https://amzn.in/d/01rnGW7D) |
| N20 12GA geared DC motors | 2 | $4.79 | [Component listing](https://amzn.in/d/0d3ukZ7F) |
| Battery holder and rechargeable battery | Listed set | $3.17 | [Component listing](https://amzn.in/d/0dfyDj6b) |
| Jumper wires | Listed set | $1.57 | [Component listing](https://amzn.in/d/0he5ZxW2) |
| **Total listed cost** | | **$20.42** | |

The motor price covers both motors. The battery configuration and quantities still require confirmation. Wheels, PLA, fasteners and any additional power or supporting components are not included in this estimate, so the final build cost may be higher.
