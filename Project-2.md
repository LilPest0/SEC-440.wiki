# Project 2 - Web Redundancy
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



