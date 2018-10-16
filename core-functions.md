This page references wiringPi library core functions for WebOS

you can reference http://wiringpi.com/reference/core-functions/

name: pinMode<br/>
parameters: int pinNum, int pinMode

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/pinMode'{"pinNum": 19, "pinMode" : 1}'

name: digialtWrite<br/>
parameters: int pinNum, int pinValue

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/digialtWrite'{"pinNum": 19, "pinValue" : 0}'

name: pullUpDnControl<br/>
parameters: int pinNum, int pinPud

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/pullUpDnControl'{"pinNum": 19, "pinPud" : 1}'

name: pwmWrite<br/>
parameters: int pinNum, int Pwm

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/pwmWrite'{"pinNum": 19, "pinPwm" : 0}'

name: digitalRead<br/>
parameters: int pinNum

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/digitalRead'{"pinNum": 19}'

name: analogRead<br/>
parameters: int pinNum

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/analogRead'{"pinNum": 19}'

name: analogWrite <br/>
parameters: int pinNum, int pinValue

i.e) luna-send -n 1 -f luna://com.webos.service.rpi.gpio/analogWrite'{"pinNum": 19, "pinValue" : 1}'