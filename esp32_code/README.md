# Code Structure and Logic
In a motor controller algorithms, phases are turned on a certain order such that the generated magnetic field leads the rotor's magnetic field (made from permanent magnets). Because magnetic fields like to align, magnetic force (attraction between the poles of the rotor to the opposite pole of the stator electromagnet) causes the rotor to reorient itself so that the stator-rotor system is in its lowest energy (aka most stable state). By using this concept, we can make rotor spin by "commutating" the magnetic field of the stator so that its magnetic field leads that of the rotor's in the direction we would like to spin. 

## 6 Block Commutation
In six block commutation, only two phases of a motor are turned on at a time, meaning only two phases or wire are connected to a power supply rail (one ground, and one to the bus voltage or positive rail) at a time, while the remaining on is left floating. This leaves (3 2) *2 = 6 combinations of possible connection, (3 2) for the number of way to choose 2 items from a set of 3 distinct ones, and 2 for the number of permutations of a positive and ground connection. That makes each block 360°/6 = 60 degrees apart.

Torque = F•d•sin(ø), so we draw maximum power from a motor if the fields differ by 90 electrical degrees. However, the closest multiples of 60° to 90 are 60° and 120°, and the rotor and stator only making 90° in a brief second as the rotor sweeps from one block to the next. This is why 6 block commutation energy is inefficient and full of torque ripple. Regardless, it is the simplest commutation style, so that is what I started to implement here. I chose to make the leading angle 2 blocks (120°) so as that rotor-stator magnetic angle closes, the angle decreases towards 90° and in turn, increases torque.



## Difficulties
- Running i2c at 1MHz
- clockwise means hopping 2 blocks forward, backward is 5 blocks forward
## Peripherals Used
### MCPWM
### I2C
### ESP ROM

last updated 12/2026. WIP!
