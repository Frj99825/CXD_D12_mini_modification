# CXD D12 Mini Modification
![Main picture](pictures/main_picture.jpg)

## Introduction
This project documents a modification of the CXD D12 Mini RC truck. It upgrades the drivetrain with a 390 brushed motor, adds dual ESP32-C3 nodes over ESP-NOW, and uses a Hall sensor to stream vehicle speed and RPM back to an SSD1306 OLED display on the controller. With these modifications, the truck can reach up to 21 km/h.

---

## How It Works

### Powertrain System
I used a 390 brushed motor (370/380 brushed motors or a 2845 brushless motor can also be used), paired with a 3D-printed gearbox at a 3.2:1 ratio to reduce speed and increase torque. Power transfers through a driveshaft—designed for the MN98 rock crawler, which also fits the D12 Mini—into a 3D-printed rear axle using MN98 metal gears (2.4:1 ratio), giving a total gear ratio of 7.68:1.

### ESC
A 30A brushed ESC drives the motor and provides a 5V 1A BEC output for the ESP32-C3 receiver and steering servo.

### Remote Controller
A friend gave me a remote controller without a receiver, so I retrofitted it with an ESP32-C3 for ESP-NOW communication. An SSD1306 OLED screen shows vehicle speed, RPM, battery voltage, and front-wheel trim offset. There are three buttons: one switches modes, and the other two adjust the front-wheel trim offset.

### Receiver
The receiver is also an ESP32-C3 that drives the ESC and servo via PWM, reads a Hall sensor for RPM and vehicle speed, measures battery voltage through a voltage divider, and sends telemetry back over ESP-NOW. An external antenna is used to extend the control range.

---

## Flowchart
- `Remote_controller.ino`
  ![Remote controller flowchart](flowchart/remote_controller_flowchart.png)

- `Rc_car.ino`
  ![RC car flowchart](flowchart/rc_car_flowchart.png)

---

## Circuit Diagram
- Remote controller circuit diagram
  ![Remote controller circuit diagram](circuit_diagram/remote_controller_circuit_diagram.png)

- RC car circuit diagram
  ![RC car circuit diagram](circuit_diagram/rc_car_circuit_diagram.png)

---

## Mechanical Structure
![Structural diagram](pictures/structural_diagram.jpg)

```text
[390 motor] >> [10T 0.5M gear] >> [32T 0.5M gear] >> [32T 0.5M gear] >> [driveshaft] >> [10T bevel gear] >> [24T bevel gear] >> [wheel]