/boot/config.txt -be:
dtoverlay=i2c-pwm-pca9685a,addr=0x5F
dtparam=i2c_vc=on
dtparam=i2c0=on
dtparam=i2c1=on

cd /sys/class/pwm/pwmchip0
echo 0 > export
echo 1 > export
echo 2 > export
echo 3 > export
...

echo 0 > pwm0/enable
echo 0 > pwm1/enable
echo 0 > pwm2/enable
echo 0 > pwm3/enable
...

echo 20100000 > pwm0/period
echo 20100000 > pwm1/period
echo 20100000 > pwm2/period
echo 20100000 > pwm3/period


echo 1 > pwm0/enable
echo 1 > pwm1/enable
echo 1 > pwm2/enable
echo 1 > pwm3/enable

to close:
echo 2010000 > pwm0/duty_cycle
echo 2010000 > pwm1/duty_cycle
echo 2010000 > pwm2/duty_cycle
echo 2010000 > pwm3/duty_cycle

to open:
echo 603000 > pwm0/duty_cycle
echo 603000 > pwm1/duty_cycle
echo 603000 > pwm2/duty_cycle
echo 603000 > pwm3/duty_cycle
