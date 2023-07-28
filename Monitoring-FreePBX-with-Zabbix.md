## 1 - Installing Zabbix Agent
In order to monitor general FreePBX system performance such as CPU, Load, Disk usage, etc we will use zabbix-agent. Here you will find how to install Zabbix-agent on CENTOS 7 which is the default FreePBX Distro as of today 28th July 2023.

[Zabbix Agent on CENTOS 7](https://github.com/Omid-Mohajerani/VoIP-Monitoring/wiki/Zabbix-Agent-on-CENTOS-7)

## 2 - Creating AMI User
Zabbix uses Asterisk Manager Interface or AMI to read the information from the asterisk. In order to create an AMI user in FreePBX

Select Settings - Asterisk Manager Users

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX001.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX002.png?raw=true)

Create a new user, Choose a secure password, and replace 127.0.0.1 with your Zabbix Server IP Address in the Permit field.

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX003.png?raw=true)

## 3 - Adding FreePBX host in Zabbix

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX004.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX005.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX006.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX007.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX008.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX009.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX010.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX011.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX012.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX013.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX014.png?raw=true)

![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/Zabbix-FreePBX015.png?raw=true)
