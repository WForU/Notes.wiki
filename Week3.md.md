<h1>Notes</h1>

* Application : we users using an application

* Shell : shell will translate it

* Kernel : adjust and then execute it

## Connecting Putty To VirtualBox

1. Run VirtualBox, make sure VM is powered off
2. Click setting icon, click network, and change network adapter from bridged adapter to NAT.
3. Go to ‘Adapter 2’ tab and tick ‘Enable Network Adapter’. Select Attached to: ‘Host-only adapter’ from the drop-down list. Click OK. Note: Host-only adapter creates a virtual network interface on the host to facilitate the connectivity among virtual machines and the host
4. Starts the VM, then check your IP Address
5. After you get your IP Adress open Putty, and add new session configuration to connect to your VM
6. Click "Open" to start a new session to your VM


## How To Install and Run Apache

1. type yum install httpd
2. type systemctl start httpd
3. then systemctl enable httpd.service
4. then reload the firewall simply type firewall-cmd --reload
5. if you want to check the status you can type systemctl status httpd

Ex : 

![](https://github.com/WForU/Notes/blob/main/httpd.jpg)