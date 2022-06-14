<h1>Notes</h1>

## Command Line

* ``` route -n ``` : to view the default router, window is to use route print to view

* ``` pwd ``` : stands for print working directory and it will show you the current directory

* ``` hostname ``` : to get the current system name

* ``` hostnamectl set-hostname changename ``` : to modify the system name

* ``` ping -c 1 8.8.8.8 ``` : to test whether it's connected to the internet or whether there's a problem with the router

* ``` ifconfig enp0s3 0 ``` : to clear the settings of the specified interface card, and also clear the internal router

## How To Check Netmask and Ether

You can type ifconfig enp0s3 | grep netmask to check the netmask

You can type ifconfig enp0s3 | grep ether to check the ether

![](https://github.com/WForU/Notes/blob/main/ifconfig%20enp0s3.jpg)











