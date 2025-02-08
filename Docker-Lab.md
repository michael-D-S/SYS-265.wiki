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

# Set static ip address for enp1s0 interface
network:
    version: 2
    renderer: NetworkManager
    ethernets:
        id0:
            match:
                name: enp1s0
            dhcp4: false
            addresses:
                - 192.168.122.250/24
            nameservers:
                addresses:
                    - 192.168.122.1
            routes:
                - to: default
                  via: 192.168.122.1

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

