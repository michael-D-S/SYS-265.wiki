Michael Sargent
SYS-265-01, 2/8/2025 

-----
#  Docker-Lab ,Tech Journal
-----
`Overview:`

Our goal is to build a Docker machine with docker containers of WordPress installed and properly configure them and demo them as well.


## Logins for future labs:`

User: michael-adm

Password: @dm1n.10g1n

## Trouble Shooting:`

Some issues I encounter within this lab were: 

- The web app that the documentation asks you to install does not work as the application is no longer supported and thus has no files to pull for the install. This was fixed as I just used WordPress instead for deliverable 9 as it also shows the required information.

### What to learn more about:`

. configure networking and netplan on your Ubuntu system.

- In order to configure your network on an ubuntu machine you need to use the netplan command and the config file. 

example pulled from (https://linuxconfig.org/netplan-network-configuration-tutorial-for-beginners):

# Set interface
network:
    version: 2
    renderer: NetworkManager
    ethernets:
        id0:
            match:
                name: enp1s0
            dhcp4: false
            addresses:
                - (your IP address)
            nameservers:
                addresses:
                    - (DNS Server Address)
            routes:
                - to: default
                  via: (Default gateway)

. The differences in adding a sudo user as well as 

- In order to add a sudo user in Ubuntu it is different than in a normal Linux system. 
here is how:

1. adduser (username)
 You will be prompted to create and verify a password for the user:
2.  usermod -aG sudo (username)
3. su (username)
4. sudo ls -la /root
 this will only work if you are a user with root permissions.

. some of the frequently used docker commands you have been exposed to.  

- docker run: will pull the image and run it on the host given the proper config
- docker images: lists the downloaded images on the machine
- docker-compose --version: shows the current version of docker running
- docker --help: lists all the commands that docker can use.

### Documentation:

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ac9161d7-7fff-a25c-b7fe-69ecc7c57c30"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">New VM: docker01</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">IP Address: 10.0.5.12</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Hostname: docker01-yourname&nbsp;</span></p><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">
💡This may prove more interesting than first expected, since your docker system is running Ubuntu 20.04 cloud server.  You will need to figure out how to use:netplan to configure a static IP address using /etc/neplan/00-installer-config.yamlupdate cloud.cfg to save the new hostnamemanually update the hostnamethe hosts file
--


</div></b><!--EndFragment-->
</body>
</html>
New VM: docker01
IP Address: 10.0.5.12
Hostname: docker01-yourname 


💡This may prove more interesting than first expected, since your docker system is running Ubuntu 20.04 cloud server.  

You will need to figure out how to use:
* netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml
* update cloud.cfg to save the new hostname
* manually update the hostname
* the hosts file


Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH … just via Ubuntu and not CentOS. 

Note: Ubuntu has different groups for admins than CentOS. (Hint: use the id command as champuser to figure out what groups your named admin should be in)

Deliverable 1.  Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu. 

Install Docker
Follow the instructions for steps 1-3 on [Digitalocean.com Community - How To Install and Use Docker on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

Deliverable 2.  Confirm the Docker Service is running and provide a screenshot similar to the one below:


Deliverable 3.  Confirm that your sudo user can access and print out version information using a screenshot similar to the one below

Docker Hello-World
Deliverable 4.  After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened? 

Install Docker-Compose
Complete Step 1 in the following [instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) to install docker-compose.

Deliverable 5.  Provide a screenshot similar to the one below that shows the docker-compose version.



Hello SYS-265
The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

Deliverable 6.  Provide a screenshot similar to the one below showing your "Hello Message":



You can list the downloaded images on docker01 via the following command.
![image](https://github.com/user-attachments/assets/16d6f1d1-b9f0-449b-bca1-42670bd65060)

Docker Arch Linux Container
The following commands will:
Print out the current version of Ubuntu on docker01.
Print out the current version of docker01's linux kernel.
Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.
Print out the kernel being used by the Ubuntu container.
Deliverable 7.  Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?



Docker Web Application
The following command will pull down the image, application and dependencies associated with a simple python web application.

![image](https://github.com/user-attachments/assets/f3ec559a-4db8-4f97-ba68-f2565b2885c2)


Deliverable 8.  Research the docker run command.  What does the -d and -P mean?
Docker Networking
Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.


We will call this “PortX” since we are rather creative. 

Docker has configured packet forwarding on your base OS.  In this case, traffic destined to host port PortX/tcp will be sent to the containerized application listening on 5000/tcp.  You will need to allow the port (32770/tcp in this case) that shows up in docker ps through your firewalld firewall and reload.

Deliverable 9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)




Stop the testapp.


Dockerized Wordpress
In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new wordpress image.Tip: There are plenty of related sites to achieve this.

💣Typing a docker-compose.yml file by hand can be an exercise in frustration if this is the first time you've done it.  The yml markup parsing is strictly enforced by docker-compose and is very easy to get wrong.  Absolutely never use a tab.  Figure out how you can copy paste into a file.




















































































