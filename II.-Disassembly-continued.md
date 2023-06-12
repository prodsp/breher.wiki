We continued the disassembly of the old Brewie device. This Wiki page is a summary of the individual components.

# Valves
<img src="https://github.com/prodsp/breher/assets/116065782/a7516e80-3800-4ad3-aac7-7ae4eeca85ab" width="350" align="left" >
<img src="https://github.com/prodsp/breher/assets/116065782/9c38fcc9-116c-47f9-806e-77629f6a74e7" width="350" align="left" >
<img src="https://github.com/prodsp/breher/assets/116065782/b264aff0-9fb1-412e-b568-784f83bdc47a" width="350" align="left" >
<br clear="left"/>
This is a valve. A silicone tube is running through the plastic case. A TowerPro MG996R servo is squeezing a plastic spiral piece to the wall of the assembly, tightening the silicone tube. This way the flow of the water/worth is stopped.

## specs
* Weight: 55g
* Voltage: 4.8v / 6v
* Speed: 0.20sec/60deg (4.8v) - 0.16sec/60deg (6v)
* Torque: 9.4kg.cm (4.8v) - 11kg.cm (6v)
* Gear Material: Metal
* Gear Type: Digital
* Motor: Brushed
* Dimension: 40.7*19.7*42.9mm
* Temperature range: 0_ 55
* Servo Plug: JR (Fits JR and Futaba)
* Spline Count: 25

## pinout
* Red: 5V power input
* Brown: ground
* Yellow: 5V PWM control signal

control signal: 50Hz frequency sqare wave. The duty cycle of the square wave controls the position of the motor. The interface accepts duty cycles from 2.25% to 12.75%. If the duty cycles of the PWM is outside of this range, the device doesn't respond, doesn't move the motor.

* 3% duty cycle = valve opened
* 10% duty cycle = valve closed

The maximum current consumption of the motor is 1.5 A.
The internal metal gearing of this device allows us to close the valve by providing a 10% duty cycle PWM. Once it is closed, we disable the PWM signal. This way, the device doesn't draw current, yet maintains the closed position.

# Pumps
<img src="https://github.com/prodsp/breher/assets/116065782/b1f60e56-b9bb-481b-bc98-3142d6610906" width="350" align="left" >
The Topsflo TS5 15PV 12V pump is designed to operate on a 12V power supply. By regulating the current drawn from the power source, it is possible to control the flow rate of the water. The maximum flow rate is reached, when the current draw is 940mA. The pump doesn't operate below 70mA. At 100mA the water barely trickles.
<br clear="left"/>

# Heaters
These are Webo IT-228 1800 W, single coil radiant surface elements. There is one for each tank. They are slightly burnt, but operational.
<img src="https://github.com/prodsp/breher/assets/116065782/8e6ebbce-b63a-453c-b846-8f2fac44f9de" width="350" align="left" >
<br clear="left"/>
<img src="https://github.com/prodsp/breher/assets/116065782/c86304bd-9904-49d0-9f2f-bcd5c29021dd" width="350" align="left" >
<br clear="left"/>
<img src="https://github.com/prodsp/breher/assets/116065782/ebbcb9ca-da25-425e-abc3-dbfe4a2478cb" width="350" align="left" >
<br clear="left"/>

https://github.com/prodsp/breher/assets/116065782/94a479bf-456b-4efa-9e09-7a4d2efaf1e9

## pinout
* 2(2a): connect to 230V
* P1(1a): leave as is
* S(2b): connect to MCU GPIO
* H(1b): connect to MCU GPIO
* GND: connect to N

<img src="https://github.com/prodsp/breher/assets/116065782/feb48a36-e241-44e9-87b0-75f66062af34" width="400" align="left" >
<br clear="left"/>
<img src="https://github.com/prodsp/breher/assets/116065782/b62ae5f3-5b16-4b56-9cbf-bb963a207946" width="400" align="left" >
<br clear="left"/>

When the device is warm (above 50°C temperature), the H(1b) and S(2b) terminals are shorted. This is intended for useage of a "hot light". At room temperature the circuit is open.
If the temperature of the heating element reaches a maximum value, the terminals P1(1a) és 2(2a) will be open circuit.


# Solenoid
<img src="https://github.com/prodsp/breher/assets/116065782/eff78d33-7465-4026-81ef-276b4468ad85" width="250" align="left" >
To let the tap water in, there are two solenoids: FCS-180A3
CNKB plastic FCS-180A3 DC12V washing machine inlet water solenoid valve.
They operate at 12V. Normally closed, it takes 12V 420 mA to keep open.
1 solenoid is used to let water in to the tanks. The other is to flow water over the heat exchanger.
<br clear="left"/>

# Electronics
## power
<img src="https://github.com/prodsp/breher/assets/116065782/c562d528-f165-4eff-a109-bc8b1cf50292" width="250" align="left" >
<img src="https://github.com/prodsp/breher/assets/116065782/84eafd35-ce0c-4902-9c83-40457244e0fd" width="250" align="left" >
1 phase 230V 50Hz AC goes to a PCB. This PCB has a fuse, and some filtering circuit. This PCB distributes the 230V to the 2 heaters and to the AC DC converter. This converter is a Mean Well LRS-35-12. 12V 3A output. 2 solid state relays switch the 230V to the heaters.
<br clear="left"/>
<br clear="left"/>

## display
There is a custom carrier board for an olimex system on a module (SOM). The carrier board fuatures a realtime clock, battery, USB connector, connectors for the display, connectors for the pump/valve controller board. The SOM is probably running linux. The electronics for the display was faulty. There were a lot of worth residue on the connectors, and cables. I cleaned up the connectors, and PCB, turned it on, but the display itself was soaked.
<img src="https://github.com/prodsp/breher/assets/116065782/9f08ce8c-e2dc-4282-950e-03bcdcff5dd1" width="600" align="left" >
<br clear="left"/>
<img src="https://github.com/prodsp/breher/assets/116065782/2d7388da-d477-40e8-abad-b2421f92c9e9" width="600" align="left" >
<br clear="left"/>
<img src="https://github.com/prodsp/breher/assets/116065782/122c5745-c1e4-4ac0-be57-f1c7cd424d44" width="250" align="left" >
<img src="https://github.com/prodsp/breher/assets/116065782/e92d450d-e43c-45d9-bec7-dbcc742b8136" width="250" align="left" >
<br clear="left"/>
<br clear="left"/>






