Michael Sargent
SYS-265-01, 2/15/2025

-----
#  Git + Linux SSH Script ,Tech Journal
-----
`Overview:`
Within this lab I set up my git repositories to link with my machines using git. I was also able to make a script to make a user that can log in without a password to easy access of machines, as well as made a private key to use with web01.

## Trouble Shooting:`
- The main issue I had with the lab was authentication between GitHub and my docker01 machine, after some research i discovered that the issue was that git no longer supports a username and password authentication. I circumnavigated this issue by creating ssh key for the communication between GitHub and doecker01. 
### What to learn more about:`
## How to make and share an ssh key with GitHub:
