This page references SPI functions for SPI communication

you can reference http://wiringpi.com/reference/spi-library/

name : wiringPiSPISetup
parameters : int channel, int speed

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiSPISetup'{"channel" : 0, "speed" : 500000}'

name : wiringPiSPIRWData
parameters : int channel, string data, int len

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/wiringPiSPISetup'{"channel" : 0, "data" : "abcdef", "len" : 6}'


