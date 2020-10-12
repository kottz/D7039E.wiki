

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

# Example communication in Python

```
import serial
import time
import RPi.GPIO as GPIO

# Configure GPIO pin
GPIO.setmode(GPIO.BCM)
GPIO.setup(18, GPIO.OUT)
GPIO.setwarnings(False)

port=serial.Serial("/dev/ttyAMA0", baudrate=57600, timeout=1.0) #Open port ttyAMA0 for the serial communication

GPIO.output(18, GPIO.HIGH) # Set buffer direction to send (couple Tx to the dynamixel)
print("sending")

port.write(bytearray.fromhex("FF FF 01 02 02 FA")) #change id of servo 1 to id 2

time.sleep(0.000600) # GPIO 18 should be high while sending, time depends on the length of the message
GPIO.output(18, GPIO.LOW) # Set buffer direction to recieve (couple Rx to the dynamixel)
```


# Troubleshooting
1. If the return package from the dynamixel is not recieved correctly check the [communication manual](https://emanual.robotis.com/docs/en/dxl/protocol1/#status-packetreturn-packet) or check that the timing of the buffer is correct.


# Additional information
[Dynamixel AX-12A documentation](https://emanual.robotis.com/docs/en/dxl/ax/ax-12a/)

[Communication protocol 1](https://emanual.robotis.com/docs/en/dxl/protocol1/)

[User manual for AX-12A](http://www.crustcrawler.com/products/bioloid/docs/AX-12.pdf)

