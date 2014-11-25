Mopidy is highly customizable with extensions. It is distinguished between
 * frontend
 * backend
 * mixer

## mopidy-radio-de
The radio.de backend extension provides access to radio streams from http://rad.io, http://radio.de and http://radio.fr.

Install it from AUR: https://aur.archlinux.org/packages/mopidy-radio-de/

Patch needed from current version: https://github.com/hechtus/mopidy-radio-de/commit/5827ed1dce8f5d0eb9e6694d84c869f78532f899

## mopidy-tpa2016d2
mopidy-tpa2016d2 is a mixer extension to control the TPA2016D2 amplifier chip using I2c. [adafruit](http://www.adafruit.com) provides a nice [ready-to-use board](https://learn.adafruit.com/adafruit-tpa2016-2-8w-agc-stereo-audio-amplifier) with this chip.

Install it from AUR: https://aur.archlinux.org/packages/mopidy-tpa2016d2-git/

## mopidy-headless

Install it from AUR: https://aur.archlinux.org/packages/mopidy-headless-git/

To get correct device and key/axes, use evtest.
Make sure to have access rights for files in `/dev/input/`.

