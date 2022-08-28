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