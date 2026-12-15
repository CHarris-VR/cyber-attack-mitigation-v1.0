# Cyber Attack Mitigation V1

- I've been making a minecraft server for friends while managing the server on a linux installation of Proxmox (Debian) 8.4 and hosting an FTP service for transfers of data from server to one of the system admins on the server.
- Nothing has been wrong at all on the services however I noticed something strange in the logs when setting things up:


## Strange Logs
- at 7:16:04 ET I noticed a strange set of logs on proxmox when logging on.
- The clear signs of a password spayer attempt through a botnet on a vpn service was being used to attack my server!
- I was mildly confused as to what was happening at first but quickly was able to identify the issue and stop it. 
![Cyberattack](Cyberattack1.png)

## Cause (Thank goodness it was easy to fix.)
- Like a dummy, I forgot while I was testing the FTP server I was allowing my friend to use port 22 which while rebuilding the pc and making a new name for it on my ISP Port Forwarding firewall, I forgot the same ip was being used to the Linux box I just re-installed from Ubuntu to Linux.
- All I had to do was remove the port forwarding from port 22 (oops I know. :) ) 
- All is well and the logs look normal again.


## How I Found the Issue.

- I was trying to remember how to make a back up image of the server and decided to just take a look at the server logs. The attack has been going on for a minute but glad I knew it was something not normal happening with the specific time framing of what was going on.

## Plans for the future.
- Working on hurrying up the process for setting up a Netbird / Wireguard set up for the server.
- Disabling login auth and using SSH keys instead.
- Not having port 22 open and exposed to the world. 


## Thanks for reading!

- After having graduated from college and working on various projects I am glad to note that my lessons in class has helped me in the real world. 
- While having done projects and analyzing pcap files for classes and bootcamps, I will say this is my first actual cyber security mitigation of a real life sceanrio on my own servers and can't wait to continue learning more in the future!