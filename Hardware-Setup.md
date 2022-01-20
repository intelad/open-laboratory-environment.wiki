# 3D Printer (i.e. Ultimaker, Prusa, Ender etc...)

The 3D printer represents the basis of the traversing system. The idea is to take advantage of the hardware already available and implement appropriate extensions. Hardware originally intended for printing can be converted for the new purpose of a traversing system. 

## General Setup

- Depending on which 3D printer you use, please follow the setup instructions for your printer given by the respective vendor. Often these instructions can be found within the product manual. For example, look up [this manual](https://support.ultimaker.com/hc/en-us/articles/360011987819-The-Ultimaker-2-Extended-user-manual) to set up the Ultimaker 2 Extended.

- Supply the printer mainboard with power and connect it to the computer.

# Computer (i.e. SBC like RasPi, Arduino, UP board etc...) 

The computer has to meet some requirements. These are requirements such as being open for interfaces and being able to run programs such as ROS and Python stably. Once it is securely placed and a connection via USB to the printer is established, it controls the printer. Peripheral devices (mouse, keyboard, monitor) and in this case an additional fan are connected furthermore.

## General Setup

Place the computer in a suitable location. If you're working with a SBC, consider using a protective case. Attach all required peripheral devices, and link the computer to the printer via USB.

# Working Proved Hardware

For the first working prototype, following hardware was used:
- Ultimaker 2 Extended 3D printer as traversing system
- Up squared maker board as computer


![](https://github.com/ad0409/open-laboratory-environment/blob/feature-branch/images/ultimaker.jpg) 
![](https://github.com/ad0409/open-laboratory-environment/blob/feature-branch/images/up2_512.jpg) 