This page references SPI functions for SPI communication

you need to check out http://wiringpi.com/reference/spi-library/ to set buffer size before using it.

name : wiringPiSPISetup <br/>
parameters : int channel, int speed

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiSPISetup'{"channel" : 0, "speed" : 500000}'

name : wiringPiSPIRWData <br/>
parameters : int channel, string data, int len

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiSPISetup'{"channel" : 0, "data" : "abcdef", "len" : 6}'


