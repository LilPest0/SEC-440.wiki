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

![image](https://github.com/LilPest0/SEC-440/assets/90120192/1bcab969-5822-42ef-8fa2-7345f8a64ec6)

- Stop and filter the Capture

### Deliverable 1.  Screenshot of Wireshark with a filter that displays only kerberos related traffic.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/d189603e-7faf-4536-a6b7-c4f71951f0a7)

### Deliverable 2.  Find the initial AS-REQ packet from workstation to domain controller and provide a screenshot that shows the realm (domain) and the KRB5-NT-PRINCIPAL (user).

![image](https://github.com/LilPest0/SEC-440/assets/90120192/c75bd83c-c9a0-4a90-92d6-8b8d65ca7fcb)

### Deliverable 3.  The second kerberos packet should indicate a KRB Error concerning preauthentication.  Windows wants extra information to be provided, specifically a timestamp that is encrypted with the sender's secret key.  Find the first AS-REQ packet in your pcap and provide a screenshot similar to the one below that shows the encrypted time-stamp.

### Deliverable 4.  Find the first AS-REP reply from the server (has the ticket!).  Expand the ticket portion.  The first Ticket->enc-part is encrypted with the server's secret key  It contains the session key and TGT.  The second portion is encrypted with the client key and represents a copy of the session key.  Provide a screenshot similar to the one below.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f85845cf-176a-4bad-8d2b-313d1abbd14c)

### Deliverable 5.  In that same packet in the padata section, the server provides a salt for the client to use to decrypt the encrypted portion of the packet.  What is the specific salt?  Provide a screenshot.  If you don't know what a salt is with regard to cryptography, google that.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/ec0daa5c-a3c0-47d8-a0f9-1d6f9761950a)

### Deliverable 6.  Find the first TGS-REQ Packet which represents our actual login request.  Drill down until you see the ticket (encrypted by the server's secret key) and the authenticator (encrypted with the client's session key).  Take a screenshot similar to the one below.  The client is requesting a Ticket Granting Ticket for the kerberos service itself.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f97bc44a-3554-4f4e-bd88-82152239c89c)

### Deliverable 7.  The next kerberos communication should be the TGS-REP (Ticket Granting Service Response) that provides a ticket for the workstation (wks-hermione) or client as opposed to the user (hermione in the examples).  The host itself is a kerberos principal with its own secret key known only by the domain controller and itself.  Provide a screenshot showing the sname-string similar to the one below.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/1fa5a50b-9a65-492b-b1dc-923371725611)

### Deliverable 8.  Just before a valid SMB2 session is setup between the client and the file server, there should have been a TGS-REQ to the domain controller and a TGS-REP from the domain controller to the client.  Provide a screenshot that shows the sname-string as part of the request body similar to the one below.  If you don't know what cifs is, google that.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/4d919a07-6a34-42a7-80e8-c05e9d71b9f8)

### Deliverable 9.  Ask your windows 10 client to display its kerberos tickets using klist.  You should have a ticket for cifs/fs01.   Provide a screenshot similar to the one below. 

![image](https://github.com/LilPest0/SEC-440/assets/90120192/607eb03c-914e-4524-a5b9-f8c762d5c88d)

### Deliverable 10.  Does Kerberos use Secret Key Cryptography (Symmetric) or Public Key Cryptography (Asymmetric)?

Kerberos uses symmetric-key cryptography using a 3rd party, but can also use public-key cryptography during some authentication phases. 