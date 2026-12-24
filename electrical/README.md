<!--=========================== COLLAPSIBE SECTION ===========================-->
<!--=========================== COLLAPSIBE SECTION ===========================-->
<details>
   <summary> <h1><strong> Table of Contents</strong></h1> </summary>

- [Summary of Directories](#summary-of-directories)
- [Resources Used](#resources-used)
- [Introduction](#introduction)
- [Motor Characteristics](#motor-characteristics)
- [Designing the Electronic Speed Controller(s)](#designing-the-electronic-speed-controllers)
  - [ESC V0 (A Breadboard Prototype)](#esc-v0-a-breadboard-prototype)
  - [ESC V1](#esc-v1)
    - [First Time Designing with EasyEDA](#first-time-designing-with-easyeda)
    - [Features: Component Selection](#features-component-selection)
    - [Features: Component Placement Priorities Ranked](#features-component-placement-priorities-ranked)
    - [Features: Issues with ESC\_V1](#features-issues-with-esc_v1)
  - [ESC V2](#esc-v2)
    - [Features: Layer Stack up](#features-layer-stack-up)
    - [Features: Resolving ESC V1 Issues in ESC V2](#features-resolving-esc-v1-issues-in-esc-v2)
    - [MT6701 Breakout Board Upgrades!](#mt6701-breakout-board-upgrades)
    
</details>
<!--=========================== COLLAPSIBE SECTION ===========================-->
<!--=========================== COLLAPSIBE SECTION ===========================-->

# Summary of Directories
[ESC V0 Falstad Schematics](/electrical/ESC%20V0%20Falstad%20Schematics): stores the breadboard circuits I simulated on Falstad.com and then built 

[ESC V1](/electrical/ESC%20V1/): stores the Gerber file I made of my first version of ESC

[ESC V2](/electrical/ESC%20V2/): stores the Gerber files I made of my second version of ESC. It involves 2 4 layer boards (top one referred to as deck1, bottom one referred to as deck2), stacked together and connected via pin headers. Also contains the Gerber files for my custom MT6701/AS5600 breakout board, compatible with breadboards and has pads for direct wire soldering

[x694_PCB_Schematics](/electrical/x694_PCB_Schematics/): stores the 2d EasyEDA schematics of all the PCBs I made for this project, including:
- ESC V1 (v1 schematics)
- ESC V2 (Deck1, Deck2, MT6701 Breakout)


# Resources Used
- [Aaron Danner's Transistor playlist](https://www.youtube.com/watch?v=HxfoFFK_zBc&list=PLXb3r5ny8_1X7Ph5vivwAmILwI42OVv94) (to learn AC signal analysis and Transistor configurations)
- MIT's OpenCourseWare
    - 6.002 taught by Anant Agarwal (to learn basic electronics)
    - 6.622 Power Electronics taught by David Perrault (I learned the theory behind Power electronics and buck, boost, and buck boost converters)
- [Robert Ferranec](https://www.youtube.com/@RobertFeranec) (PCB Layout, return and displacement currents, decoupling capacitors, etc.)
-  [Texas Instruments](https://www.youtube.com/@TexasInstruments)
- [Jantzen Lee](https://www.youtube.com/playlist?list=PLaBr_WzeIAixidGwqfcrQlwKZX4RZ2E7D) (learn about halfbridges and 3 commutation types: 6 block, 12 block, and Field Oriented C ontrol)
<!-- INSErT WATCHED VIDEOS IN HERE -->




# Introduction
Up until October 2025, I was focused only on creating the physical motor. However, when it became time to control it, I realized that reliable electric speed controllers (ESCs) came at around $30 to $70 each - just as costly as my custom motor!

With these prices, I wanted more than a motor controller; I'd rather learn something lasting and meaningful. Starting in November 2024, I designed my own ESC:
<!-- I’d always wanted to learn something new with the starter kit my parents purchased for me. I watched lessons and the playlist series of ELEC 110 and 220, taught by Joe Gryniuk at Lake Washington Technical College, and followed along with the corresponding textbook “Introduction to Electronics“ on train rides and spare time.  -->





# Motor Characteristics
I started by finding values to represent each motor coil in a circuit.  
First, I measured the resistance for each winding of my motor using the ohmmeter on my MM450.  
<img src="README_images/CharacterizingAssembledMotor/gsheets_phaseResistances.png" alt="Phase resistance calculations " height="300">

Next, I estimated my motor phase inductances, as the time constant of my windings affected how fast I could switch my MOSFETs (and run PWM). If the motor phase time constant was much smaller than my MOSFET switching speed, I couldn't maintain steady phase currents.

<details>
<summary>
</summary>
</details>
Without an LCR meter, I researched other ways to measure inductances. Here was my solution:
<!-- consider usingng footnotes to cite osurces -->
1.  Design a voltage controlled current source and class A amplifier using 2N222 BJT transistors
2. input a pseudo-sinusoidal wave form using ESP32's Digital to Analog Converter at the highest frequency possible.
3. Measure the voltage across 2 phases
 - since the pseudo AC signal's frequency was *very* small, I measured voltage across 2 phases at a time
4. repeat, but measure the current this time
5. calculate impedance, and use it to determine the inductor's reactance (since the phase resistances were already known)
 <!-- Aaron’s Damer transistors playlist, as well as the node-analysis methods from 6.002 lectures by Anant Agarwhal.   -->

This was the circuit schematic for my voltage AC-source.  

<img src="README_images/ESC_v0_falstad/falstad_winding_inductrance_test_with_darlington_amplifier.png" alt="my darlington amplifier circuit on Falstad.com" height="400">

<img src="README_images/CharacterizingAssembledMotor/LR_circuit_derivation.png" alt="Solving for inductances in LR circuit " height="300"><img src="README_images/CharacterizingAssembledMotor/bjt_voltage_amplifier_calculations.png" alt="Solving for DC biasing resistors for a darlington voltage amplification circuit" height="300">

<img src="README_images/CharacterizingAssembledMotor/gsheets_phaseInductances.png" alt="Phase inductance calculations done on google sheets" height="200">




Finally, I modeled my motor phases using these values in a Falstad sub-circuit, and then on my breadboard.

<img src="README_images/ESC_v0_falstad/falstad_subcircuit_motor_phases.png" alt="how I modeled my motor phases in falstad" height="200"> 
<img src="README_images/ESC_v0_falstad/falstad_subcircuit_motor_symbol.png" alt="how I represented my motor phases in falstad" height="200">

After I build ESC v0 (see [ESC V0 (A Breadboard Prototype)](#esc-v0-a-breadboard-prototype)), testing indicated my motor was unacceptably weak (D-). Granted, I was running it 7V lower than the planned operation. Regardless, I aimed to boost it, much, much higher.

Research and regents physics taught me that the magnetic field of a round solenoid scaled with current and copper winding density (B = µ₀*N* I/ℓ).
 Design constraints limited me to a non-ferromagnetic core (and instead 3D filament like PETG), and it wouldn't be an efficient use of time to rebuild. Besides, my motor coils can only expand inward (to obey the motor size constraint), which would reduce my rotor radius (and therefore, torque)

There doesn't exist a world where my windings can be called circular, but *if* there was one, I could only afford to raise my current
Since my motor casing was practically finalized then, I did. By Ohms law, I would achieve it by raising my motor bus voltage to around 24V. Consequently, at stall, motor current would peak at around 24V/ 22 ≈ 1A (for 2 active phases). I was worried about the overheating my motor, so I'll limit the current to 800mA continuous at normal operation.

Using ChatGPT as a calculator, I this would leave my motor at 57℃ in 3 minutes 20 seconds, a bit longer than the average FRC match with time to spare.

<img src="README_images//ESC_v0_falstad/GPT_on_Thermal_Characteristics.png" alt="Image of Chat GPT’s response to the amount of current I should run to sustain temperatures below 57 degrees F" height="300">























# Designing the Electronic Speed Controller(s)
## ESC V0 (A Breadboard Prototype)
This my final breadboard prototype circuit schematic. The main difference between this and my intended PCB design are the bootstrap circuits for my high-side MOSFET, which acted in place of MOSFET gate drivers. I built this circuit, ran it, and reached motor speeds of 800+rpm using 6-step commutation. 

<img src="README_images/ESC_v0_falstad/falstad_breadboard_prototype_schematic.png" alt="My full breadboard motor controller circuit in falstad" height="500">  
<img src="README_images/ESC_v0_falstad/breadboard_build.png" alt="Full breadboard circuit build with Arduino kit of parts from Falstad circuit  " height="500">  


 In this test video of [Stalls_on_touch](https://drive.google.com/file/d/1jOZRRTtnkDmA1HEMrV3pi_TpqVxhTH0C/view?usp=sharing), the motor spins to its maximum speed of around 600RPM, until the commutation was too fast for the rotor to keep up towards the last few seconds (There was no sensor feedback code implemented yet; in fact the motor didn't have a sensor at all)
- [Same Video here](/electrical/README_images/ESC_v0_falstad/breadboard_esc_joystick.mov)
<!-- img 0140 -->


<br>
<br>
<br>
<br>

## ESC V1
<img src="README_images/ESC_v1/motor_controller_blockDiagram.png" alt="Almost finished block diagram of my motor " height="500">



<!--=========================== COLLAPSIBE SECTION ===========================-->
<!--=========================== COLLAPSIBE SECTION ===========================-->
<details>
   <summary> <h3><strong> Attempting to create Boost converter w/ feedback Control Loop</strong></h1> </summary>
    <!-- NEED BROKEN LINE HERE -->
    I wanted to design my own boost and buck converter module as well, after being inspired from watching MIT’s Open Courseware 6.022 Power electronics series; however, I struggled to implement a feedback system for a stable output voltage.  
    Show below is my basic 555 astable implementation for a boost converter:  
    <img src="README_images/555_Timer_Ideas/falstad_subcircuit_boostConverterNoFeedback.png" alt="basic model of my boost coverter in falstad" height="400">
    <br>
    My thought process was this: a logic or feedback system could be made either by programming a microcontroller to take input and give output, or it could automatically be regulated by hardware. I didn’t want to use multiple microcontrollers, and I thought creating feedback systems with hardware was more elegant than programming, so I attempted to manipulate the voltage of the CTRL pin on the 555 timer (used in an astable output configuration). the core Integrated chip(IC) that provided the necessary switching logic. I first attempted to look for a mathematical relationship between the duty cycle and the CTRL pin voltage.  
    <img src="README_images/555_Timer_Ideas/notebook_boostConverter_page1.png" alt="Page 1 of my notebook on boost converters with 555 timer" height="500">
    <img src="README_images/555_Timer_Ideas/notebook_boostConverter_page2.png" alt="Page 2 of my notebook on boost converters with 555 timer" height="500">
    <img src="README_images/555_Timer_Ideas/notebook_boostConverter_page3.png" alt="Page 3 of my notebook on boost converters with 555 timer" height="500">
    <br>
    Graphing showed me a direct (almost linear) relationship between the duty cycle and , which I hoped I could utilize through some feedback network.   
    <img src="README_images/555_Timer_Ideas/notebook_desmos_V_ctrl_vs_Duty.png" alt="Desmos graph of the equation I derived in the notebook" height="300">
    <br>
    So, I tried a 2 stage-implementation of my solution. The vertical switch would be closed, and the horizontal one would be open. Stage one has an Op-Amp with unity gain to act as a buffer (switch open in the circuit) so I drew negligible current from the voltage divider (which brought down the voltage to a ratio I hoped to keep constant). Stage 2 compared the output of the buffer to a potentiometer, which I would use to adjust the setpoint voltage.
    <img src="README_images/555_Timer_Ideas/falstad_subcircuit_boostConverterBadFeedbackLoop.png" alt="model of my boost converter with my 2 stage op-amp for feedback idea in falstad" height="500">
    <br>
    However, it had many problems- my intuition wasn't correct.
    Falstad showed that the circuit didn’t work as I predicted: adjustments would often change the 555 switching duty cycle and switching frequency. If I want to design one, I needed to designed it more rigoruously using math. So, I decided to buy the converters online, and book this sub-project for a future investigation.
</details>
<!--=========================== COLLAPSIBE SECTION ===========================-->
<!--=========================== COLLAPSIBE SECTION ===========================-->




### First Time Designing with EasyEDA
<!-- From watching motor control algorithms, such as Field-Oriented Control (FOC) by Texas Instruments and also Janteen Lee’s series on FOC,  -->
<!-- While most modern BLDC motors run with 20kHz PWM frequency, I chose to use 16kHz because: 1) it was barely within my audio hearing range, and 2) I wanted to use ESP32’s ADC to read the measurements. For my first PCB, I’ve decided to sample with the ADC at 16kHz as well, so that I my measurements are always timed with the gate switching Using 16kHz allows me to attempt higher sampling frequencies in the future, such as 64kHz across 2 channels, totaling to 128kHz, which was about the limit of Espressif’s recommended ESP32 ADC reading speed. -->

After testing my ESC_V0, both on Falstad Simulation and on a breadboard, I recreated the schematic on EasyEDA, this time only with more suitable components. 
Watching a lot of PCB advice layout tutorials really scared me into thinking that at the speeds my controller is operating at, every parasitic effect was at 100% employment-- everything possible noise source was out to get me and ruin my PCB. Moreover, I heard cautionary tales of how routing in all layers could ruin PCBs and return currents, and displacement currents. There were big boy words I didn't fully understand yet, so I stuck to some basic rules for my first PCB:
1. Route signals and nets on top and bottom layers only (L1 and L4), with ground in the inner 2 planes
2. Use components the size of 0603 and bigger wherever possible for easy soldering
3. Add a couple of mils to all EasyEDA Design Rules to be on the extra safe side
4. No via in pads
5. Use the ESP32_Development kit
6. Use COTS Buck and Boost Converter
7. Use protection devices like Transient Voltage Suppressor (TVS) Diodes, snubber circuits, and fuses where possible.

 I have settled on a preferred component placement to minimize inductance and cross-talk across signals on my PCB. Below are the footprints as well as a 3D-model rendition of my current part placement.  
<img src="README_images/ESC_v1/v1_first_componentLayout.png" alt="Image of my component layout in EasyEDA" height="550"> <img src="README_images/ESC_v1/v1_first_componentLayout_3D.png" alt="Image of the 3D view of my component layout in EasyEDA" height="350">

This layout was my first idea of a layout. Some might call me a genius for this one.

Three seconds into wiring routing my traces, I realized <!-- after placing 100% of the compoennets t -->my CSA output traces were 1.5", all while being surrounded by EMI-emitting switching components. It was the equivalent of routing the trace through a war zone. I had to redo my layout and prioritize the analog signal, ending up with this new layout below:


<!-- IMAGES   -->
<img src="README_images/ESC_v1/pcb_v1_top.png" alt=" PCB Layout of my ESC V1 on EasyEDA" height="400"><img src="README_images/ESC_v1/pcb_v1_top_3d.png" alt="SUPER COOL 3D view of my ESC_v0 in EasyEDA. The ESP32 Development board is at the center, connected to the custom PCB through hidden pin headers. Buck and Buck-Boost ocnverter baards hang off the edge of the PCB " height="400">

In all honesty, I had a lot of fun laying out both the ESC_v0 and v1 PCBs. Squeezing every mil of space available and conencting traces was like playing an upgraded versiono of the app Flow Free. Besides, the color scheme was very pretty. 

I chose to use JLCPCB's JLCO4161H-3313 stack-up, because the prepreg between layers L1 and L2, as well as L3 and L4, was 1/10 mm. which increases the capacitance between those layers and reduces loop inductance. At this point, I didn't really understand why it helped, but it was recommended, so I did it anyway. After visually checking the Gerber file, ensuring I had as big of traces as possible and as many vias as I could reasonably fit, I sent it off for it to be manufactured by JLCPCB.

<img src="README_images/ESC_v1/x694_pcb_v1_no_bkgd.png" alt="Maufactured " height="500">

Using a soldering iron, at 250°C, I soldered all components except for the TVS2200DRVR, the surge protection diodes, came in a 6-pin WSON (DRV) footprint (2mm x 2mm), which was imposible ot solder with the soldering iron. I had to purchase a hot air rework station to solder it. 

When I was conducting preliminary tests with voltmeters, I realized I made a mistake on my schematic. The 11.5V net, which I used as the gate driver MOSFET gate drive voltage, was mistakenly connected to the output of the buck converter, meaning the voltage at my ESP32 development board Vin pin was 11.5V, near the upper limit of the LDO's maximum ratings. 
Luckily, I had spammed a lot of 0Ω jumper resistors, so I was able to disconnect nets and rewire them with 18AWG wires. The final version is also shown below.

<img src="README_images/ESC_v1/buck_producing_not_5v.png" alt="Image of my V1 ESC showing  that the output of the buck converter connects to the 11.5V net instad of the 5V net. " height="400"><img src="README_images/ESC_v1/pcb_v1_3d.png" alt="Wiring Diagram to correct the wiring mistake" height="300">
<img src="README_images/ESC_v1/esc_v1_assembled.png" alt="Completely assembled ESC V1" height="600">

### Features: Component Selection
My motor controller uses:
1. MOSFETs: 3 half-bridge configuration, one half-bridge for each phase
    1.  I scrapped parts from FRC motor controllers (specifically Spark maxes), to salvage PSMN1R0-30YLD enhancement-mode MOSFETs. It felt amazing to use something from a commercial product in my design
    2.  typical Arduino kit LEDs to help with debugging and visualizing phase activation
    3.  2 or three Decoupling Capacitors (1uF) per each phase that between the power bus and ground to supply instant current
    4.  Gate Driver (UCC27714DRs) that would quickly charge gate capacitances to achieve sharp nanosecond MOSFET turn on/off times
        1.  I used the TI's application note's recommended diodes for its low junction capacitance (which meant quicker bootstrap capacitor charge times when the diodes transition from a forward to reverse voltage states).
2. MOSFET Protection: Since these MOSFETs had a maximum drain-source voltage of 30V, and the motor windings were inductors that could produce voltage transients when the MOSFETs turned off, I added RC snubber circuits to protect each MOSFET. As a second layer of protection, a Transient Voltage Suppressor (TVS) Diodes -the TVS2200DRVR-- were placed parallel to the snubber, and clamped the drain-source voltage at 30V. However. its reverse standoff voltage (Vrwm) was 22V, therefore limiting my power bus to 22V.
   1. Without a high resolution and bandwidth oscilloscope, I couldn't empirically determine the inductance of my PCB that I'm designing, so I used Chat-GPT to guess the resistance and capacitance values to use. I erred on the side of caution, and use a larger capacitance (so it can hold more charge from inductive kickback per increase in voltage) and an arbitrarily big resistance (so more of the inductor's current is converted to heat)

3. Current Detection Circuit: Shunt current sense resistors in-line with motor phases paired with current sense amplifiers (CSAs) for current feedback. I chose the INA240A2 CSA for TI's brand name, detailed data sheet, and awesome video and paper documentation.
   1. Kirchhoff's Current Law will determine the current in the third phase
4. An off-the-shelf buck-boost converter, converting 12V battery to 22V output, adjustable by a trim-potentiometer
5. An off the shelf buck-converter (the LM2596) supplying 5V
    - The onboard Low Dropout Regulator (LDO) converted 5V to 3.3V for my ESP32, its I2C and AS5600 encoder operation, and potentiometer for analog signal to Gate Drivers.
6. 2 paralleled PTC resettable fuses on the power bus, capable of carrying 700mA each before tripping, for overcurrent protection

### Features: Component Placement Priorities Ranked
1. TVS Diodes closest to MOSFET Drain and source: I learned that the oxide layer that formed the gate capacitance in some MOSFETs were extremely delicate, so the protection circuitry had to be extremely close to minimizes the response time to transients
2. snubber circuits close to MOSFET Drain and Source
3. Half-bridge decoupling capacitor as close as possible to the high-side MOSFET Drain: Reduces trace inductance from MOSFET to power bus, reducing switching noise that enters the bus from the MOSFET
4. Analog output of the CSA continuously flanked by ground traces ground plane and: Gives low impedance copper for return current of signals, as well as removes noise
5. Phases can easily be identified, and comes in groups.

### Features: Issues with ESC_V1
By the time I tested and successfully ran my 6 Block commutation code on my ESC V1 setup, I had found many issues with my current board.
<!-- =========================== -->
<details>
<summary> <strong><em>Short Falls of ESC V1: </em></strong> </summary>
<!-- <summary> The issues presented in [Issues with ESC\_V1](#issues-with-esc_v1) were resolved in their corresponding bullets point below </summary> -->

<ol>
<li>Low Stall Torque: The stall torque at 20V, although much better than my v0 breadboard prototype, wasn't strong enough for me. It took a little effort, but I could easily overwhelm the motor and spin it in the opposite direction.</li>
<li>TVS Diodes: The TVS diode, as well as the MOSFETS, were simply intrinsically weak. I chose the TVS2200DRVR because it has the highest reverse standoff voltage while having a peak clamp at 28V, which was barely under the 30V drain-source maximum rating of the scrapped MOSFETs, but it could only stand up to 22V to 23V without activating all the time. I even burned a TVS diode once by setting the power bus voltage to 24V for a mere 5 seconds.</li>
     <ul>
     <li> As I later figured out, motors like the REV Neo v1.1 (which the Spark Max was designed for) used less resistive windings and a larger diameter/cross--sectional area wire for their motor windings. As such, they attained larger currents in return for a lower turn density and bus voltage. </li> 
     <li> My motor had a relatively high winding resistance in exchange for a higher turn density, so my current was limited by my input voltage. </li> 
     </ul>
<li>Size: The PCB, along with the side buck and buck-boost converter attachments, took up too much space.  </li>
<li>Ugly: The board was ugly.</li>
<li>Spark Max idea: I was thinking about making a motor controller that looked like a Spark Max, and found the idea very appealing. However, this PCB wasn't anything like it. </li>
<li>Non-linear ADC: I learned how the ESP32 Analog to Digital Converter (ADC) wasn't perfect - the center of its linear range was at around 1.35V, instead of the 3.3V/2 = 1.65V that I assumed. That means that ESC V1 wasn't maximally utilizing the ADC, and achieving the most accurate signals</li>
<ul>
  <li> On another note, I used a shunt resistor of 25mΩ inline in series with the motor phases. At a stall current of 1A and with my CSA's gain of 50, the ESP32's ADC shunt voltage pins would experience voltage fluctuation of:</li>
  <ul>
    <li>⇒ gain * Voltage = gain* (Current * resistance) = 50 * ±1A *25mΩ = ±1.25V</li>
    <li>⇒ 1.65V±1.25V = 1.4V to 2.9V</li>
  </ul>
</ul>

<ul>
  <li>However, if I were to use 12 Block commutation, where one phase supplies current and the other 2 sink it, the voltage fluctuation would be:</li>
  <ul>
    <li>⇒ gain* Voltage = gain* (Current * resistance) = 50 * ±4/3 A *25mΩ = ±1.66V</li>
    <li>⇒ 1.65V±1.66V = 0.99V to 3.31V, which is most definitely in the non-linear range of the ADC</li>
  </ul>
</ul>

<li>Spain Potentiometer: The Spain potentiometer and the knob became very irritating to use for no reason. it stuck out like sore thumb </li>

</ol>
</details>

<br>
<br>
<br>
<br>

## ESC V2
I decided to make ***ESC_v2***, a new iteration of the motor controller, to improve from the first version.
Following a similar setup used in a Spark max controller, I stacked two 4-layer boards with pin headers for signal connections. The top board is called Deck1, and the bottom board is Deck2. Both boards use JLCPCB's JLCO4161H-3313 stack up.

### Features: Layer Stack up
<img src="README_images/ESC_v1/jlc_3313_board.png" alt="JLCO4161H-3313 stack up Heights" height="400">

$\color{cyan}\text{Deck1 stack up: Logic}$
1. L1: Logic circuits and Sensitive Circuitry
   -TPS54302 Buck Converter for 12V to 3.3V
   - ESP32-S3 Chip with Cleared surrounding for antenna
   - Reset Button to reset ESP32-S3
   - Spark Max MODE button
   - Spark Max DEBUG LEDs
   - USBC Female port (for ESP32-s3 flashing)
   - Ground Copper Pour
2. L2: Ground Plane + USB2.0 Coplanar Differential Signal
3. L3: Ground Plane
4. L4: Miscellaneous Components
   - Screw terminals For I2C and IOMUX high speed SPI pins
   - 5V or 12V selectable jumper resistor input to 3.3V LDO
   - Trim Pots for tuning future PID or control constants
   -  Pin Headers for 12V Battery wiring and gate signal
   -  BT button for flashing ESP32-S3
   -  3.3V Power Copper Pour
  
<img src="README_images/ESC_v2/deck1_top.png" alt="Deck1 PCB L1" height="500">
<img src="README_images/ESC_v2/deck1_bottom.png" alt="Deck1 PCB L4" height="500">
<br>

$\color{cyan}\text{Deck2 stack up: Power and Current}$
1. L1: High power circuitry
   -  CSA with Current sense resistors
   -  Half bridge MOSFET for 3 half-bridges
   -  snubber circuits
   -  TVS protection diodes
   -  power decoupling capacitors
   -  Boost Converter half bridge and inductor
   -  (Motor) 30V Bus voltage copper pour
2. L2: Ground Plane
3. L3: Ground Plane
4. L4: Sensitive Low Power Circuitry
   - MOSFET Gate drivers (UCC27714DR) 
     - Bootstrap diodes and capacitors
   - LM5122 Boost Converter IC 
   - 3.3V Linear Dropout regulators
   - Microcontroller half-bridge signal routing
   - Ground Copper Pour
<img src="README_images/ESC_v2/deck2_top.png" alt="Deck1 PCB L1" height="500">
<img src="README_images/ESC_v2/deck2_bottom.png" alt="Deck1 PCB L4" height="500">
  
### Features: Resolving ESC V1 Issues in ESC V2
<details>
<summary> <strong><em>V1 issues were resolved in their corresponding bullets point: </em></strong> </summary>
<!-- <summary> The issues presented in [Issues with ESC\_V1](#issues-with-esc_v1) were resolved in their corresponding bullets point below </summary> -->

<ol>
<li>Low Stall Torque: Upgraded the power bus voltage to 30V.</li>
<li>TVS Diodes: Chose more resilient TVS diodes and MOSFETs by selecting for 50V+ Maximum V_ds </li>
     <ul>
     <li> I chose SP60N13GDP8, a 2-MOSFET-in-1 package with a maximum V_DS of 60V. </li> 
     <li> The complementary TVS diode was the CJSMBJ36A, which starts clamping at a 44V breakdown voltage, and clamps voltage spikes to 57.5V, well under the 60V V_ds maximum of the MOSFET. </li> 
     </ul>
<li>Size: designed boards to be more dense and compact, utilizing more 0402 and 0603 compoenents instead 0805 or 0612. </li>
<li>Ugly: Created onboard boost and buck converters , but using Integrated Circuit(IC) chips this time to reduce complexity. Fewer bulging wires made the board more appealing.</li>
<li>Spark Max idea: designed boards to fit into a Spark-max like casing </li>
<li>Non-linear ADC: Adjusted the reference voltage of the INA240A50 CSA to 1.35V, and accommodated the shunt resistor by lowering its resitance to 20mΩ instead. </li>
<li>Spain Potentiometer: Replaced potentiometer with a temporary larger ands stronger one, and remove it later (because real Spark maxes don't have rotary knobs) </li>

</ol>
</details>

<!-- Other things I tried out in V2
These are the 3D models of my CAD! -->

<details>
<summary> <strong><em> Other wiring and physical differences: </em></strong> </summary>

  <ol>
  <li>No Split Ground Plane: in v1, L2 has a signal ground, while L3 had a power ground, both of which I shorted with a single jumper wire out of fear for contaminating signal current with return current. </li>
  <ul><li>In V2, I learned to stitch both ground planes together with vias so that signal return current doesn't cross high power motor current, and I'm testing it out here.
  </li></ul>

  <li> DFM Check- I checked my PCB layout using JLCPCB's Design for Manufacturing (DFM) in V2, avoiding thin and weak solder mask bridges, tiny through holes technology (THT) holes, traces too close to exposed pads, and more
  </li>
  <li> USB differential pair - I was making USB2.0 adapters concurrently when designing the PCB, so I learned a lot about:
  <ul>
    <li> routing differential pairs, sizing and spacing them using tools like JLCPCB's impedance calculator </li>
    <li> why equal length matching help but isn't always strictly necessary. </li>
    <li> how and why faster signal rise times (and there) require tight differential pair length tolerances. </li> 
    <li> Keeping signal traces adjacent to ground traces and planes, as well as thinking about displacement and return currents to allow USB 2.0 speeds. </li> 
  </ul>
  </li>

   <li> Using ESP32-S3 WROOM Chip instead of a development board for better baord integration and more placement control </li>
    <li> Special QR Codes to this project's README.md page and another high tech link :> </li>
  <li> Pin towers - Using pin headers with corresponding adjacent ground Pin headers to send signals between boards. </li>

</ol>
</details>
These are the 3D models of my CAD:

<img src="README_images/ESC_v2/deck12_top_3d.png" alt="Deck1 PCB L1" height="200">
<img src="README_images/ESC_v2/deck1_btm_3d.png" alt="Deck1 PCB L1" height="200">
 <img src="README_images/ESC_v2/deck2_btm_3d.png" alt="Deck1 PCB L1" height="200">

### MT6701 Breakout Board Upgrades!
I also created breakout boards so I can transition from using the AS56000 encoders to the MT6701 encoder, which allows for faster polling via SPI in addition to I2C.

<img src="README_images/ESC_v2/mt6701_btm.png" alt="Deck1 PCB L1" height="200"> <img src="README_images/ESC_v2/mt6701_top.png" alt="Deck1 PCB L1" height="200">
<img src="README_images/ESC_v2/mt6701_3d.png" alt="Deck1 PCB L1" height="200">


After ordering the boards, I ordered them on JLCPCB and their corresponding parts, totaling to under $80 total. They will soon be soldered with components!

To be continued...
Last Edited 11/19/2026