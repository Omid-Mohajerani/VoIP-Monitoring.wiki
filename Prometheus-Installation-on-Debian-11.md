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
