Project Description

ESP32 - 

reading sensor value via voltage divider on GPIO 36
using the onboard blue LED (PIN 2) to indicate the value of the sensor
Setting a maximum value via MQTT
If the moving average is above the maximum value then buzzer 3 times for 30 seconds
--> the buzzer function will be implemented using a timer, the timer will check every second, if 30 seconds past and will set the buzzer off, then
--> a touch pin can be used to switch off the buzzer
