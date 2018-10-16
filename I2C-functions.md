This page references wiringPi library I2C functions for WebOS

you need to check out http://wiringpi.com/reference/i2c-library/ to set baud before using this functions

name : wiringPiI2CSetup <br/>
parameters : int devId

i.e)luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiI2CSetup '{"devId": 0}'

name : wiringPiI2CRead <br/>
parameters : int fd <br/>

you will get fd from wirngPiI2CSetup

i.e)luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiI2CRead '{"fd": 3}'

name : wiringPiI2CWrite <br/>
parameters : int fd, int data

i.e)luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiI2CWrite '{"fd":3, "data":1}'

name: wiringPiI2CWriteReg8, wiringPiI2CWriteReg16 <br/>
parameters : int fd, int reg, int data

i.e)luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiI2CWriteReg8 '{"fd":3, "reg": 0, "data":1}'

name : wiringPiI2CReadReg8, wiringPiI2CReadReg16
parameters : int fd, int reg

i.e)luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiI2CReadReg8 '{"fd":3, "reg":0}'