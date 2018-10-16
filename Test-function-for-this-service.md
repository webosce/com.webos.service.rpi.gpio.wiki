Welcome to the com.webos.service.rpi.gpio wiki!!

to start type the command

linux$systemctl start com.webos.service.rpi.gpio

This service provide wrapped wiringPi functions for WebOS applications.

For the test of this service with LED

on your terminal write down like bellow

    luna-send -n 1 -f luna://com.webos.service.rpi.gpio/gpio '{"pinNum" : 19}'

this function is only for test, it will make LED blinks ten times

you will see the pin map table if you type gpio readall command on your terminal

**NOTE** <br/>
some functions have return value that wiringpi provide. in this case you can use piReturn from json message.