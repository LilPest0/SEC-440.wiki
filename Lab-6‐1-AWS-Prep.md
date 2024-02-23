## Step 1: Create a key pair
AWS uses public-key cryptography to secure the login information for your instance. A Linux instance has no password; you use a key pair to log in to your instance securely. You specify the name of the key pair when you launch your instance, then provide the private key when you log in using SSH.

You can create new key pairs using the Amazon EC2 console. Key pairs are associated with regions - make sure that your region (upper right) is set to US-EAST-1)

To create your key pair:

1. Navigate to the Amazon EC2 Console from the AWS Console (select EC2 from the Services pane)

2. In the navigation pane, choose Key Pairs.

3. Choose Create key pair.

4. For Name, enter a descriptive name for the key pair. Amazon EC2 associates the public key with the name that you specify as the key name. A key name can include up to 255 ASCII characters. It can’t include leading or trailing spaces.

5. For File format, choose the format in which to save the private key. To save the private key in a format that can be used with OpenSSH, choose pem. To save the private key in a format that can be used with PuTTY, choose ppk.

6. Choose Create key pair.

7. The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is determined by the file format you chose.

8. Save the private key file in a safe place.

Important: This is the only chance for you to save the private key file.
Please - this is important!  Save your key to somewhere you can access it.  Having a copy on Google Drive is good for the labs (although not in a production setting)

9. If you will use an SSH client on a macOS or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it.

```
chmod 400 my-key-pair.pem
```
If you do not set these permissions, then you cannot connect to your instance using this key pair. For more information, see [Error: Unprotected private key fileLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#troubleshoot-unprotected-key).

For more information, see [Amazon EC2 key pairs and Linux instancesLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html).

### Submission: Screenshot of your console showing a key pair was created

![image](https://github.com/LilPest0/SEC-440/assets/90120192/68f77181-2335-4c40-9562-f4ecd41eb3c6)

## Step 2. Create a security group
Security groups act as a firewall for associated instances (think host-based firewall), controlling both inbound and outbound traffic at the instance level. You must add rules to a security group that enable you to connect to your instance using SSH. You can also add rules that allow inbound and outbound HTTP and HTTPS access from anywhere.

Note that if you plan to launch instances in multiple Regions, you'll need to create a security group in each Region. For more information about Regions, see [Regions and ZonesLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html). We will use one Region so make sure that your security group is in the same region as your key pair.

To create a security group with least privilege

Continue working in the Amazon EC2 console 

From the upper right navigation bar, make sure that the US-East 1 (N. Virgina) Region is selected. Security groups are specific to a Region, so you should select the same Region in which you created your key pair.

In the navigation pane, choose Security Groups.

Choose Create security group.

In the Basic details section, do the following:

Enter a name for the new security group and a description. Use a name that is easy for you to remember, such as your user name, followed by _SG_, plus the Region name. For example, me_SG_uswest2.

In the VPC list, select your default VPC for the Region.

In the Inbound rules section, create the following rules (choose Add rule for each new rule):

Choose SSH from the Type list. In the Source box choose Anywhere or you can restrict it to your local IP or network.
Choose Create security group.

### Submission: Screenshot showing security group created

![image](https://github.com/LilPest0/SEC-440/assets/90120192/73ff7a1e-d64d-41d6-9a67-41941a909e54)

## Step 3: Launch an instance
You can launch a Linux instance using the AWS Management Console as described in the following procedure.

This tutorial is intended to help you launch your first instance quickly, so it doesn't cover all possible options. 

For this Lab - Continue to use the AWS Console from AWS Educate Learner Lab

To launch an instance

Open the Learner Lab Amazon EC2 console from your AWS Educate Learner Lab Canvas Course - and going to Services - EC2 

From the console dashboard, choose Launch Instance.

The Choose an Amazon Machine Image (AMI) page displays a list of basic configurations, called Amazon Machine Images (AMIs), that serve as templates for your instance. Select an HVM version of Amazon Linux 2. Notice that these AMIs are marked "Free tier eligible."

On the Choose an Instance Type page, you can select the hardware configuration of your instance. Select the t2.micro instance type, which is selected by default. The t2.micro instance type is eligible for the free tier. In Regions where t2.micro is unavailable, you can use a t3.micro instance under the free tier. For more information, see [AWS Free TierLinks to an external site.](https://aws.amazon.com/free/).

Choose Review and Launch to let the wizard complete the other configuration settings for you.

On the Review Instance Launch page, under Security Groups, you'll see that the wizard created and selected a security group for you. You can use this security group, or alternatively you can select the security group that you created when getting set up using the following steps:

Choose Edit security groups.

On the Configure Security Group page, ensure that Select an existing security group is selected.

Select your security group from the list of existing security groups, and then choose Review and Launch.

On the Review Instance Launch page, choose Launch.

When prompted for a key pair, select Choose an existing key pair, then select the key pair that you created when getting set up.

Warning
Don't select Proceed without a key pair. If you launch your instance without a key pair, then you can't connect to it.

When you are ready, select the acknowledgement check box, and then choose Launch Instances.

A confirmation page lets you know that your instance is launching. Choose View Instances to close the confirmation page and return to the console.

On the Instances screen, you can view the status of the launch. It takes a short time for an instance to launch. When you launch an instance, its initial state is pending. After the instance starts, its state changes to running and it receives a public DNS name. (If the Public DNS (IPv4) column is hidden, choose Show/Hide Columns (the gear-shaped icon) in the top right corner of the page and then select Public DNS (IPv4).)

It can take a few minutes for the instance to be ready so that you can connect to it. Check that your instance has passed its status checks; you can view this information in the Status Checks column.

### Submit Screenshot: Showing instance running in EC2 Console

![image](https://github.com/LilPest0/SEC-440/assets/90120192/6cd0e316-0b57-4976-9c84-11683da6d58c)

## Step 4: Connect to your instance from your SEC-440-LAN
There are several ways to connect to your Linux instance. For more information, see [Connect to your Linux instanceLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html).

Important
You can't connect to your instance unless you launched it with a key pair for which you have the .pem file (or .ppk for Putty) and you launched it with a security group that allows SSH access from your computer. If you can't connect to your instance, see [Troubleshooting connecting to your instanceLinks to an external site.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html) for assistance.

Note:

if using PUTTY, you may need to convert your .pem file to a .ppk file - you can do this with puttygen.exe
Also, OpenSSH can (and may already) be installed in Windows 10 - so you can try the ssh command with the .pem file from a powershell terminal

### Submit: Screenshot showing successful connection
![image](https://github.com/LilPest0/SEC-440/assets/90120192/0b6c575f-da2c-4603-824a-31d4c8a0c668)

## Step 5: Set up Web Server on your Instance
- Configure a web service with a custom index.html (with your name, class, and date) on your AWS Linux Instance
- Update the appropriate Security Group to allow HTTP and HTTPS access to your web service

```
sudo yum install httpd
sudo nano /var/www/html/index.html
sudo systemctl restart httpd
```
- Change inbound rules to allow http & https

![image](https://github.com/LilPest0/SEC-440/assets/90120192/c13b2351-14a2-4169-a861-fd886627d03c)

### Submit Screenshot showing successful web connection to your AWS server from a system on SEC-440-LAN

![image](https://github.com/LilPest0/SEC-440/assets/90120192/e8ca18c5-8695-4f93-9172-29382e502f41)

## Step 6: Window Instance
Launch a Windows Server instance that is:
Free-tier Eligible
Use the same key pair
Create a "Windows-Server" Security Group
Figure out how to RDP into your AWS Windows Server from SEC-440-LAN
Hints: Pay Attention to the Security Group Rules
Need to figure out how to get the generated Administrator Password

![image](https://github.com/LilPest0/SEC-440/assets/90120192/9cc714a5-21f7-4e48-970e-5022f772e787)

```
sudo apt-get update
sudo apt-get install remmina remmina-plugin-rdp
remmina
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/9a573f3e-f7c3-43e3-bead-dc4dea1b3218)

- Note: I ended up not using Remmina to RDP into my instance, I ended up doing it with Remote Desktop on a Windows box.

### Submit Screenshot showing successful RDP connection to your AWS server from a system on SEC-440-LAN

![image](https://github.com/LilPest0/SEC-440/assets/90120192/6758a458-3be4-4f14-b032-ef61a3b882eb)

## Step 7: Clean up your instances

- Select both Instances and right click, then hit Terminate instance.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8279e97a-b822-4e79-8418-d9bb85bb08c5)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/1d860b29-9bcd-42f3-a25e-1ab77daca8f2)




