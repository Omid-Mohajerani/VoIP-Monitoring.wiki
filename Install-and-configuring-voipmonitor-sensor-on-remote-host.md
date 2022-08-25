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

