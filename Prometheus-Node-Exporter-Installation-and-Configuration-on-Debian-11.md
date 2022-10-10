Link to related youtube Video on my channel: https://www.youtube.com/watch?v=qNqaeTymTEE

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
Save the file- Ctrl+O hit the Enter key, and exit – Ctrl+X.

## 6. Start and enable the service
```
sudo systemctl daemon-reload
```
```
sudo systemctl enable --now node_exporter
```
Check Status:
```
systemctl status node_exporter
```
## 7. Open port 9100 in the firewall
```
sudo ufw allow 9100
```
## 8. Add Target machine Ip-address in the prometheus.yml Server
Now, again access your Debian which is running the Prometheus server command line and edit its YML file.
```
sudo nano /etc/prometheus/prometheus.yml
```
And Edit the job "prometheus"
```
- job_name: 'node_exporter_metrics'
     static_configs:
      - targets: ["192.168.0.1:9090"]
```
## 9. Check Prometheus YMKL is valid or not
```
promtool check config /etc/prometheus/prometheus.yml
```
## 10. Restart Prometheus Server
```
sudo systemctl restart prometheus
```
check the service status:
```
systemctl status prometheus
```
## 11. Monitor the target machine in Prometheus web UI
Go to the web interface, for that again open the browser and point it to http:server-ip-adderess:9090/targets


***

Source: https://www.how2shout.com/linux/how-to-install-prometheus-in-debian-11-or-ubuntu-20-04/