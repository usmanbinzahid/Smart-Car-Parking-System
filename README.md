# Smart Car Parking System

### Digital Logic Design (DLD) — Hardware & Simulation Project

A six-slot smart parking detection prototype developed using FC-51 Infrared Sensors and a 74LS27 Triple 3-Input NOR Gate IC.

<p align="center">
  <img src="Project-Images/parking-model.jpg" alt="Smart Car Parking System - Physical Model" width="650"/>
</p>

<p align="center">
  <b>Digital Logic Design | Hardware Implementation | Multisim Simulation</b>
</p>

---

## 1. Project Overview

The Smart Car Parking System is a hardware-based Digital Logic Design project developed to demonstrate how digital logic can be used to detect vehicles and indicate parking conditions.

The system consists of six parking slots, each monitored by an FC-51 Infrared (IR) sensor. When a vehicle or object is detected, the corresponding sensor generates a digital signal and activates its red indicator LED.

A 74LS27 Triple 3-Input NOR Gate IC processes the sensor signals through cascaded logic stages. The final output controls a green LED to indicate the resulting logic condition.

The project demonstrates the practical application of digital logic gates, Boolean algebra, combinational circuits, and sensor interfacing.

## 2. Project Objectives

- Design a six-slot smart parking detection prototype.
- Detect vehicle presence using FC-51 IR sensors.
- Process digital sensor signals using NOR gate logic.
- Implement cascaded connections using a 74LS27 IC.
- Indicate sensor detection through red LEDs.
- Display the final logic output using a green LED.
- Understand practical applications of Digital Logic Design concepts.

## 3. Components Used

| Component               |    Quantity | Purpose                       |
| ----------------------- | ----------- | ----------------------------- |
| 74LS27 IC               |      1      | Triple 3-input NOR gate       |
| FC-51 IR Sensor Modules |      6      | Vehicle/object detection      |
| Red Indicator LEDs      |      6      | Individual sensor indication  |
| Green LED               |      1      | Final logic output indication | 
| Breadboard              |      1      | Circuit assembly              |
| Jumper Wires            | As required | Electrical connections        |
| 5V Power Supply         |      1      | Operating voltage             |

## 4. Multisim Circuit Diagram

The circuit is recreated in NI Multisim using a 74LS27 IC containing three independent 3-input NOR gates. Six sensor signals are represented by digital inputs and processed through cascaded logic stages to generate the final output.

<p align="center">
  <img src="Circuit-Diagram/circuit-diagram.png" alt="Smart Car Parking System Multisim Circuit Diagram" width="850"/>
</p>

<p align="center">
  <i>Figure 1: Smart Car Parking System — Multisim Circuit Diagram</i>
</p>

## 5. Working Principle

The system operates through the following stages:

**1. Vehicle Detection**

Each FC-51 IR sensor continuously monitors its assigned parking slot.

**2. Digital Signal Generation**

When an object is detected, the sensor output becomes LOW and its red indicator LED turns ON. When no object is detected, the output remains HIGH.

**3. NOR Gate Processing**

The sensor outputs are connected to the 74LS27 IC, where three-input NOR gates process the digital signals.

**4. Cascaded Logic Operation**

The output of Gate 2 (pin 6) is connected to an input of Gate 1 (pin 1). The output of Gate 1 (pin 12) is connected to an input of Gate 3 (pin 11).

**5. Final Output**

The final logic output is obtained from pin 8 of the 74LS27 IC and controls the green LED.

The green LED lights when the final output becomes LOW.

## 6. Digital Logic Implementation

The project is based on the NOR gate operation.

### Boolean Expression

For a three-input NOR gate:

`Y = (A + B + C)'`

According to De Morgan's theorem:

`Y = A' · B' · C'`

The output becomes HIGH only when all three inputs are LOW.

### NOR Gate Truth Table

| A   | B   | C   | Output |
| --- | --- | --- | ------ |
| 0   | 0   | 0   | 1      |
| 0   | 0   | 1   | 0      |
| 0   | 1   | 0   | 0      |
| 0   | 1   | 1   | 0      |
| 1   | 0   | 0   | 0      |
| 1   | 0   | 1   | 0      |
| 1   | 1   | 0   | 0      |
| 1   | 1   | 1   | 0      |

### 74LS27 Pin Configuration

| Pin       | Function      |
| --------- | ------------- |
| 1, 2, 13  | Gate 1 Inputs |
| 12        | Gate 1 Output |
| 3, 4, 5   | Gate 2 Inputs |
| 6         | Gate 2 Output |
| 9, 10, 11 | Gate 3 Inputs |
| 8         | Gate 3 Output |
| 14        | VCC (+5V)     |
| 7         | GND           |

## 7. Project Features

- Six individual parking slot detection inputs.
- Infrared-based object detection.
- Individual red LED indicators.
- 74LS27 NOR gate logic processing.
- Cascaded combinational logic.
- Final green LED output indication.
- Physical hardware prototype.
- Multisim-based circuit simulation.

## 8. Applications

- Small parking area monitoring.
- Parking availability indication prototypes.
- Shopping centres and office parking demonstrations.
- Educational electronics laboratories.
- Digital Logic Design learning projects.

## 9. Limitations

- The system does not count vehicles.
- It does not display the total number of available parking spaces.
- It cannot identify vehicle types or recognize number plates.
- It does not operate an automatic entry barrier.
- Sensor accuracy depends on distance, alignment, surface, and ambient light.

## 10. Future Enhancements

- Add a seven-segment or LCD display.
- Introduce a digital counter for available parking spaces.
- Expand the system with additional sensors.
- Integrate an automatic entry barrier.
- Develop a more advanced parking management system.

## 11. Conclusion

The Smart Car Parking System demonstrates the practical implementation of Digital Logic Design concepts through a six-slot parking detection prototype.

By combining FC-51 infrared sensors with a 74LS27 Triple 3-Input NOR Gate IC, the system detects objects and processes digital signals through cascaded logic stages.

The project provides practical experience with NOR gate operations, Boolean expressions, combinational circuits, sensor interfacing, IC pin configurations, and hardware implementation.

It also demonstrates how theoretical digital logic concepts can be applied to a real-world inspired parking detection application.

## 12. References

1. Texas Instruments — SN74LS27 Triple 3-Input Positive-NOR Gates Datasheet.
2. FC-51 Infrared Obstacle Avoidance Sensor Module Documentation.
3. Digital Logic Design Course Notes and Laboratory Materials.

---

<p align="center">
  <b>SMART CAR PARKING SYSTEM</b>

Digital Logic Design Project

Developed as an educational hardware and simulation prototype.

</p>
