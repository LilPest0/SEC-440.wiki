# Project 2 - Web Redundancy
## Project Plan:
1. Setup web02
- Install apache
- Create http pages for web01 and web02 showing their hostnames
2. Add vyos1&2 to OPT network, add OPT setting to vyos
3. Add ha1&2 to OPT network
4. Configure VRRP for OPT
5. ha1&2
- Set hostnames and IPs on ha1&2
- Deploy keepalived for ha1&2
6. Change port forwarding
7. Deploy VRRP on ha proxies

## web02 Setup
- In vcenter, change your network adapter to the LAN network
![image](https://github.com/LilPest0/SEC-440/assets/90120192/18dbfe7c-5f1f-484a-b3b8-f53d94264af5)

- Log in and go to `nmtui`
- `Edit Connection`
![image](https://github.com/LilPest0/SEC-440/assets/90120192/558d55b0-df6f-428a-ab4a-8b61834a0bda)

- Exit, and hit `Set System Hostname`
![image](https://github.com/LilPest0/SEC-440/assets/90120192/0b421bbb-5ea4-442c-a336-be90de24aeb7)

- Exit out and test internet connection with `ping 8.8.8.8'
![image](https://github.com/LilPest0/SEC-440/assets/90120192/f0ebbd30-9bff-45e6-a30a-f427112a5b0a)

### web02 Apache Installation
```
sudo yum update
yum install httpd
systemctl start httpd
systemctl enable httpd.service
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

## Create web01 and web02 Webpages
- Go to web01
```
cd /var/www/html
nano index.html
```
- Type message to be displayed `web01-benji`

- Go to web02
```
cd /var/www/html
nano index.html
```
- Type message to be displayed `web02-benji`

## Join vyos1&2 to OPT Network
- In vcenter, add a new network adapter to vyos1. Set it to the OPT network
![image](https://github.com/LilPest0/SEC-440/assets/90120192/b140a794-cc72-4e43-aa25-8916f27bde8b)

- In vcenter, add a new network adapter to vyos2. Set it to the OPT network
![image](https://github.com/LilPest0/SEC-440/assets/90120192/9f6779e5-d816-4ba5-841a-4169d80233d1)

## Join ha1&2 to OPT Network
- In vcenter, set the network adapter on ha1 to OPT
![image](https://github.com/LilPest0/SEC-440/assets/90120192/853cad14-5ac4-49a8-8a8d-2d8f28258b51)

- In vcenter, set the network adapter on ha2 to OPT
![image](https://github.com/LilPest0/SEC-440/assets/90120192/99e30f7c-94ea-41f4-b22a-8cbc5db318db)

## vyos Config

vyos1:
```
show interfaces
conf
set interfaces ethernet eth2 description "To OPT"
set interfaces ethernet eth2 address 10.0.6.2/24
commit
save
show interfaces
conf
set nat source rule 20 description "NAT from OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
commit
save
show nat source rule 20
set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
commit
save
show service
ping google.com
```
![image](https://github.com/LilPest0/SEC-440/assets/90120192/1e5c7dc3-b5a9-4878-8732-9deebc22eda3)

vyos2:
```
show interfaces
conf
set interfaces ethernet eth2 description "To OPT"
set interfaces ethernet eth2 address 10.0.6.3/24
commit
save
show interfaces
conf
set nat source rule 20 description "NAT from OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
commit
save
show nat source rule 20
set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
commit
save
show service
ping google.com
```
![image](https://github.com/LilPest0/SEC-440/assets/90120192/c2314844-e120-48e9-bf8d-abd50d61a4e0)

## Setup VRRP 
- Setup VRRP group on vyos1
```
conf
set high-availability vrrp group OPT vrid 30
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT priority '200'
set high-availability vrrp group OPT address 10.0.6.1/24
show high-availability vrrp
commit
save
exit
show vrrp
```
![image](https://github.com/LilPest0/SEC-440/assets/90120192/3cda4d9a-d28c-4e49-a52b-ddd770595609)

- Setup VRRP group on vyos2
```
conf
set high-availability vrrp group OPT vrid 30
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT priority '100'
set high-availability vrrp group OPT address 10.0.6.1/24
show high-availability vrrp
commit
save
exit
show vrrp
```
![image](https://github.com/LilPest0/SEC-440/assets/90120192/227111e6-1e09-41b7-a8c2-710d3e92a3a0)

## Set Hostnames and IPs on ha1&2
- On ha1:
```
hostnamectl set-hostname ha1-benji
sudo nano /etc/netplan/*.yaml 
```
![image](https://github.com/LilPest0/SEC-440/assets/90120192/4517f743-d2e7-4505-9b2e-b6263beb7836)

```
sudo netplan apply
```

- On ha2:
```
hostnamectl set-hostname ha2-benji
sudo nano /etc/netplan/*.yaml 
```
![image](https://github.com/LilPest0/SEC-440/assets/90120192/fede9835-b6af-4a19-ade5-16d8db303517)

```
sudo netplan apply
```
## Deploy keepalived for ha1&2
- On ha1:
```
sudo apt update
sudo apt install -y haproxy
sudo nano /etc/haproxy/haproxy.cfg
```

- Type this at end of cfg file:
```
frontend myweb
bind *:80
option tcplog
mode tcp
default_backend web-servers
backend web-servers
mode tcp
balance roundrobin
option tcp-check
server web01 10.0.5.100:80 check fall 3 rise 2
server web02 10.0.5.101:80 check fall 3 rise 2
```

- Save nano file
```
sudo systemctl restart haproxy
sudo systemctl enable haproxy
sudo systemctl status haproxy
sudo apt update 
sudo apt install -y keepalived
sudo nano /etc/keepalived/keepalived.conf
```

- Type this in conf file:
```
vrrp_script chk_haproxy {
    script "killall -0 haproxy"
    interval 2
    weight 2
}
vrrp_instance VI_1 {
    interface ens160
    state MASTER
    priority 200       
    virtual_router_id 51
    smtp_alert          
    authentication {
        auth_type AH
        auth_pass password
    }
    virtual_ipaddress {
10.0.6.10/24
    }
    track_script {
        chk_haproxy
    }
}
```
- Save nano file
```
sudo systemctl restart keepalived
sudo systemctl enable keepalived
reboot
```

- On ha2:
```
sudo apt update
sudo apt install -y haproxy
sudo nano /etc/haproxy/haproxy.cfg
```

- Type this at end of cfg file:
```
frontend myweb
bind *:80
option tcplog
mode tcp
default_backend web-servers
backend web-servers
mode tcp
balance roundrobin
option tcp-check
server web01 10.0.5.100:80 check fall 3 rise 2
server web02 10.0.5.101:80 check fall 3 rise 2
```

- Save nano file
```
sudo systemctl restart haproxy
sudo systemctl enable haproxy
sudo systemctl status haproxy
sudo apt update 
sudo apt install -y keepalived
sudo nano /etc/keepalived/keepalived.conf
```

- Type this in conf file:
```
vrrp_script chk_haproxy {
    script "killall -0 haproxy"
    interval 2
    weight 2
}
vrrp_instance VI_1 {
    interface ens160
    state BACKUP
    priority 100       
    virtual_router_id 51
    smtp_alert          
    authentication {
        auth_type AH
        auth_pass password
    }
    virtual_ipaddress {
10.0.6.10/24
    }
    track_script {
        chk_haproxy
    }
}
```

- Save nano file
```
sudo systemctl restart keepalived
sudo systemctl enable keepalived
reboot
```

## Port Forwarding
- Execute on vyos1 and vyos2:
```
set nat destination rule 10 translation address 10.0.6.10
```

## Demo
- xubuntu-wan
```
curl 10.0.17.104
curl 10.0.17.104
```

- On xubuntu-lan, ssh into vyos1, vyos2, ha1 & ha2 with 4 separate terminals
T1: `ssh vyos@10.0.17.14`

T2: `ssh vyos@10.0.17.74`

T3: `ssh champuser@10.0.6.11`

T4: `ssh champuser@10.0.6.12`

- Bring down vyos1

T1 (vyos1): `show vrrp`

T2 (vyos2): `show vrrp`

T1 (vyos1): `poweroff`

T2 (vyos2): `show vrrp`

- On xubuntu-wan:
```
curl 10.0.17.104
curl 10.0.17.104
```

- Open another terminal on xubuntu-lan, and ssh into web01
- Shutdown ha1
```
sudo ssh root@10.0.5.100
sudo shutdown -h now
```

- While web01 is down, test connectivity on xubuntu-wan
```
curl 10.0.17.104
curl 10.0.17.104
```

- On xubuntu-lan

T3 (ha1): `ip a`

T4 (ha2): `ipa`

T3 (ha1): `sudo shutdown -h now`

T4 (ha2): `ipa`

- On xubuntu-wan
```
curl 10.0.17.104
curl 10.0.17.104
```
