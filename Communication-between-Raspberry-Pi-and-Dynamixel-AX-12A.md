# IN PROGRESS

# Information

Dynamixel uses half-duplex communication through the UART port only using one wire for both sending and receiving signals. 
This create a problem since Raspberry Pi or any other microcontroller uses full-duplex serial interface. In order to solve this a buffer is used, enabling the communication between controller and motors.

# Hardware
1. Raspberry Pi
2. Dynamixel AX-12A
3. Breadboard
4. 10k ohm resisor
5. Wires 
6. Three state buffer [741ls241](https://www.ti.com/lit/ds/symlink/sn74ls241.pdf)

# Setup hardware
Wire everything up: [How to wire](https://github.com/kottz/D7039E/blob/Robot-Arm/curcuit.jpg)
# Setup Raspberry Pi
1. First we need to disable bluetooth communication and then enable UART communication. 
Access the config.txt file on your Raspberry Pi in the boot folder and edit.
```
$ sudo nano config.txt
```
Add the following commands in your config.txt file
```
$ dtoverlay = pi3-disable-bt #disable bluetooth
$ enable_uart = 1 #enable uart
``` 
2. Save/exit and reboot.
3. Go to cmdline.txt and remove all options concerning ttyAMA0 (if you have any).
```
$ sudo nano /boot/cmdline.txt
```
4. Go to inittab.txt and comment out (#) any options concerning ttyAMA0 (if you have any)
```
$ sudo nano /etc/inittab.txt
```
5. Reboot.
