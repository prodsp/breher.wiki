We mounted the components to a board for easy proof of concept prototyping.
![PXL_20230627_134634776](https://github.com/prodsp/breher/assets/116065782/d8d01b11-c57f-42e4-97c1-208fbda45b8f)
![PXL_20230627_134717709](https://github.com/prodsp/breher/assets/116065782/6eee29da-267f-40a5-b712-29f2a0ad49d0)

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

# Accessing INA216 current sensor
Accessing the INA216 via I2C requires more tweeking. The linux kernel has driver for it by default. We just have to tell the kernel, where are the devices: which I2C bus, which I2C address. For this we should modify the device tree. The device tree basically is a description for the linux about the available hardware components in the system, and there topology, capabilities. Linux uses this information to enumerate devices, load the appropriate kernel modules, etc.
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
We should add the 3 INA219 instance here, specifing the I2C addresses too. It should look like this:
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
After reboot install the sensors application, which is a simple application that is able to display sensor data integrated to linux:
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

# Accessing pca9685 PWM generator

