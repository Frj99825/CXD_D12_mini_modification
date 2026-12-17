# CXD D12 mini modificating
![ main picture ](pictures/main_picture.jpg)

## Introduction
This is a project about the CXD D12 mini modification, now you can install the 390 brushed motor on this mini truck, and with the esp32 and Hall sensor, it can send back the vehicle speed and rotational speed to the remote controller by esp-now, and display on the SSD1306 screen, with these modification, now this mini truck can reach 21km/h

---

## How it works
### Powertrain system
I used a 390 brushed motor, of course you can also use the 370 380 motor, or even 2845 brushless motor, and there is a 3d print gear box with 3.2:1 gear ratio to slow down and increase torzue, after this is a drive shaft, this drive shaft is made foru MN98 rock crawler but also fit on d12 mini, and the rear axle is also 3d printed, and use MN98's metal gear too, the gear ratio is 2.4:1, total gear ratio is 7.68:1

---
### ESC
I use a 30A brushed ESC, it can also generate 5v1a for esp32c3 and servo

---
### Remote controller
My friend send me a remote controller but don't have a receiver, so I decide to transform it with esp32c3, so it can communication with esp-now, there is also a SSD1306 oled screen to display the vehicle speed, rotational speed, battery voltage and front-wheel offset, there are 3 bottom on the remote controller one is for changing mode, the others is for setting the front-wheel offset

---
### Receiver
Receiver is also a esp32c3, to control the ESC and servo with PWM, there is also a Hall sensor to calculate the rotation speed and vehicle speed, and measure the voltage of batterys, and send back to the remote controller with esp-now, the esp32 is using the external entenna, so the remote controll range can be further

---
## flowchart
 - Remote_controller.ino
![ Remote controller flowchart ](flowchart/remote_controller_flowchart.png)

 - Rc_car.ino
![ Rc car flowchart ](flowchart/rc_car_flowchart.png)

---
## Circuit diagram
 - Remote controller circuit diagram
![ Remote controller circuit diagram ](circuit_diagram/remote_controller_circuit_diagram.png)

 - Rc car circuit diagram
![ Rc car circuit diagram ](circuit_diagram/rc_car_circuit_diagram.png)

---
## Mechanical structure
![ sturctural diagram ](pictures/structural_diagram.jpg)
```Human language
[390 motor] >> [10t 0.5m gear] >> [32t 0.5m gear] >> [32t 0.5m gear] >> [drive shaft] >> [10t bevel gear] >> [24t bevel gear] >> [wheel]
```

---
## 3D model
 - gear box
![ Gear box ](3d_model_picture/gear_box_3d_model.png)
![ gearbox ](pictures/gearbox_picture.jpg)

 - rear axle
![ Rear axle ](3d_model_picture/rear_axle_3d_model.png)
![ rear axle ](pictures/rear_axle_picture.jpg)

 - motor stand
![ Motor stand ](3d_model_picture/motor_stand_3d_model.png)
![ motor stand ](pictures/motor_stand_picture.jpg)

 - shock absorber
![ Shock absorber ](3d_model_picture/shock_absorber_3d_model.png)
![ shock absorber ](pictures/shock_absorber_picture.jpg)