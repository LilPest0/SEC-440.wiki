# Web Application and Database Redundancy

### u1,2,3 Setup
```
sudo hostnamectl set-hostname db0x-benji
```
- Connect each box to LAN network adapter
- Set hostnames to `db01-benji`, `db02-benji`, & `db03-benji`, respectively

### Networking for new db Boxes

- On each db0x Box-
```
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/bc4d399c-8a1e-4a4a-b93c-6055344a9aa5)

Scheme:

- db01-benji - 10.0.5.201
- db02-benji - 10.0.5.202
- db03-benji - 10.0.5.203

- On each box:
```
sudo apt clean
sudo apt install mariadb-server
sudo apt install galera-4
sudo nano /etc/mysql/mariadb.conf.d/60-galera.cnf
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b20c413f-9ad8-4374-81e9-51ef07fdcaf4)

```
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
- Comment out `#bind-address = 127.0.0.1`
- Exit and save

![image](https://github.com/LilPest0/SEC-440/assets/90120192/32f8b499-f30d-4012-849e-be68a1f27bd9)

- Once galera cluster is working, on u1 run `mariadb-secure-installation` to secure your database and set a root password (can allow root remote logins).  It should synchronize across u2 and u3.  Test by accessing mysql (mysql -u root -p) with your new password on each server






