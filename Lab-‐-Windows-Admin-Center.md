### AD01
- Make sure system is on your LAN Network

![image](https://github.com/LilPest0/SEC-440/assets/90120192/00d0fce9-e0b5-4541-83a3-3cdbe997f301)

- Before configuring Networking, use sconfig to turn updates to Manual

Powershell:
```
sconfig
5
M
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/43796668-7dca-415d-a168-3ffae672c7fb)

- Set Timezone to be EST
```
sconfig
9
```
- Select EST

![image](https://github.com/LilPest0/SEC-440/assets/90120192/a28e0a05-9975-4aa3-aa38-ab055bf55a59)


- Set the Hostname to be AD01

```
sconfig
2
```

- IP is 10.0.5.5/24

![image](https://github.com/LilPest0/SEC-440/assets/90120192/7d2d12b2-3b10-49eb-a27c-a7a69bee91bd)

- Install AD/DS, providing a domain of yourname.local
- DHCP is a good idea (On your LAN only), you can either integrate that within AD or on one of your linux lan systems

![image](https://github.com/LilPest0/SEC-440/assets/90120192/27d3c8eb-ce17-49a5-8e8d-cc70faf05273)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/1f03d9fa-6a5a-4040-b95b-1699ab3babbc)

- Create a named Domain Admin and a named Domain User

![image](https://github.com/LilPest0/SEC-440/assets/90120192/69ae8ac8-5fa8-4e7b-b914-619e80cffa2d)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/97346bd4-10d0-4e50-9c6b-94792d7333d5)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/575bedd0-a46f-47ba-b14a-c1ee86c304c7)

### FS01
- Make sure system is on your LAN Network
- Before configuring Networking, use sconfig to turn updates to Manual
- Set Timezone to be EST
- Set the Hostname to be FS01
- IP Address is 10.0.5.7
- Joined to yourname.local

![image](https://github.com/LilPest0/SEC-440/assets/90120192/e9d47f50-7b78-41f3-a41d-87b19b0cd600)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/05f7710d-bb54-4bee-9a5d-7cbdd349ae95)

### WKS1
- Make sure system is on your LAN Network
- Joined to your domain
- DHCP is a nice touch but not required

![image](https://github.com/LilPest0/SEC-440/assets/90120192/68423acf-88c5-4ec7-947f-37422fd7fb98)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8bfa9d92-ad6f-4f99-8db3-c825c69dce64)

## LAB - Windows Admin Center

Task 1: Install Windows Admin Center on FS01 (hint: the “Get more info” link when starting Server Manager is actually helpful)

- Open Server Manager on FS01
- Follow links to download, keep defaults

![image](https://github.com/LilPest0/SEC-440/assets/90120192/30e2f800-3d63-4826-87b9-5f163ad52def)

- attempt to Open `fs01.benji.local` in web browser



Task 2: Add Windows Admin Center “Extensions” for Active Directory and DNS management



