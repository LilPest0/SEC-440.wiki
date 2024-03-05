![image](https://github.com/LilPest0/SEC-440/assets/90120192/7557c0f5-dad2-4c7e-a652-3763f6e58de3)

## Objectives 

The AWS system will be able to: 
- access it's wireguard peer (xubuntu-lan) behind a nat network via ssh and icmp 
- access your LAN web server (or pool) via http 

The LAN system xubuntu-lan can access HTTP on port 8080 on the AWS ubuntu peer through the Wireguard tunnel 

## Step 1: AWS Ubuntu Peer 

- Go to AWS Learner Lab EC2 console
- Launch instance
- Amazon Machine Image, Ubuntu Free Tier eligible

![image](https://github.com/LilPest0/SEC-440/assets/90120192/d0a1d5c4-09f5-4392-81b8-37281092bc15)

- t2.micro instance type
- Select the SEC440 key pair
- Default network settings
- Review and launch

![image](https://github.com/LilPest0/SEC-440/assets/90120192/83f7cfe6-e96d-44bc-ae74-d0b6dea818eb)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/5196303d-f570-4fb3-9f67-63cccedd4c86)

On xubuntu-lan:

- Connect to instance with key pair and SSH
```
sudo chmod 400 Documents/SEC440.pem 
ssh -i Documents/SEC440.pem ubuntu@ec2-3-84-53-87.compute-1.amazonaws.com
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/fe3a1d88-2b11-4447-b039-94f3a9d7b7a1)

## Step 2: Wireguard VPN Installation and Configuration
Install wireguard on both aws ubuntu-peer and xubuntu-lan:
```
sudo apt-get update 
sudo apt-get install wireguard 
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/139762f0-c3b6-4b4a-bcf9-6b2cb6ce43bd)

### Create Key Pairs

Create a wireguard keypair on both aws ubuntu-peer and xubuntu-lan 

Tips:
- Use sudo -i to do as root
- Create them in the /etc/wireguard folder
- Use the wg genkey and wg pubkey commands

On both boxes:
```
sudo -i
cd /etc
cd wireguard
wg genkey | sudo tee /etc/wireguard/private.key
sudo chmod go= /etc/wireguard/private.key
sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key
```

### Wireguard - Create wg0 Interface 

On AWS Ubuntu box:
```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.1/24
wg set wg0 private-key /etc/wireguard/private.key
wg set wg0 listen-port 51900
ip link set wg0 up
wg
ip a
hostname -I
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/3b593fe4-d63b-4094-8506-7180d2385e5f)

On xubuntu LAN:
```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.2/24
wg set wg0 private-key /etc/wireguard/private.key
wg set wg0 listen-port 51900
ip link set wg0 up
wg
ip a
hostname -I
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8a32ef09-f6d8-4cdb-9f55-5e3fc62da389)

### Configure xubuntu-lan as a peer on aws-ubuntu-peer 
- copy text of public xubuntu-lan public key
- On AWS ubuntu:
```
wg set wg0 peer (insert key here) allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900
wg
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/3a8380d6-1e4d-4a8b-ba0d-4d516054823a)

### Configure aws-ubuntu-peer as a peer on xubuntu-lan
- Add aws ubuntu's public key to xubuntu-lan
- On xubuntu-lan::
```
wg set wg0 peer (insert key here) allowed-ips 10.0.101.1/32 endpoint ec2-34-204-5-52.compute-1.amazonaws.com:51900
wg
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/45ce1c8b-5946-497c-9c25-a0a503faae4e)

### Inbound Rules on AWS 

Edit the security group you assigned to your ubuntu instance
- Add Custom Inbound UDP rule to allow port 51900
- Add ICMP Inbound Rule to allow (if it doesn’t exist already)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/ecf30e9e-f7ba-43b4-86df-9db04976606b)

### Save Configurations on aws and xubuntu-lan 
```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
This will take the current wireguard config for wg0 and save it as a config file

On AWS ubuntu:
```
sudo nano wg0.conf
```

- Add `Address = 10.0.101.1` below private key

On xubuntu-lan:
```
sudo nano wg0.conf
```

- Add `Address = 10.0.101.2` below private key
- Add `PersistentKeepAlive = 25` below endpoint

### Starting/stopping wireguard and showing status
- Start wireguard with wg-quick up wg0
- Stop wireguard with wg-quick down wg0
- Show wireguard status with “wg show”

![image](https://github.com/LilPest0/SEC-440/assets/90120192/44c59e74-1080-44d8-8b22-8b19c3455072)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/2ab140c9-4b9c-4207-95e9-c617be32e24b)

_NOTE: If you stop working on the lab and come back to it later - your AWS Ubuntu server may have a new IP address._
- Simply updating the peer address in wg0.conf on xubuntu-lan will work
- “wg-quick up wg0”  on both systems will re-establish the tunnel

## Connectivity Test #1
```
ssh champuser@10.0.101.2
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/72be922a-09fa-4420-bd6a-2eb0583d9be1)

## Step 3: Configure Apache on AWS-Ubuntu

Install and configure apache on AWS-Ubuntu and have it listen on port 8080
- Install service (called apache2)
- Once installed, create a new /var/www/html/index.html file. Can just be a text file that includes your name and SEC-440 Wireguard Lab. Make sure file is readable by everyone
- Update apache config to listen on port 8080 instead of 80 (tip /etc/apache2/ports.conf)
- Start the apache2 service and make sure you can access the page locally (e.g. with curl)


On AWS Ubuntu:
```
sudo apt-get install apache2
cd /var/www/html/
sudo mv index.html index.txt
sudo nano index.html
sudo chmod 644 index.html
ls -l
cd ..
cd /etc/apache2
sudo nano ports.conf
```

Change Listen 80 to Listen 8080

![image](https://github.com/LilPest0/SEC-440/assets/90120192/32da8d4a-5f44-4684-b8c1-90a63154fc10)

```
sudo systemctl restart apache2
sudo systemctl status apache2
```

On xubuntu-lan:
```
curl http://10.0.101.1:8080
```

## Connectivity Test #2 

xubuntu-lan to aws-peer over an arbitrary port 

![image](https://github.com/LilPest0/SEC-440/assets/90120192/ce0d10e9-0354-4261-aa2e-1a946c760693)

## Step 4: AWS-Ubuntu to web via xubuntu-lan forwarding 

On AWS ubuntu:
```
sudo -i
cd /etc/wireguard
sudo nano wg0.conf
```
- Add 10.0.5.0/24 to the end of the allowed the allowed IPs line
- Add this to interfaces section:
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE 
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/4c717fa0-069e-4592-a8b3-bcf784928330)

On xubuntu-WAN:
```
sudo nano wg0.conf
```

```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE 
```

On box boxes:
```
sudo sysctl -w net.ipv4.ip_forward=1 
sudo sysctl -p
wg-quick down wg0
wg-quick up wg0
wg show
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/171903ad-4644-415b-9e80-e280d24c71bf)

## Connectivity Test #3 
- From AWS-Ubuntu - curl to a web server inside the SEC-440 network (e.g.10.0.6.10 which should be HAProxy pointing to your web servers)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/c9c5caf4-e7fb-4dd3-a418-607bfb6d5ebb)

```
curl http://10.0.5.100
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/21db92d1-8a9e-413f-a6b4-1bb7c29515c6)
