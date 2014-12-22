For automounting USB sticks, the blog post at https://blog.debiania.in.ua/posts/2013-03-24-automounting-with-udev-and-pmount.html gives some intersting ideas. However, some issues might be observed, as the udev RUN command is executed too long and thus terminated by udev. This results in some strange errors which are hard to trace. Instead of mounting the file systems within the udev rule, it should be done by systemd: http://blog.fraggod.net/2012/06/16/proper-ish-way-to-start-long-running-systemd-service-on-udev-event-device-hotplug.html

# Setting up
Install pmount

Write udev rule (/etc/udec/rules.d/usbstick.rules):

    ACTION=="add", KERNEL=="sd[a-z][0-9]", TAG+="systemd", ENV{SYSTEMD_WANTS}="usbstick-handler@%k"

Write systemd service (/lib/systemd/system/usbstick-handler@.service):

    [Unit]
    Description=Mount USB sticks
    BindsTo=dev-%i.device
    After=dev-%i.device
    
    [Service]
    Type=oneshot
    RemainAfterExit=yes
    ExecStart=/usr/bin/pmount --umask 000 --noatime -r --sync %I usbstick
    ExecStop=/usr/bin/pumount /dev/%I



