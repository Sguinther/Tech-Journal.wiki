
NETWORK MANAGEMENT LAB:
------------------------------------------------


***WEB01***

First we need to configure web01.

- change the network adapter to lan. I forgot this at first and had some issues!
- Then power on web01 and run nmtui: Set ip to 10.0.5.200/24, Set gateway, DNS, and 
  domain name
- Then install the packages to join a linux machine to a domain 

[Linux Domain Add](https://github.com/Sguinther/Tech-Journal/wiki/Linux-Domain-Add)

***Make sure to be adding DNS records for new machines***

***fw01 SNMP***

- Go to pfsense on your workstation: 10.0.5.2
- Go to settings, services, SNMP and enable it. Make sure the bind interface is 
  on the LAN option!
- Hit restart on the top right of the page. 

***nmon01***

Next set up nmon:

- Change adapter to LAN
- nmtui with ip of 10.0.5.11/24, gateway (10.0.5.2), Domain, hostname, DNS
- Add user: useradd sam, passwd sam, usermod -aG wheel sam

***Add DNS records***

Next:

***Install SNMPD on web01***

Hop on web01 and run:

- sudo yum install net-snmp-utils net-snmp

Make your own config, but backup the default config just in case:

- cp /etc/snmp/snmpd.conf /etc/snmp/snmpbackup.conf

Make a new conf: 

- vi /etc/snmp/snmpd.conf 

and add lines:

- com2ec myNetwork 10.0.5.0/24 SYS265
- group myROGroup v2c myNetwork
- view all included .1 80
- acces myROGroup "" any noauth exact all none none

Then run:

- systemctl enable snmpd.service and systemctl start snmpd.service
- firewall-cmd --add-port=161/udp --permanent

Next:

***Install SNMP Service on ad01***

- server manager - roles and features - under features select SNMP service and 
  install

Next:

***Install SNMP management tools on mgmt01***

- server manager - features - snmp-tools and install

Then:

***Enable Remote Management on ad01***

Go to your ad01 server in server manager and try remote computer management, 
it doesn't work.

Open powershell to it by right clicking and selecting powershell and run 

- Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True

Now try again and it should work.

Then go into services and applications - services - SNMP service - security tab

***From there you want to make sure that you add the SYS265 community string and accept snmp packets from nmon01-yourname***

Then restart the SNMP service on ad01

Time to see if it works:

***Query ad01 from nmon01***

- snmpwalk -Os -c SYS265 -v2c ad01-sam | wc -1
- snmpwalk -Os -c SYS265 -v2c ad01-sam system

Next:

***Capture Packets***

on web01:
- sudo tcpdump -i ens192 port 161 -c10 -AAA
on nmon01:
- snmpwalk -Os -c SYS265 -v2c web01-sam system

You should then see information flowing.

Fin




