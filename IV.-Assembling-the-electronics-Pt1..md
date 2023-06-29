We mounted the components to a board for easy proof of concept prototyping.

<img src="https://github.com/prodsp/breher/assets/116065782/d8d01b11-c57f-42e4-97c1-208fbda45b8f" width="600" align="left" >
<br clear="left"/>
<img src="https://github.com/prodsp/breher/assets/116065782/6eee29da-267f-40a5-b712-29f2a0ad49d0" width="600" align="left" >
<br clear="left"/>

We provide the 5V and 12V via 2 lab PSU. 5V goes throug a power sensor, so we can monitor the power of the raspberry and valves. 1-1 switched 12V goes through 1-1 power sensors, so we can monitor the power of the individual pumps, this way get some info about the water levels while pumping.
The heaters and solenoid are not connected yet.
The unconnected cables go to the breher metal case, where there is a I2C hub, as well as terminals for the pumps. The temperature sensors, and PWM module are connected to the hub.

After booting the raspberry with a fresh Raspberry Pi OS, we should be able to access these devices via GPIO, I2C.

# Accessing GPIOs
We use the [sysfs interface](https://www.kernel.org/doc/Documentation/gpio/sysfs.txt). We can simply read/write files to access GPIOs. Export the desired GPIO pin to have the corresponding file system handles:
```
echo "16" > /sys/class/gpio/export
```
Set the GPIO pin to output:
```
echo "out" > /sys/class/gpio/gpio16/direction
```
Set the state of the pin to high:
```
echo "1" > /sys/class/gpio/gpio16/value
```
or low:
```
echo "0" > /sys/class/gpio/gpio16/value
```
We implemented a [C++ class](https://github.com/prodsp/breher/blob/main/breherConsole/gpio.cpp) that does the same job.

# Accessing INA219 current sensor
Accessing the INA219 via I2C requires more tweeking. The linux kernel has driver for it by default. We just have to tell the kernel, where are the devices: which I2C bus, which I2C address. For this we should modify the device tree. The device tree basically is a description for the linux about the available hardware components in the system, and there topology, capabilities. Linux uses this information to enumerate devices, load the appropriate kernel modules, etc.
The device tree starts as a text file, or multiple text files (.dts, .dtsi), and a device tree compiler (dtc for short). We use the dtc to compile the device tree sources, and we will have a device tree binary, or device tree blob (.dtb). The raspberry pi os has device tree blobs for every type of raspbery, and the appropriate one will load at startup. We can tweak the already compiled device tree, by adding device tree overlays. Loading a device tree overlay will modify certain parts of the device tree by keeping other parts unchanged. It is also possible to decompile the .dtb, and get the sources, modify them, and recompile to get the .dtb once again.

After enabling the ARM I2C interface on the raspberry OS, we decompiled the RPI4 device tree blob:
```
cp /boot/bcm2711-rpi-4-b.dtb ~
dtc -I dtb -O dts -o ~/bcm2711-rpi-4-b.dts ~/bcm2711-rpi-4-b.dtb
```
now we have a file bcm2711-rpi-4-b.dts, that looks like this:
```
/dts-v1/;

/memreserve/	0x0000000000000000 0x0000000000001000;
/ {
	compatible = "raspberrypi,4-model-b\0brcm,bcm2711";
	model = "Raspberry Pi 4 Model B";
	#address-cells = <0x02>;
	#size-cells = <0x01>;
	interrupt-parent = <0x01>;

	aliases {
		serial0 = "/soc/serial@7e215040";
		serial1 = "/soc/serial@7e201000";
		emmc2bus = "/emmc2bus";
		ethernet0 = "/scb/ethernet@7d580000";
		pcie0 = "/scb/pcie@7d500000";
		blconfig = "/reserved-memory/nvram@0";
		blpubkey = "/reserved-memory/nvram@1";
		bluetooth = "/soc/serial@7e201000/bluetooth";
		aux = "/soc/aux@7e215000";
		sound = "/soc/sound";
...
```

We need to modify the .dst file, search for ARM I2C bus in the device tree: i2c@7e804000
it looks like this:
```
i2c@7e804000 {
	compatible = "brcm,bcm2711-i2c\0brcm,bcm2835-i2c";
	reg = <0x7e804000 0x1000>;
	interrupts = <0x00 0x75 0x04>;
	clocks = <0x08 0x14>;
	#address-cells = <0x01>;
	#size-cells = <0x00>;
	status = "disabled";
	pinctrl-names = "default";
	pinctrl-0 = <0x15>;
	clock-frequency = <0x186a0>;
	phandle = <0x48>;
};
```
We should add the 3 INA219 instance here, specifing the I2C addresses too. It should look like [this](https://github.com/prodsp/breher/blob/main/rpi_dts/bcm2711-rpi-4-b.dts):
```
i2c@7e804000 {
	compatible = "brcm,bcm2711-i2c\0brcm,bcm2835-i2c";
	reg = <0x7e804000 0x1000>;
	interrupts = <0x00 0x75 0x04>;
	clocks = <0x08 0x14>;
	#address-cells = <0x01>;
	#size-cells = <0x00>;
	status = "disabled";
	pinctrl-names = "default";
	pinctrl-0 = <0x15>;
	clock-frequency = <0x186a0>;
	phandle = <0x48>;

	ina219@41{
		compatible = "ti,ina219";
		reg = <0x41>;
	}; 
	ina219@44{
		compatible = "ti,ina219";
		reg = <0x44>;
	}; 
	ina219@45{
		compatible = "ti,ina219";
		reg = <0x45>;
	}; 
};
```

Now we need to compile the device tree to get the device tree blob, and replace the original one:
```
dtc -I dts -O dtb -o ~/bcm2711-rpi-4-b.dtb ~/bcm2711-rpi-4-b.dts
mv /boot/bcm2711-rpi-4-b.dtb /boot/bcm2711-rpi-4-b.dtb_backup
mv ~/bcm2711-rpi-4-b.dtb /boot/bcm2711-rpi-4-b.dtb
```
Now reboot the raspberry and we should be good to go!
After the reboot, we can check the dmesg log to see, if the kernel module for the ina219 was loaded:
```
dmesg | grep ina
```
```
[    0.000000] Linux version 6.1.28-v8+ (dom@buildbot) (aarch64-linux-gnu-gcc-8 (Ubuntu/Linaro 8.4.0-3ubuntu1) 8.4.0, GNU ld (GNU Binutils for Ubuntu) 2.34) #1651 SMP PREEMPT Wed May 17 14:34:39 BST 2023
[    1.512812] hid: raw HID events driver (C) Jiri Kosina
[    3.803257] systemd[1]: Condition check resulted in Set Up Additional Binary Formats being skipped.
[    9.152573] ina2xx 1-0041: power monitor ina219 (Rshunt = 10000 uOhm)
[    9.174596] ina2xx 1-0044: power monitor ina219 (Rshunt = 10000 uOhm)
[    9.258568] ina2xx 1-0045: power monitor ina219 (Rshunt = 10000 uOhm)
```

Now install the sensors application, which is a simple application that is able to display sensor data integrated to linux:
```
sudo apt install lm-sensors
```
Now starting the senors application we should see the measured voltage and current:
```
sensors
```
```
ina219-i2c-1-45
Adapter: bcm2835 (i2c@7e804000)
in0:           0.00 V
in1:         324.00 mV
power1:        0.00 W
curr1:         0.00 A

ina219-i2c-1-41
Adapter: bcm2835 (i2c@7e804000)
in0:           6.00 mV
in1:           5.07 V
power1:        2.92 W
curr1:       519.00 mA

cpu_thermal-virtual-0
Adapter: Virtual device
temp1:        +49.7°C  (crit = +110.0°C)

ina219-i2c-1-44
Adapter: bcm2835 (i2c@7e804000)
in0:           0.00 V
in1:         836.00 mV
power1:        0.00 W
curr1:        -2.00 mA


rpi_volt-isa-0000
Adapter: ISA adapter
in0:              N/A
```

# Accessing the sts3 temperature sensor, and the pca9685 PWM generator
Both devices have linux kernel support, they integrate to the system well, so we need to modify the device tree once again.
However now we will create our own device tree overlay, compile it, and load it at startup.

[Here is the device tree overlay source.](https://github.com/prodsp/breher/blob/main/rpi_dts/i2c0_breher.dts)
These devices are connected to another I2C bus, not the ARM I2C. We will mux these I2C pins to GPIOs: GPIO17-data, GPIO27-clock
There are a bunch of overlays already on the raspbery pi os at /boot/overlays:
```
breher@breher:/boot/overlays $ ls /boot/overlays/
act-led.dtbo                            dht11.dtbo                       hifiberry-dacplusadc.dtbo     iqaudio-dacplus.dtbo            overlay_map.dtb          rpi-tv.dtbo                     sx150x.dtbo
adafruit18.dtbo                         dionaudio-kiwi.dtbo              hifiberry-dacplusadcpro.dtbo  iqaudio-digi-wm8804-audio.dtbo  papirus.dtbo             rra-digidac1-wm8741-audio.dtbo  tc358743-audio.dtbo
adafruit-st7735r.dtbo                   dionaudio-loco.dtbo              hifiberry-dacplusdsp.dtbo     iqs550.dtbo                     pca953x.dtbo             sainsmart18.dtbo                tc358743.dtbo
adau1977-adc.dtbo                       dionaudio-loco-v2.dtbo           hifiberry-dacplus.dtbo        irs1125.dtbo                    pcf857x.dtbo             sc16is750-i2c.dtbo              tinylcd35.dtbo
adau7002-simple.dtbo                    disable-bt.dtbo                  hifiberry-dacplushd.dtbo      i-sabre-q2m.dtbo                pcie-32bit-dma.dtbo      sc16is752-i2c.dtbo              tpm-slb9670.dtbo
ads1015.dtbo                            disable-emmc2.dtbo               hifiberry-digi.dtbo           jedec-spi-nor.dtbo              pibell.dtbo              sc16is752-spi0.dtbo             tpm-slb9673.dtbo
ads1115.dtbo                            disable-wifi.dtbo                hifiberry-digi-pro.dtbo       justboom-both.dtbo              pifacedigital.dtbo       sc16is752-spi1.dtbo             uart0.dtbo
ads7846.dtbo                            dpi18cpadhi.dtbo                 highperi.dtbo                 justboom-dac.dtbo               pifi-40.dtbo             sdhost.dtbo                     uart1.dtbo
adv7282m.dtbo                           dpi18.dtbo                       hy28a.dtbo                    justboom-digi.dtbo              pifi-dac-hd.dtbo         sdio.dtbo                       uart2.dtbo
adv728x-m.dtbo                          dpi24.dtbo                       hy28b-2017.dtbo               ltc294x.dtbo                    pifi-dac-zero.dtbo       seeed-can-fd-hat-v1.dtbo        uart3.dtbo
akkordion-iqdacplus.dtbo                draws.dtbo                       hy28b.dtbo                    max98357a.dtbo                  pifi-mini-210.dtbo       seeed-can-fd-hat-v2.dtbo        uart4.dtbo
allo-boss2-dac-audio.dtbo               dwc2.dtbo                        i2c0-breher.dtbo              maxtherm.dtbo                   piglow.dtbo              sh1106-spi.dtbo                 uart5.dtbo
allo-boss-dac-pcm512x-audio.dtbo        dwc-otg.dtbo                     i2c0.dtbo                     mbed-dac.dtbo                   piscreen2r.dtbo          si446x-spi0.dtbo                udrc.dtbo
allo-digione.dtbo                       edt-ft5406.dtbo                  i2c1.dtbo                     mcp23017.dtbo                   piscreen.dtbo            smi-dev.dtbo                    ugreen-dabboard.dtbo
allo-katana-dac-audio.dtbo              enc28j60.dtbo                    i2c3.dtbo                     mcp23s17.dtbo                   pisound.dtbo             smi.dtbo                        upstream.dtbo
allo-piano-dac-pcm512x-audio.dtbo       enc28j60-spi2.dtbo               i2c4.dtbo                     mcp2515-can0.dtbo               pitft22.dtbo             smi-nand.dtbo                   upstream-pi4.dtbo
allo-piano-dac-plus-pcm512x-audio.dtbo  exc3000.dtbo                     i2c5.dtbo                     mcp2515-can1.dtbo               pitft28-capacitive.dtbo  spi0-0cs.dtbo                   vc4-fkms-v3d.dtbo
anyspi.dtbo                             fbtft.dtbo                       i2c6.dtbo                     mcp2515.dtbo                    pitft28-resistive.dtbo   spi0-1cs.dtbo                   vc4-fkms-v3d-pi4.dtbo
apds9960.dtbo                           fe-pi-audio.dtbo                 i2c-bcm2708.dtbo              mcp251xfd.dtbo                  pitft35-resistive.dtbo   spi0-2cs.dtbo                   vc4-kms-dpi-generic.dtbo
applepi-dac.dtbo                        fsm-demo.dtbo                    i2c-fan.dtbo                  mcp3008.dtbo                    pps-gpio.dtbo            spi1-1cs.dtbo                   vc4-kms-dpi-hyperpixel2r.dtbo
arducam-64mp.dtbo                       gc9a01.dtbo                      i2c-gpio.dtbo                 mcp3202.dtbo                    proto-codec.dtbo         spi1-2cs.dtbo                   vc4-kms-dpi-hyperpixel4.dtbo
arducam-pivariety.dtbo                  ghost-amp.dtbo                   i2c-mux.dtbo                  mcp342x.dtbo                    pwm1.dtbo                spi1-3cs.dtbo                   vc4-kms-dpi-hyperpixel4sq.dtbo
at86rf233.dtbo                          goodix.dtbo                      i2c-pwm-pca9685a.dtbo         media-center.dtbo               pwm-2chan.dtbo           spi2-1cs.dtbo                   vc4-kms-dpi-panel.dtbo
audioinjector-addons.dtbo               googlevoicehat-soundcard.dtbo    i2c-rtc.dtbo                  merus-amp.dtbo                  pwm.dtbo                 spi2-2cs.dtbo                   vc4-kms-dsi-7inch.dtbo
audioinjector-bare-i2s.dtbo             gpio-charger.dtbo                i2c-rtc-gpio.dtbo             midi-uart0.dtbo                 pwm-ir-tx.dtbo           spi2-3cs.dtbo                   vc4-kms-dsi-lt070me05000.dtbo
audioinjector-isolated-soundcard.dtbo   gpio-fan.dtbo                    i2c-sensor.dtbo               midi-uart1.dtbo                 qca7000.dtbo             spi3-1cs.dtbo                   vc4-kms-dsi-lt070me05000-v2.dtbo
audioinjector-ultra.dtbo                gpio-hog.dtbo                    i2s-dac.dtbo                  midi-uart2.dtbo                 qca7000-uart0.dtbo       spi3-2cs.dtbo                   vc4-kms-dsi-waveshare-panel.dtbo
audioinjector-wm8731-audio.dtbo         gpio-ir.dtbo                     i2s-gpio28-31.dtbo            midi-uart3.dtbo                 ramoops.dtbo             spi4-1cs.dtbo                   vc4-kms-kippah-7inch.dtbo
audiosense-pi.dtbo                      gpio-ir-tx.dtbo                  ilitek251x.dtbo               midi-uart4.dtbo                 ramoops-pi4.dtbo         spi4-2cs.dtbo                   vc4-kms-v3d.dtbo
audremap.dtbo                           gpio-key.dtbo                    imx219.dtbo                   midi-uart5.dtbo                 README                   spi5-1cs.dtbo                   vc4-kms-v3d-pi4.dtbo
balena-fin.dtbo                         gpio-led.dtbo                    imx258.dtbo                   minipitft13.dtbo                rotary-encoder.dtbo      spi5-2cs.dtbo                   vc4-kms-vga666.dtbo
camera-mux-2port.dtbo                   gpio-no-bank0-irq.dtbo           imx290.dtbo                   miniuart-bt.dtbo                rpi-backlight.dtbo       spi6-1cs.dtbo                   vga666.dtbo
camera-mux-4port.dtbo                   gpio-no-irq.dtbo                 imx296.dtbo                   mipi-dbi-spi.dtbo               rpi-codeczero.dtbo       spi6-2cs.dtbo                   vl805.dtbo
cap1106.dtbo                            gpio-poweroff.dtbo               imx327.dtbo                   mlx90640.dtbo                   rpi-dacplus.dtbo         spi-gpio35-39.dtbo              w1-gpio.dtbo
chipdip-dac.dtbo                        gpio-shutdown.dtbo               imx378.dtbo                   mmc.dtbo                        rpi-dacpro.dtbo          spi-gpio40-45.dtbo              w1-gpio-pullup.dtbo
cirrus-wm5102.dtbo                      hd44780-lcd.dtbo                 imx462.dtbo                   mpu6050.dtbo                    rpi-digiampplus.dtbo     spi-rtc.dtbo                    w5500.dtbo
cma.dtbo                                hdmi-backlight-hwhack-gpio.dtbo  imx477.dtbo                   mz61581.dtbo                    rpi-ft5406.dtbo          ssd1306.dtbo                    watterott-display.dtbo
cm-swap-i2c0.dtbo                       hifiberry-amp100.dtbo            imx519.dtbo                   ov2311.dtbo                     rpi-poe.dtbo             ssd1306-spi.dtbo                waveshare-can-fd-hat-mode-a.dtbo
crystalfontz-cfa050_pi_m.dtbo           hifiberry-amp3.dtbo              imx708.dtbo                   ov5647.dtbo                     rpi-poe-plus.dtbo        ssd1331-spi.dtbo                waveshare-can-fd-hat-mode-b.dtbo
cutiepi-panel.dtbo                      hifiberry-amp.dtbo               iqaudio-codec.dtbo            ov7251.dtbo                     rpi-sense.dtbo           ssd1351-spi.dtbo                wittypi.dtbo
dacberry400.dtbo                        hifiberry-dac.dtbo               iqaudio-dac.dtbo              ov9281.dtbo                     rpi-sense-v2.dtbo        superaudioboard.dtbo            wm8960-soundcard.dtbo

```

I decompiled the already exisitng i2c-gpio.dtso file and modified that. I added the pca9685, and sts3 device similarly as before.
compile the new device tree overlay source:
```
dtc -I dts -O dtb -o ~/i2c0_breher.dtb ~/i2c0_breher.dts
```
copy next to the other overlays:
```
cp ~/i2c0_breher.dtb /boot/overlays/
```

Now we need to modify the /boot/config.txt file, so raspberry os will load the overlay at startup.
Add the following line at the end of the file:
```
nano /boot/config.txt
```
```
dtoverlay=i2c0-breher,bus=0,i2c0_breher_sda=17,i2c0_breher_scl=27
```

After a reboot, we should see the 2 sts3 temperature sensors with the sensors application:
```
sensors
```
```
ina219-i2c-1-45
Adapter: bcm2835 (i2c@7e804000)
in0:           0.00 V
in1:         284.00 mV
power1:        0.00 W
curr1:         4.00 mA

ina219-i2c-1-41
Adapter: bcm2835 (i2c@7e804000)
in0:           6.00 mV
in1:           5.07 V
power1:        2.68 W
curr1:       494.00 mA

sts3x-i2c-0-4b
Adapter: 1.i2c
temp1:        +27.9°C

cpu_thermal-virtual-0
Adapter: Virtual device
temp1:        +47.7°C  (crit = +110.0°C)

ina219-i2c-1-44
Adapter: bcm2835 (i2c@7e804000)
in0:           0.00 V
in1:         840.00 mV
power1:        0.00 W
curr1:         0.00 A

sts3x-i2c-0-4a
Adapter: 1.i2c
temp1:        +27.9°C

rpi_volt-isa-0000
Adapter: ISA adapter
in0:              N/A

```

The PCA9685 device has a sysfs interface, similar to the GPIO. It is accessible here:
```
ls -l /sys/class/pwm/pwmchip0/
```
```
total 0
lrwxrwxrwx 1 root gpio    0 Jun 27 15:17 device -> ../../../0-005f
--w--w---- 1 root gpio 4096 Jun 27 15:17 export
-r--r--r-- 1 root gpio 4096 Jun 27 15:17 npwm
drwxrwxr-x 2 root gpio    0 Jun 27 15:17 power
lrwxrwxrwx 1 root gpio    0 Jun 27 15:17 subsystem -> ../../../../../../../class/pwm
-rw-rw-r-- 1 root gpio 4096 Jun 27 15:17 uevent
--w--w---- 1 root gpio 4096 Jun 27 15:17 unexport
```

To drive the channel 0 we need to export the interface:
```
cd /sys/class/pwm/pwmchip0
echo 0 > export
```
disable the output:
```
echo 0 > pwm0/enable
```
set the period to 50 Hz:
```
echo 20100000 > pwm0/period
```
enable the output:
```
echo 1 > pwm0/enable
```
set the duty cycle to 10% to close the valve:
```
echo 2010000 > pwm0/duty_cycle
```
set the duty cycle to 3% open the valve:
```
echo 603000 > pwm0/duty_cycle
```
We have a [C++ class](https://github.com/prodsp/breher/blob/main/breherConsole/valve.cpp) that is doing the same job.

This setup is now capable of controlling all the valves, pumps, reading all the sensor data. This is enough to test the water cycles of the device.
Later we will implement the 230V system, and add the heaters too.