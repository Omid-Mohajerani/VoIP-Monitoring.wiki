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
Verify if the zabbix-agent service is running
```console
[root@freepbx ~]# systemctl status zabbix-agent
● zabbix-agent.service - Zabbix Agent
   Loaded: loaded (/usr/lib/systemd/system/zabbix-agent.service; enabled; vendor preset: disabled)
   Active: active (running) since Fri 2023-07-28 06:39:52 UTC; 5s ago
  Process: 4770 ExecStop=/bin/kill -SIGTERM $MAINPID (code=exited, status=0/SUCCESS)
  Process: 4772 ExecStart=/usr/sbin/zabbix_agentd -c $CONFFILE (code=exited, status=0/SUCCESS)
 Main PID: 4774 (zabbix_agentd)
   CGroup: /system.slice/zabbix-agent.service
           ├─4774 /usr/sbin/zabbix_agentd -c /etc/zabbix/zabbix_agentd.conf
           ├─4775 /usr/sbin/zabbix_agentd: collector [idle 1 sec]
           ├─4776 /usr/sbin/zabbix_agentd: listener #1 [waiting for connectio...
           ├─4777 /usr/sbin/zabbix_agentd: listener #2 [waiting for connectio...
           ├─4778 /usr/sbin/zabbix_agentd: listener #3 [waiting for connectio...
           └─4779 /usr/sbin/zabbix_agentd: active checks #1 [idle 1 sec]
```
