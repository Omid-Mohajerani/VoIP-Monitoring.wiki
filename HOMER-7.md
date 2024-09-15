Disclaimer: This is my version of the SIPcapture Homer 7 documentation. I'm using Debian 12 for this setup. For the official instructions and the latest updates, make sure to check out the official Homer 7 guide at https://github.com/sipcapture/homer.

## Installation on Debian 12

### Install docker and docker-compose 

```
apt install -y docker.io
apt install -y docker-compose
systemctl enable docker
systemctl start docker
```
### Homer7 Docker Install:
```
cd /usr/src/
git clone https://github.com/sipcapture/homer7-docker
cd homer7-docker/heplify-server/hom7-prom-all
docker-compose up -d
```

### Check containers

Check if all containers are running using "docker ps" command
```
root@watch:~# docker ps
CONTAINER ID   IMAGE                       COMMAND                  CREATED       STATUS                 PORTS                                                                                                                          NAMES
8e388519ddfc   sipcapture/webapp           "/docker-entrypoint.…"   3 hours ago   Up 3 hours             0.0.0.0:9080->80/tcp, :::9080->80/tcp                                                                                          homer-webapp
747b04040580   sipcapture/heplify-server   "./heplify-server"       3 hours ago   Up 3 hours             9090/tcp, 0.0.0.0:9060-9061->9060-9061/tcp, 0.0.0.0:9060->9060/udp, :::9060-9061->9060-9061/tcp, :::9060->9060/udp, 9096/tcp   heplify-server
513ce3e35281   prom/node-exporter:latest   "/bin/node_exporter …"   3 hours ago   Up 3 hours             9100/tcp                                                                                                                       nodeexporter
f686960b815a   prom/alertmanager:latest    "/bin/alertmanager -…"   3 hours ago   Up 3 hours             9093/tcp                                                                                                                       alertmanager
88a02da85435   postgres:11-alpine          "docker-entrypoint.s…"   3 hours ago   Up 3 hours (healthy)   5432/tcp                                                                                                                       db
5a49fd2c2550   prom/prometheus:latest      "/bin/prometheus --c…"   3 hours ago   Up 3 hours             9090/tcp                                                                                                                       prometheus
62bb63fb5784   grafana/grafana:master      "/run.sh"                3 hours ago   Up 3 hours (healthy)   0.0.0.0:9030->3000/tcp, :::9030->3000/tcp                                                                                      grafana
3372134e9af7   grafana/loki                "/usr/bin/loki -conf…"   3 hours ago   Up 3 hours             0.0.0.0:3100->3100/tcp, :::3100->3100/tcp                                                                                      loki
```