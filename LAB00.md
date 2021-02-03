LAB 00:

***always check vcenter adapters***

1. Setting up fw01 is super simple, just follow along with the provided instructions and use whatever IPs are assigned to you respectively.

- router login: (always) Pfsense - admin / whatever home router login is (usually 
  admin - password)

2. wks01: 

- always make new admin user
- static ip through network adapter properties - ipv4 properties (also subnet and 
  dns)
- Change Hostname through system about page (also where to add to domain)

***Test connectivity***

3. Server core/ ad01:

- sconfig to open up the gui (super easy to use from there)
- once configured, installing AD on command line is useful to put here to remember

Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

- next install forest:

Install-ADDSForest -DomainName (sam.local)

-Test to check if new domain admin 

whoami

4. mgmt01:

- sconfig again
- JOIN TO UR DOMAIN FROM HERE TRUST ME
- go to server manager gui after reboot and add rsat tools (DNS, DHCP, FST)
- Use DNS manager to add the ptr records by right clicking after creating the zone 
  w the zone creation wizard.


------------------------------------------



OTHER USEFUL STUFF

- Commands for outputting info in powershell

Get-ADComputer -Filter *
- shows ad computer info lol pretty explicit 

Get-ADUser

- don't really need to explain

Get-DnsServerResourceRecord -ZoneName (zone) -ComputerName (name) -RRType A | (format command)

- Prints out the dns info of all hostnames and ips and what not saved by the server, super useful to know if there is no gui for the server. 



