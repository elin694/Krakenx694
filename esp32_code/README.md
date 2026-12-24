# Table of Contents
- [Table of Contents](#table-of-contents)
- [Summary of Directories](#summary-of-directories)
- [Resources Used](#resources-used)
- [Code Structure and Logic](#code-structure-and-logic)
  - [6 Block Commutation](#6-block-commutation)
  - [Difficulties](#difficulties)
  - [Peripherals Used](#peripherals-used)
    - [MCPWM](#mcpwm)
    - [I2C](#i2c)
    - [ESP ROM](#esp-rom)

# Summary of Directories
[ESP32 Sine wave ](/esp32_code/x694%20DAC_Test): Pseudo-Sine Wave generator using ESP32 DAC converter 

[ESP32 Feed Forward 6B](/esp32_code/x694_espidf_6Block_CPU_bashing): Feed Forward 6 Block commutation encoder feedback and full CPU utilization

[ESP32 6B with MCPWM](/esp32_code/x694_espidf_6Block_MCPWM)- 6 Block Commutation using AS5600 Feedback and velocity adjustment. This is where the Main working code

[ESP32 As5600 Calibration](/esp32_code/x694_espidf_Calibration) - Code that figures out the zero for as5600. It applies a pre-coded duty cycle to keep the rotor fixed to a certain sector, and therefore can also be used to test the torque associated with variable duty cycle values. PID will then be applied to achieve a target torque, velocity, and perhaps even strength

[ESP32-S3 Field Oriented Control ](/esp32_code/x694_espidf_FOC): Not started yet! Will

# Resources Used

# Code Structure and Logic
In a motor controller algorithms, phases are turned on a certain order such that the generated magnetic field leads the rotor's magnetic field (made from permanent magnets). Because magnetic fields like to align, magnetic force (attraction between the poles of the rotor to the opposite pole of the stator electromagnet) causes the rotor to reorient itself so that the stator-rotor system is in its lowest energy (aka most stable state). By using this concept, we can make rotor spin by "commutating" the magnetic field of the stator so that its magnetic field leads that of the rotor's in the direction we would like to spin. 

## 6 Block Commutation
In six block commutation, only two phases of a motor are turned on at a time, meaning only two phases or wire are connected to a power supply rail (one ground, and one to the bus voltage or positive rail) at a time, while the remaining on is left floating. This leaves (3 2) *2 = 6 combinations of possible connection, (3 2) for the number of way to choose 2 items from a set of 3 distinct ones, and 2 for the number of permutations of a positive and ground connection. That makes each block 360°/6 = 60 degrees apart.

Torque = F•d•sin(ø), so we draw maximum power from a motor if the fields differ by 90 electrical degrees. However, the closest multiples of 60° to 90 are 60° and 120°, and the rotor and stator only making 90° in a brief second as the rotor sweeps from one block to the next. This is why 6 block commutation energy is inefficient and full of torque ripple. Regardless, it is the simplest commutation style, so that is what I started to implement here. I chose to make the leading angle 2 blocks (120°) so as that rotor-stator magnetic angle closes, the angle decreases towards 90° and in turn, increases torque.

<diagram>



## Difficulties
- Running i2c at 1MHz
- clockwise means hopping 2 blocks forward, backward is 5 blocks forward
## Peripherals Used
### MCPWM
### I2C
### ESP ROM

last updated 12/2026. WIP!
