# Web Application and Database Redundancy

### u1,2,3 Setup
```
sudo hostnamectl set-hostname db0x-benji
```

- Set hostnames to `db01-benji`, `db02-benji`, & `db03-benji`, respectively

### Networking for new db Boxes

- On each db0x Box-
```
sudo nano /etc/netplan/00-installer-config.yaml
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/bc4d399c-8a1e-4a4a-b93c-6055344a9aa5)

Scheme:

- db01-benji - 10.0.5.201
- db02-benji - 10.0.5.202
- db03-benji - 10.0.5.203

- On each box:
```
sudo apt install mariadb-server
sudo apt install galera-4
sudo nano /etc/mysql/mariadb.conf.d/60-galera.cnf
```





