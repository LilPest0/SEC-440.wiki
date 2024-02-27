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



