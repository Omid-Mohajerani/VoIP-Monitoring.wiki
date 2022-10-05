Link to related youtube Video on my channel : https://www.youtube.com/watch?v=UmhhDwknsjc

## 1. Add a new system user

add a group called Prometheus:
```
sudo groupadd --system prometheus
```
add a user and assign it to the group created above with no login rights.
```
sudo useradd -s /sbin/nologin --system -g prometheus prometheus
```
## 2. Create a user directory for Prometheus

```
sudo mkdir /etc/prometheus
```
```
sudo mkdir /var/lib/prometheus
```
## 3. Download Prometheus Monitoring 

For the latest version, you can visit its[ website download page.](https://prometheus.io/download/) or use the command line method:

```
curl -s https://api.github.com/repos/prometheus/prometheus/releases/latest|grep browser_download_url|grep linux-amd64|cut -d '"' -f 4|wget -qi -
```
To list all files in the current directory:
```
ls
```
extract the Prometheus tar file
```
tar -xvf prometheus-2.37.1.linux-amd64.tar.gz
```
Move the extracted files to the directory we have created:

```
sudo mv prometheus-2.37.1.linux-amd64 /etc/prometheus
```
Now give directories permission to the created Prometheus user:
```
sudo chown prometheus:prometheus /etc/prometheus

sudo chown prometheus:prometheus /var/lib/prometheus

sudo chown -R prometheus:prometheus /etc/prometheus/consoles

sudo chown -R prometheus:prometheus /etc/prometheus/console_libraries

```
## 4. Configure Prometheus files and script

```
sudo cp /etc/prometheus/prometheus /usr/local/bin/
sudo cp /etc/prometheus/promtool /usr/local/bin/
```
## 5. Install Prometheus Systemd Service on Debian 11

sudo nano /etc/systemd/system/prometheus.service

```
[Unit]
Description=Prometheus
Documentation=https://prometheus.io/docs/introduction/overview/
Wants=network-online.target
After=network-online.target
[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
--config.file /etc/prometheus/prometheus.yml \
--storage.tsdb.path /var/lib/prometheus/ \
--web.console.templates=/etc/prometheus/consoles \
--web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```

Save the file by pressing Ctrl+O, hit the Enter key, and then use Ctrl+X to exit the file.

## 6. Start and enable Prometheus

```
sudo systemctl daemon-reload

sudo systemctl enable --now prometheus
```
Check the status of service:
```
systemctl status prometheus
```
## 7. Access web interface

Point to http://server-ip-address:9090

Note: Replace, server-ip-addresswith the actual Ip-address of your Server. Also, make sure the 9090 is open in the firewall:

```
sudo ufw allow 9090
```


***

Source: https://www.how2shout.com/linux/how-to-install-prometheus-in-debian-11-or-ubuntu-20-04/