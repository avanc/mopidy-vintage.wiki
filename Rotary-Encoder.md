# Hardware
* ALPS EC20A1824401

https://github.com/avanc/rotary-encoder
https://aur.archlinux.org/packages/rotary-encoder-git/


The rotary encoder connected via GPIOs should register as input device (EV_REL).
The GPIOs should be selected carefully:
* https://projects.drogon.net/raspberry-pi/wiringpi/special-pin-functions/

The driver can be implemented as kernel module:
* https://www.kernel.org/doc/Documentation/input/rotary-encoder.txt

or as user space driver using uinput:
* http://guy.carpenter.id.au/gaugette/blog/2013/01/14/rotary-encoder-library-for-the-raspberry-pi/
* http://guy.carpenter.id.au/gaugette/2013/01/14/rotary-encoder-library-for-the-raspberry-pi/
* https://github.com/guyc/py-gaugette


## Additional Information

http://sourceforge.net/p/raspberry-gpio-python/wiki/Home/ (RPi.GPIO Python Module)


### Kernel Build:
* https://github.com/notro/rpi-source/wiki
* https://github.com/notro/rpi-source/wiki/Examples-on-how-to-build-various-modules
* http://sandsoftwaresound.net/raspberry-pi/build-a-kernel-module/

### Rotary Encoders
* http://playground.arduino.cc/Main/RotaryEncoders
* http://www.mikrocontroller.net/articles/Drehgeber
* http://www.bobrathbone.com/raspberrypi/Raspberry%20Rotary%20Encoders.pdf
