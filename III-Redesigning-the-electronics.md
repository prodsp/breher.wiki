Since the original electronics were missing, soaked, faulty, we decided to replace it with our own design.
The process of designing the electronics include
* planning the power supplies, voltage levels, level shifters considering the power requirements of the individual components, as well as the whole system while normal operation,
* planning the amount, and types of sensors, actuators, considering the available and compatible software components,
* choosing the processing unit (e.g system on a module, custom PCB, MCU development board, Raspberry...)
* cabling: yes, there will be cables :)

# Requirements
* must re-use the existing mechanical/electro-mechanical parts, namely: pumps, valves, water inlet solenoid, heaters
* must include safety features, we deal with 230V and water, and metal parts
* must be able to run the whole brewing process automatically
* enough procesing power to host a linux operating system
* must be able to access the system from a smartphone
* measure temperature in both tanks
* measure electric current of the low voltage system
* measure electric current of both pumps
* able to switch pumps, heaters valves ON/OFF

# Design
![rendszerterv-elektronika drawio](https://github.com/prodsp/breher/assets/116065782/9a62c25a-197a-42ba-a324-68ef4828fe0a)
![image](https://github.com/prodsp/breher/assets/116065782/aab5abb9-ab9a-4a58-8ba5-e6681494605f)

The whole device is powered from a safety box. The safety box includes a Residual-current device (30mA), 2x 16A circuit brakers, a safety button.
The original Brewie metal case hosts the original power filter abd distribution PCB, which has a fuse. The heaters are connected to this PCB. The metal case also contains 2 solid state relays for switching the 230V operated heaters ON/OFF.
For safety reasons all other electronics will go to a separate box, called control box. This way, if something happens to the water piping, pumps, like a leak or something, the majority of the electronics are safe.

The low voltage components are placed in the control box. The control box has a 230V power plug socket with integrated EMI filters and fuse for additional filtering and safety. The 12V and 5V for the low voltage system are generated with 2 separate "off-the-shelf" AC/DC power bricks from Meanwell. The 12V power brick is reused from the original Brewie design. This is able to provide 12V 3A, which is sufficient to operate the two pumps (max 900 mA each), the solid state relays (150mA each), and the solenoid which lets the tap water in for cooling (420 mA). Totalling 2520 mA worst case.


# BOM
* [raspberry pi 4B 4GB](https://hu.farnell.com/raspberry-pi/rpi4-modbp-4gb/raspberry-pi-4-model-b-4gb/dp/3051887)
* [Grove - 16 Channel PWM Driver](https://hu.farnell.com/en-HU/seeed-studio/108020102/pwm-driver-board-arduino-board/dp/4007834?gclid=CjwKCAjw3ueiBhBmEiwA4BhspDHd7xL_gnyy1o3vNlX68-AjNM_Rgg-kp2YFoA2fMl2IOU7sEcKpMBoC7msQAvD_BwE&mckv=s_dc|pcrid|621709332401|plid||kword||match||slid||product|4007834|pgrid|141217317276|ptaid|aud-1752038818740:pla-501745352312|&CMP=KNC-GHU-GEN-SHOPPING-PLA&gross_price=true)
* [DFR0473 relay module](https://hu.farnell.com/dfrobot/dfr0473/digital-relay-module/dp/2946071)
* [DFR0759 I2C hub](https://hu.farnell.com/dfrobot/dfr0759/gravity-i2c-hub-module/dp/3769874?gclid=CjwKCAjw3ueiBhBmEiwA4BhspGwFqNMoud95b-TOxM4nMhZJ64syI8KA6wBSVVI1Caztq7wadkulhRoC270QAvD_BwE&mckv=s_dc|pcrid|604074635463|kword|dfr0759|match|p|plid||slid||product||pgrid|138143753176|ptaid|aud-1752038818740:kwd-1277058386307|&CMP=KNC-GHU-GEN-SKU-MDC-Others)
* [Filtered IEC Power Entry Module with Fuse, switch](https://hu.farnell.com/schurter/kmf1-1221-11/inlet-filter-iec-c14-kmf-2a/dp/2080415)
* [LRS-35-5 AC-DC converter, 5V 7A](https://hu.farnell.com/mean-well/lrs-35-5/power-supply-ac-dc-5v-7a/dp/2815989?gclid=CjwKCAjw3ueiBhBmEiwA4BhspAjonAp5DEJsGwhtr2F-oqXWbjjDC1nKu8-8fLZ89G8lc-hgoidjxBoCMpQQAvD_BwE&mckv=s_dc|pcrid|604275059507|kword|lrs%2035%205|match|p|plid||slid||product||pgrid|135628145497|ptaid|aud-1752038818740:kwd-446243021917|&CMP=KNC-GHU-GEN-SKU-MDC-Others)
* [SEN0291 DC current sensor](https://www.digikey.hu/hu/products/detail/dfrobot/SEN0291/10279750?s=N4IgTCBcDaIMoFEByAGMBOAjCAugXyA)
* [SEN0434 temperature sensor](https://www.digikey.hu/hu/products/detail/dfrobot/SEN0434/18069283?s=N4IgTCBcDaIMoFEByAGALAZjSAugXyA)
* [Digital Sensor Cable](https://hu.farnell.com/dfrobot/fit0011/digital-sensor-cable-10pack-arduino/dp/3517891?st=fit0011)
* [4Pin I2C/UART Sensor Cable](https://www.digikey.hu/hu/products/detail/dfrobot/FIT0773/14322642?s=N4IgTCBcDaIGIEkAqAGA7GgzCAugXyA)


# Improvements


Next we will discuss how we power up the system, and integrate the devices into our software environment.