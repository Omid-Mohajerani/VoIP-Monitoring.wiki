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