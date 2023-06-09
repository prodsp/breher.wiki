We continued the disassembly of the old Brewie device. This Wiki page is a summary of the individual components.

# Valves
<img src="https://github.com/prodsp/breher/assets/116065782/a7516e80-3800-4ad3-aac7-7ae4eeca85ab" width="350" align="left" >
<img src="https://github.com/prodsp/breher/assets/116065782/9c38fcc9-116c-47f9-806e-77629f6a74e7" width="350" align="left" >
<img src="https://github.com/prodsp/breher/assets/116065782/b264aff0-9fb1-412e-b568-784f83bdc47a" width="350" align="left" >
<br clear="left"/>
This is a valve. A silicone tube is running through the plastic case. A TowerPro MG996R servo is squeezing a plastic spiral piece to the wall of the assembly, tightening the silicone tube. This way the flow of the water/worth is stopped.

## pinout:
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