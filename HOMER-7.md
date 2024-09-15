How to install 


```
apt install -y docker.io
apt install -y docker-compose
systemctl enable docker
systemctl start docker
```
```
cd /usr/src/
git clone https://github.com/sipcapture/homer7-docker
cd homer7-docker/heplify-server/hom7-prom-all
docker-compose up -d
```