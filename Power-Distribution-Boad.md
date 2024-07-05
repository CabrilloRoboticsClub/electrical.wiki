# Power Distribution Boad

## Outline

![Power board Top](https://github.com/CabrilloRoboticsClub/electrical/blob/main/Photos/Power%20Board%20Top.png)

![Power board bottom](https://github.com/CabrilloRoboticsClub/electrical/blob/main/Photos/Power%20Board%20Bottom.png)

![Power Board Side](https://github.com/CabrilloRoboticsClub/electrical/blob/main/Photos/ESC%20Carrier%20Board%20Side.png)

The power distribution board converts the 48V from the surface to 12V and 5V to power all ROV systems 

# Detailed Description



**Current Status**

* `V1.0` tested and functional. Some bugs with the PCA servo driver, but this is only in use for the status LED, as we are using the Pico for all PWM

**Sensors and parts**
- 

(TODO: need to add links and descriptions) 

[V1.0 Schematic (PDF)](https://github.com/CabrilloRoboticsClub/electrical/blob/main/Pi%20PCB%20Hat/pi_hat_pinout.pdf)
![Pi_Hat_Schematic](https://github.com/CabrilloRoboticsClub/electrical/blob/main/Pi%20PCB%20Hat/Pi_Hat_Schematic.jpg)

**To Do**

V2: In design phase

- will carrier an CM4 instead to of using a RPi4 to increase space efficiency and eliminate bloat that is not needed
