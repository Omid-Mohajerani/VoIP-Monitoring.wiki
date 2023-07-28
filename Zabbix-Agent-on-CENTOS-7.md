### 1 - Adding Zabbix Agent Repo 
ssh to your server and add Zabbix agent repo:
```console
rpm -Uvh https://repo.zabbix.com/zabbix/4.0/rhel/7/x86_64/zabbix-release-4.0-1.el7.noarch.rpm
```

### 2 - Installing Zabbix Agent 
```console
yum install zabbix-agent -y
```

### 3 - Edititing Zabbix agent configuration file 
```console 
vim /etc/zabbix/zabbix_agentd.conf
 
```
#### Changing zabbix-agent Sever parameters

Change "Server" and "Server Active" from "127.0.0.1" to your Zabbix server IP Address.
```
Server=164.92.168.242
```
```
ServerActive=164.92.168.242 
```
#### Change hostname 
To the hostname of your Linux system. The default is "Zabbix server" that you need to change it
```
hostname=FreePBX-SERVER-01
```
### 4 - Enabling and starting Service
enable zabbix-agent service
```console
systemctl enable zabbix-agent
```
start zabbix-agent service
```console
systemctl start zabbix-agent
```