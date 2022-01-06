# Ubuntu 20.04
Here you find information about setting up the software. Latest Linux distribution Ubuntu 20.04 (Focal Fossa) was installed on Up squared as described [here](https://github.com/up-board/up-community/wiki/Ubuntu_20.04#install-ubuntu-for-up-up-squared-up-core-up-core-plus-up-xtreme-and-up-squared-pro). 

[Latest desktop version](https://github.com/up-board/up-community/wiki/Ubuntu_20.04#install-ubuntu-for-up-up-squared-up-core-up-core-plus-up-xtreme-and-up-squared-pro) was installed after downloading it from the Ubuntu page. 

_If a line is marked with a **$** sign, the command is executed via linux bash shell._

Before installing new software always keep your system up to date with:
```
$ sudo apt upgrade
$ sudo apt update
```


1.  Download latest Ubuntu desktop image from [official Ubuntu release page](https://releases.ubuntu.com/).

2.  Burn the downloaded image on a USB stick (at least 8 GB of space are required). To do this, use an image burner software like balenaEtcher in this case.
  
3.  Insert the USB installer drive in an empty USB port from UP2 and proceed with a normal Ubuntu installation.
      
4.  Install latest UP series Ubuntu kernel from \ac{ppa}. After the reboot you need to add the upboard repository:

    `$ sudo add-apt-repository ppa:aaeon-cm/5.4-upboard`
      
5.  Remove all the generic installed kernel (select No on the question "Abort Kernel Removal"):

    `$ sudo apt-get autoremove --purge 'linux-.*generic'`

      
6.  Install the kernel (18.04 and 20.04 share the same 5.4 kernel):

    ```$ sudo apt-get install linux-generic-hwe-18.04-5.4-upboard```
      
7.  Install the updates:

    ```
    $ sudo apt dist-upgrade -y
    $ sudo update-grub
    ```
      
8.  Reboot:

    `$ sudo reboot`

      
9.  After the reboot, you can verify that the kernel is indeed installed by typing:

    `$ uname -a`
      
The bash should return something like:

![](https://github.com/ad0409/open-laboratory-environment/blob/main/images/uname_bash.png)



If the bash shell returns similar information about your system as shown above and no errors occurred, Ubuntu along with its upboard kernel had been installed successfully.


# Robot Operation System (ROS)
ROS noetic was installed on Ubuntu core like [here](http://wiki.ros.org/noetic/Installation/Ubuntu).

# Pycharm community
Latest version of open source IDE [Pycharm Community](https://www.jetbrains.com) was installed.