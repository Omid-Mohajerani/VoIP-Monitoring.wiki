We have learned [What is VoIP Monitor](https://www.youtube.com/watch?v=klcd0Dmg9k4), Its architecture, and [how we can install it on Debian Linux](https://www.youtube.com/watch?v=x0gNUcV41Fg). Now it's time to learn how to install VoIP Monitor Sensor or Sniffer. 

Before We go into the installation steps, I want to recap different modes of VoIP Monitor Sensor installations in our telephony network. 
![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/VoIPMonitor_senors.png?raw=true)


```
CREATE USER  'fs'@'localhost' IDENTIFIED BY 'mypass';
GRANT ALL ON *.* to 'fs'@'139.59.210.202' IDENTIFIED BY 'mypass' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```
test connection
```
mysql  -u fs -h  159.89.4.250 -p
```

