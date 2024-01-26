# Network Redundancy
## xubuntu-WAN Config
- Log into machine with default credentials
- Click the spinning circle icon in the top right to configure network settings
- Configure Wired Connection with your assigned IPv4 address. Hit save when finished

![image](https://github.com/LilPest0/SEC-440/assets/90120192/bdc38f2b-bef7-4882-8e15-0a46a698a400)

- Check internet connection with `ping 8.8.8.8` in Terminal

![image](https://github.com/LilPest0/SEC-440/assets/90120192/bcbabd54-1f48-424c-bc01-da1b2b7d95c4)

## xubuntu-LAN config

- Edit settings for xubuntu-LAN from the homepage for vSphere
- Change the network adapter for xubuntu-LAN to your assigned LAN network

![image](https://github.com/LilPest0/SEC-440/assets/90120192/3c3e6863-6961-42a1-8cbe-e905b8ab7f05)

- Power on the machine and sign in with default credentials

- Click the spinning circle icon in the top right to configure network settings
- Configure Wired Connection with your assigned IPv4 address. Hit save when finished

![image](https://github.com/LilPest0/SEC-440/assets/90120192/a1b6f119-facd-4bc7-9f66-fc992c576738)

## vyos1 Config

- Edit settings for vyos1-LAN from the homepage for vSphere
- Change Network Adapter 2 to your assigned LAN network

![image](https://github.com/LilPest0/SEC-440/assets/90120192/a0504d49-259b-491e-a2a1-0a33d6d8ae60)

- Power on the machine and sign in with default credentials
- Invoke a Terminal

```
show interfaces
conf
set system host-name vyos1-benji
set interfaces ethernet eth0 description "WAN"
set interfaces ethernet eth0 address 10.0.17.14/24
set interfaces ethernet eth1 description "LAN"
set interfaces ethernet eth1 address 10.0.5.2/24
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces
set nat source rule 10 description "NAT (LAN to WAN)"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
show interfaces
ping google.com
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8ea0b957-4494-4321-9a2d-18099e205bf2)

## vyos2 Config

- Edit settings for vyos2-LAN from the homepage for vSphere
- Change Network Adapter 2 to your assigned LAN network

![image](https://github.com/LilPest0/SEC-440/assets/90120192/59e7476d-4329-4dc6-a5ab-5e2359ab5c89)

- Power on the machine and sign in with default credentials

```
show interfaces
conf
set system host-name vyos2-benji
set interfaces ethernet eth0 description "WAN"
set interfaces ethernet eth0 address 10.0.17.74/24
set interfaces ethernet eth1 description "LAN"
set interfaces ethernet eth1 address 10.0.5.3/24
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces
set nat source rule 10 description "NAT (LAN to WAN)"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
show interfaces
ping google.com
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b9ebd251-d60c-442e-8a7e-05fdaf24678f)

## web01 Config
- Edit settings from the homepage on vSphere
- Change Network Adapter 1 to your assigned LAN network

![image](https://github.com/LilPest0/SEC-440/assets/90120192/3c134f61-0d57-4001-b49f-4a18cdf596d4)### Configure web01 IP:

- Power on the machine and sign in with default credentials
- In Terminal, type `nmtui`
- Select `Edit a Connection`
- Change IPv4 to manual
- Change IPv4 address to 10.0.5.100/24
- Set 10.0.5.2 as the Gateway and DNS Servers

![image](https://github.com/LilPest0/SEC-440/assets/90120192/cd45366e-475b-410a-9f51-7ef00a0b28a2)

- Click `OK`
- On the main menu, select `Set System Hostname` and change it to web01-benji
- Quit

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8892e271-6f7e-41ac-b879-8ebc655edf40)

## Port Forwarding, HTTP to web01

- On vyos1, open Terminal
```
conf
show nat destination
set nat destination rule 10 destination port 80
set nat destination rule 10 description "HTTP to web01 on WAN"
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 10 translation port 80
show nat destination rule 10
commit
save

set nat destination rule 20 destination port 22
set nat destination rule 20 description "SSH to web01 on WAN"
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
set nat destination rule 20 translation port 22
show nat destination rule 20
commit
save
```

- ^ Repeat above on vyos2
- On web01, test Internet connection with `ping 8.8.8.8`

![image](https://github.com/LilPest0/SEC-440/assets/90120192/51a03b26-738c-4837-a110-8b5109aca0f3)

## MFA

- On web01:
```
sudo yum search epel
sudo yum install epel-release
sudo yum install google-authenticator qrencode-libs
yum install google-authenticator
google-authenticator
```
- Open Google Authenticator on a smartphone, and click the `+` sign
- Click `Enter a Set-Up Key`
- Use root@localhost.localdomain
- Enter under the QR code

It will ask a few Questions:
1. Do you want authentication tokens to be time-based? (y/n) y
- Scan bigass QR Code
2. Do you want me to update your "~/.google_authenticator" file? (y/n) y
3. Do you want to disallow multiple uses of the same authentication token? (y/n) y
4. By default, a new token is generated every 30 seconds by the mobile app. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. This allows for a time skew of up to 30 seconds between authentication server and client. If you experience problems with poor time synchronization, you can increase the window from its default size of 3 permitted codes (one previous code, the current code, the next code) to 17 permitted codes (the 8 previous codes, the current code, and the 8 next codes). This will permit for a time skew of up to 4 minutes between client and server. Do you want to do so? (y/n) n
5. If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) y

- Config OppenSSH to Use MFA
```
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
sudo nano /etc/pam.d/sshd
```

- Add to /etc/pam.d/sshd file:
```
auth       required     pam_google_authenticator.so
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/e51357a2-b55e-4a01-b3aa-7782660fc3b5)

- Save and exit
```
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo nano /etc/ssh/sshd_config
```
- Change ChallengeResponseAuthentication from `no` to `yes`
```
sudo nano /etc/ssh/sshd_config
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/976f2a86-97f5-461a-b473-f0b3bd8f1542)

- Save and exit
```
sudo systemctl restart sshd.service
```
sudo
- On xubuntu-LAN, SSH into web01

![image](https://github.com/LilPest0/SEC-440/assets/90120192/e7431cb3-7e2e-47f6-bbb7-e7d299b341e7)

## VRRP
- On vyos1:
```
conf
set high-availability vrrp group WAN vrid 10
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN priority '200'
set high-availability vrrp group WAN address 10.0.17.104/24

set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority '200'
set high-availability vrrp group LAN address 10.0.5.1/24

show high-availability vrrp
commit
save
```

- On vyos2:
```
conf
set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority '100'
set high-availability vrrp group LAN address 10.0.5.1/24

set high-availability vrrp group WAN vrid 10
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN priority '100'
set high-availability vrrp group WAN address 10.0.17.104/24

show high-availability vrrp
commit
save
```

## Install Apache on web01
- On web01:
```
sudo yum update
yum install httpd
systemctl start httpd
systemctl enable httpd.service
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

## Demo
- From WAN, using arp, determine the real firewall host behind your virtual IP
```
arp -a
```
- From xubuntu-lan, determine active firewall using tracepath 10.0.17.2
```
tracepath -m 4 -b champlain.edu
```
- Active WAN and LAN firewalls should be either vyos 1 or 2.
- Kill the active firewall (vyos1)
```
Manually disconnect network in vSphere
```
- Port forwarding should work from WAN to a virtual IP that fronts a team of vyos firewalls ->Web01
- http (2 points)
```
curl http://10.0.17.104
```
- ssh (2 points)
- with MFA (1 point)
```
ssh root@10.0.17.104
```
- xubuntu-lan should still be able to route to the internet (3 points)
```
ping google.com
```
- tracepath/traceroute from xubuntu-lan should show the first hop as the redundant firewall.
```
tracepath -m 4 -b champlain.edu
```

## Reflections
This lab was a challenge, but a challenge that I enjoyed nonetheless. I encountered two main issues over the course of this project: DNS and VRRP
- DNS: After doing my configurations, xubuntu-wan had an Internet connection, but wasn't able to resolve DNS. I discovered that I had set the IPv4 method to DHCP instead of manual, so that was a quick fix. I also had to make the DNS server address the same as the default gateway (simple silly goofy mistake on my part.
- VRRP: When I took off vyos1, xubuntu-wan was not able to ping web01. I solved this by manually connecting the two vyos boxed with NAT destinations, and then changing the default gateway on web01 after I realized I had configured it wrong. Easy fix

I'm feeling pretty confident that if I was able to get this lab done, then the next one hopefully won't be too much of a headache!