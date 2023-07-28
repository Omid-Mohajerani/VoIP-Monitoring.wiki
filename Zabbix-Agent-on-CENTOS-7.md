### Add Zabbix Agent Repo 
ssh to your server and add Zabbix agent repo:
```console
rpm -Uvh https://repo.zabbix.com/zabbix/4.0/rhel/7/x86_64/zabbix-release-4.0-1.el7.noarch.rpm
```

### Installing Zabbix Agent 
```console
yum install zabbix-agent -y
```

### Edit Zabbix agent configuration file 
```console 
vim /etc/zabbix/zabbix_agentd.conf
 
```
### Change zabbix-agent parameters

Change "Server" and "Server Active" from "127.0.0.1" to your Zabbix server IP Address.
```
Server=164.92.168.242
```
```
ServerActive=164.92.168.242 
```
### Change hostname to the hostname of your Linux system. The default is "Zabbix server" that you need to change it
```
hostname=FreePBX-SERVER-01
```