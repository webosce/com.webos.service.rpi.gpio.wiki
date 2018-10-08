Welcome to the com.webos.service.rpi.gpio wiki!!

This service provide wrapped wiringPi functions for WebOS applications.

For the test of this service with LED

on your terminal write down like bellow

    luna-send -n 1 -f luna://com.webos.service.rpi.gpio/gpio '{"pinNum" : 19}'

this function is only for test, it will make LED blinks ten times

you will see the pin map table if you type gpio readall command on your terminal
