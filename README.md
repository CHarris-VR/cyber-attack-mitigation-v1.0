# Cyber Attack Mitigation V1

- I've been making a minecraft server for friends while managing the server on a linux installation of Proxmox (Debian) 8.4 and hosting an FTP service for transfers of data from server to one of the system admins on the server.
- Nothing has been wrong at all on the services however I noticed something strange in the logs when setting things up:


## Strange Logs
- at 7:16:04 ET I noticed a strange set of logs on proxmox when logging on.
- The clear signs of a password spayer attempt through a botnet on a vpn service was being used to attack my server!
- I was mildly confused as to what was happening at first but quickly was able to identify the issue and stop it. 
![Cyberattack](Cyberattack1.png)
