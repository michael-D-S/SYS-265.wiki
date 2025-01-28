Michael Sargent
SYS-265-01, 1/26/2025 

-----
# Lab02 ,Tech Journal
-----
`Overview:`
In this lab, I am going to configure SNMP services on fw01, web01 and ad01. As well as configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.

## Logins for future labs:`

web01-michael: 
> Username: michael-adm
> Password: R00t.10g1n

nmon01-michael:
> Username: michael-adm
> Password: R00t.10g1n

## Trouble Shooting:`

> Configuration of the /etc/snmp/snmpd.conf file on web01-michael, this was due to a permissions error on my part and not the proper deletion of the original file. This was causing the Community of SYS265 to not properly pass on web01-michael when queried.

> The main issue of this was was configuration of the SNMP config files to allow the command snmpwalk to properly transmit between the machines nmon01-michael and both ad01-michale and web01-michael on the network.

### What to learn more about:`

SNMP (Simple, Network, Management, Protocol):

. A protocol allowing the network admins to monitor and manage network devices.

. Benefits: Real-time monitoring, scalability, and customization of the MIBs to meet the monitoring needs.

. SNMP was developed in the 1980s and is one of the most widely used network protocols today

. SNMP operates on port 161/udp 


tcpdump:

. A command that allows the user to display the TCP/IP packets being transferred/received over a network.

. Syntax for the command used for this lab to view that traffic to web01-michael was :  sudo tcpdump -1 ens192 port 161 -c10 -A


snmpwalk:

. command used to receive multiple pieces of info from a device that is running SNMP network.

. Syntax used: snmpwalk -Os -c SYS265 -v2c web01-michael system