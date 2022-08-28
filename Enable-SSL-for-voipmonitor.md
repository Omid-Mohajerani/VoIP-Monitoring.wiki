## Step 1 — Installing Certbot
The first step to using Let’s Encrypt to obtain an SSL certificate is to install the Certbot software on your server.

This tutorial follows [the Certbot documentation’s recommendation](https://certbot.eff.org/docs/install.html#snap) of installing the software on Debian by using [snappy](https://snapcraft.io/about), a package manager developed for Linux systems that install packages in a format referred to as snaps. You can install Certbot from the default Debian repositories using apt, but this will install an older version (version 1.12.0) than the Certbot snap (version 1.29.0, the latest version as of this writing).

```
sudo apt update
sudo apt install snapd
sudo snap install core
sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```
## Step 2 — Setting Up the SSL Certificate
vim /etc/apache2/sites-available/your_domain.conf
```
vim /etc/apache2/sites-available/voipmonitor.omid.blog.conf
```
```
<VirtualHost *:80>
  ServerAdmin omid.mohajerani@gmail.com
  ServerName omid.blog
  ServerAlias voipmonitordemo.omid.blog
  DocumentRoot /var/www/html
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
Verify the syntax of your configuration edits:
```
sudo apache2ctl configtest
```
## Step 3 - Enabling the Domain Configuration
sudo a2ensite sample.com.conf 
```
sudo a2ensite voipmonitordemo.omid.blog
```
Disable the default Apache Configuration by running below mentioned command:
```
sudo a2dissite 000-default.conf 
```
```
cp voipmonitordemo.omid.blog.conf ../sites-enabled/
```
New changes to Apache are made applicable by running below mentioned command:
```
sudo systemctl restart apache2 
```
## Step 4 — Obtaining an SSL Certificate
The Apache plugin will take care of reconfiguring Apache and reloading the configuration whenever necessary. To use this plugin, run the following:

sudo certbot --apache -d your_domain 

```
sudo certbot --apache -d voipmonitordemo.omid.blog
```
![](https://github.com/Omid-Mohajerani/VoIP-Monitoring/blob/main/screenshots/voipmonitor_ssl_01.png?raw=true)