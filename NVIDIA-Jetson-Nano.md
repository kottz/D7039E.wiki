# Installation
1. Flash the SD-card by following the official [instructions](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)
2. (NOT DONE YET) Assemble the box, fan and buttons 
3. Power up the NVIDIA and configure the system 

## Preparing the NVIDIA

### Removing programs
1. Open the terminal
2. Start by removing all unnecessary programs by going to Applications > Installed. Or you can use the Terminal
```
$ sudo apt purge libreoffice*   # Remove all libreoffice 
$ sudo apt purge thunderbird*   # Remove Mozilla Thunderbird

$ lsblk                         # See how much disk space is available

```
### Configuring Python
1. Open Terminal and see what version of python is running with `python --version`.
2. If the version of python is 3.x ignore the next steps
```
$ python3 --version # Make sure Python 3 is installed
$ echo "alias python=python3" >> ~/.bash_aliases
```

### Testing the GPIOs
1. In previous JetPack releases the GPIO-header needed special user permissions. This seems to not be a problem anymore but to make sure you can interface the GPIO-port you can connect a LED and run the following script. Copy and save it as `test.py` and run it with `python test.py`. If it doesn't work follow these [instructions](https://github.com/NVIDIA/jetson-gpio).
```
#!/usr/bin/env/ python
import Jetson.GPIO as GPIO
import time

led_pin = 40
GPIO.setmode(GPIO.BOARD)
GPIO.setup(led_pin, GPIO_OUT)
GPIO.output(led_lin, GPIO.LOW)

for x in range(5):
    print(x)
    GPIO.output(led_pin, GPIO.HIGH)
    time.sleep(1)
    GPIO.output(led_pin, GPIO.LOW)
    time.sleep(1)

GPIO.cleanup()
```

