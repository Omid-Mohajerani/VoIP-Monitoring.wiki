## 1. Download Node Exporter
```
curl -s https://api.github.com/repos/prometheus/node_exporter/releases/latest| grep browser_download_url|grep linux-amd64|cut -d '"' -f 4|wget -qi -
```
## 2. Extract the downloaded file:
```
tar -xvf node_exporter-*.linux-amd64.tar.gz
```
## 3. Move the Node exporter service file to bin directory:
```
sudo mv node_exporter-*.linux-amd64/node_exporter /usr/local/bin/
```
## 4. Create a user to run the Node Exporter service
```
sudo useradd -rs /bin/false node_exporter
```
## 5. Create Systemd service file:
```
sudo nano /etc/systemd/system/node_exporter.service
```
Copy and paste the following lines:
```
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```


