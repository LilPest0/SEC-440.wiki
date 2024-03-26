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

# LAB - Windows Admin Center

## Task 1: Install Windows Admin Center on FS01 (hint: the “Get more info” link when starting Server Manager is actually helpful)

- Open Server Manager on FS01
- Follow links to download, keep defaults

![image](https://github.com/LilPest0/SEC-440/assets/90120192/30e2f800-3d63-4826-87b9-5f163ad52def)

Open `fs01.benji.local` in web browser

![image](https://github.com/LilPest0/SEC-440/assets/90120192/de9352e2-04f8-4f7a-923e-804fce76b76e)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/0ee159ad-5f57-40c5-a322-5a74e477b4e2)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/48f6dd48-5b2a-4624-95f6-9e6192eda941)

### Deliverable 1. Screenshot similar to the one below, showing three of your windows systems.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/abbc7301-1a01-41fe-bbe5-347f2b5d1eb1)

Deliverable 2. Figure out how to add functionality to WAC that will allow us to manage AD and DNS  Provide screenshots similar to the two below

![image](https://github.com/LilPest0/SEC-440/assets/90120192/4dc96f4b-385b-4e5d-be98-a010aa2cf453)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/5bad4fb1-9fdb-40f0-a723-95fe4d13deb3)

### Deliverable 2. 

![image](https://github.com/LilPest0/SEC-440/assets/90120192/ce8e20f9-8b80-4e25-9362-7e198e88d193)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/86324b1a-ff49-4a9d-b2f0-0c837ebef410)

## Task 2: Add Windows Admin Center “Extensions” for Active Directory and DNS management

### Deliverable 3. Figure out how to invoke a remote powershell session with AD01 (MGMT01 in screenshot)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/7419e3bc-a5dd-41d2-aa41-e8aab88bb593)

Deliverable 4:  Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC

![image](https://github.com/LilPest0/SEC-440/assets/90120192/9f03ecd1-1580-48cb-9e50-4082c0dae125)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/4b263a5b-ce5e-465c-a68a-f063c0c05c0b)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/49a4aae4-c366-4a6a-88a9-608805e9d4bb)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/1246a12f-30f1-4b6f-86e3-4299eaba8567)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/75b3fb4e-a796-42d8-be88-b1488eb12bb8)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/e1c1fcdc-73fc-4502-93b1-f5816606da08)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/9f45dcf3-705f-496d-9da2-43436ea95a11)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b8153cc4-a2e3-4ea3-881d-4a3766acd1a9)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8e5727ec-71da-4abb-9a0e-6ddda7b3b51e)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/30023e0f-5477-4ae6-8d42-fca174a106e6)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/028d37f4-ef02-4a4b-9a3b-874f6dd2f6e9)

On wks01 powershell:
```
gpupdate
Get-Service winrm
Get-NetFirewallRule -DisplayGroup 'Windows Remote Management' -PolicyStore ActiveStore -PolicyStoreSourceType GroupPolicy | Select DisplayName, Enabled
```



## Deliverable 4


