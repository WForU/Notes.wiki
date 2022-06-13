<h1>enp0s3</h1>

* enp0s3 stands for **ethernet network peripheral**, The network interface name as a string. The “en” stands for ethernet, “p0” is the bus number of the ethernet card, and “s3” is the slot number.
* lo : The network interface name as a string
* <BROADCAST,MULTICAST,UP,LOWER_UP> : This interface supports broad and multicasting, and the interface is up. The hardware layer of the network (layer one) is also UP.
* mtu 1500 : The maximum transfer unit this interface supports.

Ex : 

![](https://github.com/WForU/Notes/blob/main/enp0s3.jpg)

<h1>Apache</h1>

## How To Install and Run Apache

* type yum install httpd
* type systemctl start httpd
* then systemctl enable httpd.service
* then reload the firewall simply type firewall-cmd --reload
* if you want to check the status you can type systemctl status httpd

Ex : 

![](https://github.com/WForU/Notes/blob/main/httpd.jpg)