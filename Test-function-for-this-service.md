Welcome to the com.webos.service.rpi.gpio wiki!!

For the test of this service with LED

on your terminal write down like bellow

    luna-send -n 1 -f luna://com.webos.service.rpi.gpio/gpio '{"pinNum" : 19}'

this function is only for test, it will make LED blinks ten times

you will see the pin map table if you type gpio readall command on your terminal

[](C:\Users\jhryu\Documents\2322C13356F37C1306.jpg)