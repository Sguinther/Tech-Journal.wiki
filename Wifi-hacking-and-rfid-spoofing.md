Proxmark3:
* small waves - more data but less range
* high frequency tags are complicated and harder to clone
* bluetooth capabilities
* bump and steal capabilities
* reads payment chips on credit cards with the right attachments

Commands:
* auto - scans for rfid cards
* hf mfu info - gets more info on cards 
* hf mfu dump -k - dumps data to file - use tool to emulate 
* command to simulate (couldnt see it)

Wifi Hacking - wifi pineapple 

Key points:
* based on requests and responses set up on web server
* should change mac address to bypass filters, impersonate others, anonimity
* packet sniffing - Airodump-ng - part of aircrack-ng suit

Deauthentication attack:
* WEP (uses alg called RC4), WPA, and WPA2 - no need to know network key, no need to connect to the network
* Deauth and then spin up fake access point: gets people to give you creds

Commands:
aireplay-ng --deauth [#deauthpackets] -a [Networkmac] -c [TargetMac] [Interface]

WEP Cracking:
* each packet encrypted using a unique key stream
* 24 bits
*capture a large amounts of packets/IV
* IV sent in plain text, which can be used to break encryption

WPA/WPA2:
* WPS allows clients to connect without a password
* auth is done using an 8 digit pin
* brute force the pin
* then you can compute the password
* if router uses push button auth you cant do this
* Handshake packets can be used to crack, checks if a key is valid or not
* Two things needed, 4 way handshake ( and wordlist (rockyou.txt)

Commands:
* WPA/WPA2 : crunch [min][max][characters]-t[pattern] -o[filename]

WifiPineapple demo:
* get mic value and compare
* get files from pineapple - send to hashcat
