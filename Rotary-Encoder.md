# Hardware
There are several rotary encoder available. A good encoder for this purpose is the [ALPS EC20A1824401](http://www.alps.com/prod/info/E/HTML/Encoder/Incremental/EC20A/EC20A1824401.html), as it provides a push switch and has a long shaft.

The GPIOs used to connect the rotary encoder should be selected carefully to avoid collisions:
* https://projects.drogon.net/raspberry-pi/wiringpi/special-pin-functions/


# Software
The Linux kernel provides a driver which registers as input device:
* https://www.kernel.org/doc/Documentation/input/rotary-encoder.txt

However, the current Arch ARM Linux kernel does not provide devicetree configuration, which makes the driver almost useless.
Therefore, a [user-space daemon](https://github.com/avanc/rotary-encoder) was developed, which can be easily installed via AUR:
https://aur.archlinux.org/packages/rotary-encoder-git/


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
