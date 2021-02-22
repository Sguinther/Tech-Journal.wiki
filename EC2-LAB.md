
EC2 LAB:
--------------------------------------------------------------------

To start, make sure your aws is all set up and ready to go. 

Next, grab your ssh information and connect to the Rhel box with:

- ssh ec2-user@yourip -i keyfilepath

This key file path is important: when you generate the key for the VMs, make sure you save this and keep it somewhere that you will be able to find and DO NOT DELETE IT. This is your only way to get into any VMs that you make here. In my case I just put it on my desktop like in the demo video.

Next, update and install python.

- sudo yum update

- sudo yum install python38

Next, set up a test web server.

- mkdir test-firewall

- cd test-firewall/

- echo "testing EC2 Firewall" > index.html

- python3 -m http.server 9000

This then should have the server up and running, but the firewall needs to be configured.

To do this you must go to the amazon settings under the security tab of your VM. This part is super simple, just go through the gui until you find the place to add inbound rules to your firewall, where you will then click add rule and add port 9000 custom tcp with an ip range of 0.0.0.0 (all ips) to test this server. 

In my case this did not work and I still do not understand why but it will work for you. 

Next, go through the steps to get a new vm, but this time grab the windows server 2019.

***Make sure to select the same security group when launching this VM***

Next you must add port 3389 to the inbound rules in the security group.

Next, go to the page to decrypt your key into a useable password on the downloaded RDP app to access your server and then you're in!

to do this go to the key decryption menu and drag your key file into the area provided then press decrypt. Easy as that. 


Reflective:

My lab went smoothly except for accessing my webserver. I am still stumped as to why this is happening, as the correct firewall rules have been implemented and the server runs and returns data based on me trying to connect but I would never actually complete the connection.

