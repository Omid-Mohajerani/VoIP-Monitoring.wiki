## Database installation and Configuration 
### Step 1: System Upgrade
```
sudo apt update
sudo apt upgrade
sudo reboot
```
### Step 2: Install required packages
```
sudo apt-get install curl software-properties-common dirmngr
```
### Step 3: Add MariaDB Signing Key and APT Repository

```
curl -LsS -O https://downloads.mariadb.com/MariaDB/mariadb_repo_setup
sudo bash mariadb_repo_setup --os-type=debian  --os-version=buster --mariadb-server-version=10.6
wget http://ftp.us.debian.org/debian/pool/main/r/readline5/libreadline5_5.2+dfsg-3+b13_amd64.deb
sudo dpkg -i libreadline5_5.2+dfsg-3+b13_amd64.deb
```
### Step 4: Install MariaDB on Debian 11
```
sudo apt-get update
sudo apt-get install mariadb-server mariadb-client
```
### Step 5: change auth method for root@localhost user from unix_socket to mysql_native_password type with no password
```
mysql
```
```
MariaDB> ALTER USER root@localhost IDENTIFIED VIA mysql_native_password;
MariaDB> SET PASSWORD = PASSWORD("");
MariaDB> FLUSH PRIVILEGES;
```
### Step 6: Set mariadb's config
in /etc/mysql/mariadb.conf.d/50-server.cnf edit [mysqld] section and add options
```
vim /etc/mysql/mariadb.conf.d/50-server.cnf
```
```
innodb_flush_log_at_trx_commit = 2
innodb_file_format = barracuda
innodb_buffer_pool_size ​= 8GB
#starting from mariadb 10.6 is necesasry to disable read-only for compressed tables
innodb_read_only_compressed=OFF
```
### Step 7: Restart mariadb service
service mariadb restart

### Step 8: create database needed for voipmonitor
```
mysqladmin create voipmonitor
```

