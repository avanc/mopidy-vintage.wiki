The rotary encoder connected via GPIOs should register as input device (EV_REL).
The GPIOs should be selected carefully:
* https://projects.drogon.net/raspberry-pi/wiringpi/special-pin-functions/

The driver can be implemented as kernel module:
* https://www.kernel.org/doc/Documentation/input/rotary-encoder.txt
or as user space driver using uinput:


## Additional Information on Kernel Build:
    * https://github.com/notro/rpi-source/wiki
    * https://github.com/notro/rpi-source/wiki/Examples-on-how-to-build-various-modules
    * http://sandsoftwaresound.net/raspberry-pi/build-a-kernel-module/

## Additional Information Rotary Encoders
    * http://playground.arduino.cc/Main/RotaryEncoders
    * http://www.mikrocontroller.net/articles/Drehgeber
    * http://www.bobrathbone.com/raspberrypi/Raspberry%20Rotary%20Encoders.pdf
