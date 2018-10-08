This page references wiringPi library core functions for WebOS

you can reference http://wiringpi.com/reference/core-functions/

name: setPinMode <br/>
parameters: int PinNum, int pinMode

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/setPinMode '{"pinNum": 19, "pinMode" : 1}'

name: digitWrite <br/>
parameters: int pinNum, int pinValue

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/digitWrite '{"pinNum": 19, "pinValue" : 0}'

name: setPullUpDnControl <br/>
parameters: int pinNum, int pinPud

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/setPullUpDnControl '{"pinNum": 19, "pinPud" : 1}'

name: writePwm <br/>
parameters: int pinNum, int Pwm

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/writePwm '{"pinNum": 19, "pinPwm" : 0}'

name: digitRead <br/>
parameters: int pinNum

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/digitRead'{"pinNum": 19}'

name: analRead <br/>
parameters: int pinNum

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/analRead '{"pinNum": 19}'

name: analWrite <br/>
parameters: int pinNum, int pinValue

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/analWrite'{"pinNum": 19, "pinValue" : 1}'