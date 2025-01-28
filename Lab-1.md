Michael Sargent
SYS-265-01, 1/14/2025 

-----
#  Lab01 ,Tech Journal
-----
`Overview:`

Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.


## Logins for future labs:`

Admin Login: **@dm1n**

pfsense admin: **refer to Canvas**

## Trouble Shooting:`

Some issues I encounter within this lab were: 

- My AD01 machine was misconnected to the MGMT01 machine, and did had itself as the domain controller and would not load as the MGMT01 machine lacked the proper authentication. This was a simple fix as i just reverted the machine and began again following much closer attention to the connection phase and made sure to not make it the domain controller.

- There was also the issues of me trying to jump ahead and making PTR records before I was supposed to and confusing the DNS with multiple records for the same machine and messing up the call backs for said records. This was fixed by restarting the records creation section and not jumping the gun. "note to self: do not make records before connection the machine that has the DNS installed to the domain"

- The final struggle I had with this lab the was more of a hiccup for about 20 minutes was in creating Deliverable 5. which asked to the PTR records on the DNS, I forgot to change the zone from michael.local to the 5.0.10.in-addr.arpa zone and thus was not able to get the appropriate records to show.

### What to learn more about:`

- Look into how to pull up the PTR records: "Changing the Zone to be 5.0.10.addr-arpa will yield the appropriate records in the following command, GET-DnsServerResourceRecord -ZoneName *** -ComputerName ad01-michael -RRType PTR

- How to change the domain without using the terminal: "This can be done either through the command sconfig or through control panel and selecting system and the change computer name section.

- How to better filter with the GET command:

"Depending on the "Get" command, you can use various parameters to filter data, such as:
"Name": To filter by name (e.g., "Get-Service -Name 'Windows Update'") 
"ID": To filter by a specific ID (e.g., "Get-EventLog -InstanceId 1023") 
"Property": To filter based on a property value (e.g., "Get-ChildItem -Filter *.txt" to get only text files) 
Pipeline Functionality:
The "Get" command often outputs data that can be further filtered using other commands in the pipeline, allowing for complex filtering logic by combining multiple "Get" commands with other PowerShell functions like "Where-Object". "

