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
First we need to disable bluetooth communication and then enable UART communication. 
Access the config.txt file on your Raspberry Pi in the boot folder and edit.
```
$ sudo nano config.txt
```
Add the following commands in your config.txt file
```
$ dtoverlay = pi3-disable-bt #disable bluetooth
$ enable_uart = 1 #enable uart
``` 
#
### Removing programs
1. Open the terminal
2. Start by removing all unnecessary programs by going to Applications > Installed. Or you can use the Terminal
```
$ sudo apt purge libreoffice*   # Remove all libreoffice 
$ sudo apt purge thunderbird*   # Remove Mozilla Thunderbird

$ lsblk                         # See how much disk space is available

```
### Updating the system
After the programs are removed update the programs with the latest releases. 
1. Open the terminal
```
$ sudo apt-get update 
$ sudo apt-get upgrade
$ sudo apt-get autoremove
$ reboot
```
### Configuring Python
1. Open Terminal and see what version of python is default with `python --version`.
```
$ python3 --version # Make sure Python 3 is installed
$ echo "alias python=python3" >> ~/.bash_aliases
```
3. Install `pip3` and `yaml`
```
$ sudo apt-get install python3-pip3 python3-yaml
````
4. You can always run programs with `$ python2 <.py>` or `$ python3 <.py>` instead of `$ python <.py>`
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

### Installing ROS Melodic and setting up the workspace
While ROS Melodic Morenia is not the newest version of ROS it's the latest one supported on the NVIDIA. The newer ROS Noetic Ninjemys targets Ubuntu 20.04. If NVIDIA ever supports Ubuntu 20.04 it can be a good idea to use ROS Noetic Ninjemys or later. 
1. Follow the official [instructions](http://wiki.ros.org/melodic/Installation/Ubuntu)
2. Initialize the catkin workspace. Official instructions can be found [here](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment#Create_a_ROS_Workspace)
```
$ sudo pip3 install rospkg catkin_pkg
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/
$ catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3  # IMPORTANT
```
Now to see that everything is working correctly we'll use the `test.py`program we wrote earlier to test the GPIO pins. 
```
$ cd ~/catkin_ws/src                        # Go to your workspace
$ catkin_create_pkg gpio std_msgs rospy     # Create package named "gpio" depending on "std_msgs" and "rospy"
$ cp ~/test.py /gpio/src/                   # Copy your test.py to gpio/src
$ chmod +x ~/catkin_ws/src/gpio/src/test.py # Make test.py executable
$ cd ~/catkin_ws                            # Go back to the top of you workspace 
$ catkin_make                               # Make. This time you don't need to specify the version of Python
$ . ~/catkin_ws/devel/setup.bash            # Source your new setup.bash. Do this after every catkin_make
```
3. To test that everything is working (especially Python 3) run `rosrun gpio test.py`. You should see the LED blinking and the numbers [0,4].

### Porting python files to ROS
For you python program to talk to other nodes you need to port your program to ROS. We'll use out `test.py`as an example.
1. Open up `test.py` in your favourite editor and edit it to look like below. Changes have comments
```
#!/usr/bin/env python3
import Jetson.GPIO as GPIO
import rospy                                         # rospy for Python roscpp for C++
from std_msgs.msg import Int32                       # Use message type Int32

led_pin = 40
GPIO.setmode(GPIO.BOARD)
GPIO.setup(led_pin, GPIO_OUT)
GPIO.output(led_lin, GPIO.LOW)

pub = rospy.Publisher('test', Int32, queue_size=10)  # Define a Publisher named
rospy.init_node('testNode', anonymous=True)          # Initialize the node
rate = rospy.Rate(10)                                # Rate in Hz (not important in this example)
x = 0
while not rospy.is_shutdown():                       # Run for as long as roscore is running
    pub.publish(x)                                   # Publish value of x
    x = x+1                                          # Increase x
    GPIO.output(led_pin, GPIO.HIGH) 
    time.sleep(1) 
    GPIO.output(led_pin, GPIO.LOW)  
    time.sleep(1)


GPIO.cleanup()
```
2. Open two new terminal windows. You should have three (3) terminal windows open
3. In first Terminal start ROS with `$ roscore`
4. In second terminal window start your test node with `$ rosrun gpio test.py`
5. In the third terminal window run `$ rostopic list`. You should see the topic `/test` listed. You can now run `$ rostopic echo /test`and you should see the value of `x` be published. 
6. Now you can go back to your first window and stop `roscore` with `Ctrl+C`. Do it in all windows.