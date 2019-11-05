I used a Raspberry Pi model 4B with 4GB ram, IR sensitive Arducam camera, and the 7 inch pi touchscreen for URSABB

use balenaEtcher to put raspbian on a micro SD card (I used raspbian 10 buster with desktop but not extra programs)

power on pi     should autologin to desktop (might take some time the first time)

_the first time I powered on the pi, you may need a keyboard, mouse, and monitor setup, since the pi screen wasn't working for me with Buster-recommended programs_

_I did the commands: $ sudo apt-get update   $ sudo apt-get upgrade    and then rebooted and didn't need an hdmi monitor anymore

skip setup screen

connect to internet

under startmenu/preferences/raspberry pi configuration
under interface options:
    enable: camera, ssh, vnc, serial port
    disable: serial login shell, everything else
press ok, reboot

use vnc to connect to the pi from your computer so now you have a keyboard (ip address in taskbar) (pi, raspberry)

under startmenu/preferences/raspberry pi configuration again
  change location and language, change password, change hostname to ursapi, restart

re sign into the vnc viewer with pi, new password

a line starting with $ means you should put it into a terminal

$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get dist-upgrade
$ sudo apt-get clean


## rotating the screen 270 degrees

with the raspberry pi 4, I used preferences>screen configuration and set dsi-1's orientation to left

Pi 2:

$ sudo nano /boot/config.txt
  scroll to the very bottom and add a line:
    display_rotate=3
  Ctrl-X     y, enter (save file)
$ reboot

### rotating the touchscreen inputs 270 degrees too

for pi 2:

$ sudo apt-get install xinput

pi 4 seems to have xinput

  A couple commands will need to get run on every startup (the following steps make it happen automatically)

$ sudo nano /etc/xdg/lxsession/LXDE-pi/autostart
add following line to end of file and save:
  @/etc/xdg/lxsession/LXDE-pi/rotateTouchscreen.sh

$sudo touch /etc/xdg/lxsession/LXDE-pi/rotateTouchscreen.sh

$sudo nano /etc/xdg/lxsession/LXDE-pi/rotateTouchscreen.sh
  put the following lines in the file, and save:

  xinput set-prop 'FT5406 memory based driver' 'Evdev Axes Swap' 1
  xinput --set-prop 'FT5406 memory based driver' 'Coordinate Transformation Matrix' 0 -1 1 1 0 0 0 0 1

$ sudo chmod 755 /etc/xdg/lxsession/LXDE-pi/rotateTouchscreen.sh

$ reboot

everything should be portrait now!
