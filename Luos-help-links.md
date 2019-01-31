## Liens

**Luos website:**
https://www.luos-robotics.com/

**Luos forum**
https://forum.luos.io/

The MisBKit team has a special group, so if you are not included yet, create an account and ask Didier,Cécile or Nicolas to add you to the group.

## Les modules de Luos

**Luos modules used so far**
* dynamixel AX module
* distance sensor
* usb module
* power module
* GPIO module
* light sensor

waiting to test:
* MisBKit sensors module (that will be plug onto the GPIO module)
* wifi low alimentation module
* dynamixel LX module
* ??

## Reflasher les modules

* First install dfu-utils
-> if you have brew installed on your mac, you can directly install it through the terminal:
```
brew install dfu-utils
```
otherwise:
http://dfu-util.sourceforge.net/releases/
http://dfu-util.sourceforge.net

documentation:
http://dfu-util.sourceforge.net/dfu-util.1.html 

* Then download the corresponding binary module from Luos. (pour les modules dynamixels, la version V1 est pour les AX et la version V2 est pour les LX)
https://github.com/Luos-Robotics/module_binaries/releases

* And type the following line by replacing module.bin by the filename of the binary file provided by Luos Robotics:
```
dfu-util -d 0483:df11 -a 0 -s 0x08000000 -D module.bin
```
