## Install Arch Linux on SD-Card
* http://archlinuxarm.org/platforms/armv6/raspberry-pi

## Basic Setup
Change root password:
`passwd`

Update whole system:
`pacman -Syu`

Install basic packages:
`pacman -S wget screen fakeroot sudo binutils base-devel abs git`

### Create Users
At least on user should be added to build AUR-packages as non-root:
`useradd -m -G wheel myuser`
myuser is added to group wheel to allow _sudo_.

## Wireless Network
To allow connection to access points using wpa, the corresponding package has to be installed:
`pacman -Sy wpa_supplicant`

Afterwards netctl has to be configured as described in https://wiki.archlinux.org/index.php/netctl.

For easier network configuration also from Windows, the actual netctl configuration can be stored on the boot partition (which is formatted as VFAT) an a symbilic linc in _/etc/netctl/_ points to the file in _/boot_. However, this means that the network cannot be started before _/boot_ is mounted. Thus, the additional dependency (local-fs.target) should be added to the netctl service file (/usr/lib/systemd/system/netctl@.service):

    After= ... local-fs.target
    Requires= ... local-fs.target
  
## Installing packages from Arch User Repository
Every user can upload packages to the Arch User Repository (AUR). To install a package, download the corresponding Tar, extract the archive and run _makepkg_:

    wget https://aur.archlinux.org/packages/mo/mopidy/mopidy.tar.gz
    tar -xvzf mopidy.tar.gz
    cd mopidy
    makepkg -cs

Note that this should be executed as normal user and not root! The created package can be install using pacman:

    pacman -U mopidy-0.19.0.tar.bz2


# Mounting USB-Sticks automatically
https://aur.archlinux.org/packages/pmount/
Add armv6h to arch in PKBUILD:
arch=(i686 x86_64 armv6h)

Add udev rule:
https://blog.debiania.in.ua/posts/2013-03-24-automounting-with-udev-and-pmount.html

Test rule:
udevadm control --reload-rules

pacman -S dosfstools for troubleshooting