## Step 1: Install the Agent 
```shell
zypper install zabbix-agent
```

## Step 2: Specify the Server 
edit /etc/zabbix/zabbix-agentd.conf with any file editor
```shell
vim /etc/zabbix/zabbix-agentd.conf
```
Point the Server and Active Server to the Monitoring Server

```shell
Server=135.181.97.24
ServerActive=135.181.97.24
```


## Step 4: Change the hostname 
```shell
Hostname=devdialer01
```

[Sample zabbix-agentd.conf file ](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/Files/Zabbix-Agent/zabbix-agentd.conf)

## Step 5: enable and start the service 
```shell
systemctl start zabbix-agentd.service
systemctl enable zabbix-agentd.service
```


in New VICIBOX

```
systemctl enable zabbix_agentd.service
systemctl start zabbix_agentd.service
systemctl status zabbix_agentd.service
```