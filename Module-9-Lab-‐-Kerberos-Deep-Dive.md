## Tasks
- Configure a Shared Folder on FS01
  - e.g. (\\fs01\yourname-share) with a file in it called yourname-kerberos.txt
  - Lots of ways to set it up - try WAC or Powershell for a new twist

![image](https://github.com/LilPest0/SEC-440/assets/90120192/4ca73e28-1499-4c79-ace4-abb0d5699bca)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/671445d5-8bbd-4063-9c45-2ea4b3bf8d3e)

- Access your xubuntu-lan system and install Wireshark

```
sudo add-apt-repository ppa:wireshark-dev/stable
sudo apt update
sudo apt install wireshark
sudo wireshark
```

- Begin a wireshark capture on xubuntu-lan
- 💡 Note, your LAN switch has been configured to allow promiscuous network capture.  In a real environment, this would take a little more work on your part.
- On wks01, login to the Domain as the new normal domain user 
- Navigate/map to you file share on FS01  \\yourserver\\\yourname-share
- Stop and filter the Capture







