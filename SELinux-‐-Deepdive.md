## Prerequisites
- Ensure that httpd is running on one of your rocky servers (web01/02)

On web01:
```
systemctl status httpd
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f116efc5-7ede-42c3-9691-877b102f7c36)

- Ensure that server has access to the Internet for updates etc.
```
ping google.com
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f6b00d3c-e3f5-4504-90f9-5b58a303861a)

- Create a custom index page with your name and SEC-440 lab info
```
cd /var/www/html
nano index.html
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/4d539549-e3a0-49e7-bcd9-1e66d9adbff8)

- NOTE: you will need to use SSH later in lab and web01 and/or web02 may have google 2fa auth configured.  May need to disable temporarily (see /etc/pam.d/sshd and comment out line)
```
cd /etc/pam.d
nano sshd
```
- Comment out last line

![image](https://github.com/LilPest0/SEC-440/assets/90120192/993635e5-8942-4038-8029-a6a19c3b6a65)

### Deliverable 1.  Provide a screenshot that shows you accessing your index page from a web browser on one of your xubuntu workstations.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8ce10b52-b42b-4b78-b462-1c95c9c6293b)

## SELinux Packages
- NOTE: SELinux is included and enabled by default in Rocky - but, Install the following selinux related packages to help with management and troubleshooting

```
sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans
```

- Add the following users to your Rocky VM:
```
useradd regularuser
passwd regularuser
useradd switcheduser
passwd switcheduser
useradd guestuser
passwd guestuser
useradd restrictedduser
passwd restrictedduser
```

## File Contexts

![image](https://github.com/LilPest0/SEC-440/assets/90120192/079494f5-45bd-4236-9772-f93907600952)

### Deliverable 2. What is the process domain for the sshd process? Take a screenshot with that domain highlighted.
```
ps -efZ | grep apache
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/bc0bcad3-29c1-45cc-858f-d9852ecbd00a)

This is the domain: 

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b5e8287b-5e92-4288-83d7-1038d662dc22)

### Deliverable 3. What is the selinux type for /var/www/html/index.html? Take a screenshot with that type highlighted
```
cd /var/www/html
ls -lZ
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/ad11188f-98c6-4482-bd28-89c09d6f4ad1)

These are the types: 

![image](https://github.com/LilPest0/SEC-440/assets/90120192/cf6b5baf-7bfb-4635-b8d1-383378beda0f)

```
cp /etc/redhat-release /var/www/html
```

### Deliverable 4.  Provide a screenshot similar to the one below
- Navigate to webpage

![image](https://github.com/LilPest0/SEC-440/assets/90120192/c5b1289f-ff7b-4cab-a026-98af814d6cfa)

- Examine the original context type of /etc/redhat-release.  
### Deliverable 5.  What was it?  Based upon the copy operation, what can you conclude happens during a copy?
- redhat-release is system info about CentOS. The copy operation changes the /var/www/html folder to match new attributes

Create a file in your sudo user's home directory and move it to /var/www/html

```
cd
echo $USER $HOSTNAME > userhost.txt
cat userhost.txt
sudo mv userhost.txt /var/www/html
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/cfcc46f8-7647-47fa-85b5-44889daa0ea0)

- Navigate to the file, you should get an error.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8cc55f66-175e-4a43-b7f7-901724fc2f16)

### Deliverable 6.  

6a.  What is the selinux type associated with your moved file?  
- The file type is unconfined

```
cd /var/www/html
ls -lZ
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/0a84ff6d-df99-4e2e-8c3f-11398ad22c4f)

6b.  What happens to the selinux context when you move a file?
- The selinux stayed the same, so this means it only changes is you copy it.

```
cd /var/log/httpd
cat error_log | grep userhost.txt
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/0b8dd334-03c4-41fe-a83e-f08efbd9d5ed)

This is where things start to go sideways. Everyone can read the file, including apache. Why is the permission denied?

### Deliverable 7:  Examine /var/log/audit/audit.log or use the semanage techniques shown in the video for any reference to the unfortunate file.  What did you find?  

- Provide a screenshot of the relevant log entry. `cat /var/log/audit/audit.log | grep userhost.txt`
![image](https://github.com/LilPest0/SEC-440/assets/90120192/1d9f0882-1761-4335-9374-abd264474b1e)

- Make the fix using restorecon (might google this) `restorecon /var/www/html/userhost.txt`
- Provide another screenshot showing a successful browsing session to the file similar to this:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/6ea55d6c-5c68-4799-b09a-289fbcf8af9d)

## Enabling User Dirs.

Figure out how to enable user directories for apache.  These changes will involve modification of SELinux Boolean parameters as well as changing/setting the context of directories and files.
```
sudo yum install httpd mod_userdir
cd /etc/httpd/conf.d
nano userdir.conf
```
- Comment out `UserDir disabled`
- Add `UserDir enabled`
- Comment out `UserDir public_html`

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8c6ab5df-7d12-4305-9a52-d0abd372ea26)

```
cd /home/regularuser
mkdir public_html
cd public_html
nano index.html
```
- Type `regularuser index page`

```
sudo setsebool -P httpd_read_user_content 1
sudo setsebool -P httpd_enable_homedirs on

sudo semanage fcontext -a -t httpd_sys_content_t "/home/regularuser/public_html(/.*)?"
sudo semanage fcontext -a -t httpd_sys_content_t "/home/switcheduser/public_html(/.*)?"
sudo semanage fcontext -a -t httpd_sys_content_t "/home/guestuser/public_html(/.*)?"
sudo semanage fcontext -a -t httpd_sys_content_t "/home/restrictedduser/public_html(/.*)?

chmod 755 /home/regularuser/public_html
chmod 755 /home/switcheduser/public_html
chmod 755 /home/guestuser/public_html
chmod 755 /home/restrictedduser/public_html

sudo systemctl restart httpd
```

### Deliverable 8. Provide a screenshot similar to the one below that shows an index page served from the the home directory of regularuser. Make sure to capture the directory and file permissions as well as current SELinux Enforcement, these changes should survive a reboot.
```
ssh regularuser@10.0.5.100
ls -lRZ
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f19732fa-c4ec-4919-abe5-9675f64b10cd)

## SELinux and SSH Ports
- Figure out how to move the SSH port from the default of 22.  Adjust SELinux to change the allowed port to 2222. 

![image](https://github.com/LilPest0/SEC-440/assets/90120192/54bb893a-f77c-49cd-ad11-9267b184283a)

```
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo systemctl restart sshd
semanage port -l | grep ssh
firewall-cmd --permanent --zone=public --add-port=2222/tcp
firewall-cmd --reload
cd /etc/ssh
nano sshd_config

sudo systemctl reload sshd
```
- Change port line to do port 2222

![image](https://github.com/LilPest0/SEC-440/assets/90120192/171d6a75-cde3-4d9d-9806-2a9a42f3433f)

### Deliverable 9.  Provide screenshots showing an SSH connection from Xubuntu-LAN to rocky over port 2222.
```
ssh regularuser@10.0.5.100 -p 2222
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/82347030-60c2-413c-a58c-b511f9d7ef9a)

## Preventing su
Note the semanage login command used to switch regular user from the unconfined user to the user_u selinux user.  Do this and then restart your ssh session as regularuser.  Attempt to switch to switcheduser.  

- web01:
```
semanage login -a -s user_u regularuser
```

- xubuntu-lan:
```
ssh regularuser@10.0.5.100 -p 2222
id -Z
su - switcheduser
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/9219c922-aaab-42f9-94cc-94415e3a8f75)

### Deliverable 10:  Screenshot showing the selinux error in audit.log.  See if you can find at least two denied messages such as these (note 1003 shows the link between the event and regular user:

- web01: `cat /var/log/audit/audit.log | grep switcheduser | grep failed`

![image](https://github.com/LilPest0/SEC-440/assets/90120192/79faba23-ab4a-4430-a53a-2003fdd31943)

## Guest User
- Figure out how to associate the guestuser account with the guest_u SELinux user.
- Provide a screenshot that shows the id -Z command run within a guestuser login
```
semanage login -a -s guest_u guestuser
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/7b2c09a9-d72a-4ea1-bfb9-b45fa101bf60)

- SELinux bools (Boolean, true/false settings) can be used to adjust SELinux settings.   The following booleans are associated with the guest_u SELinux user:
```
getsebool -a | grep guest
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/91cbccb6-54c8-42d3-bcb3-ba2dd0e5c32c)

On xubuntu-lan ssh to guest:
```
nano friendly.sh
chmod +x friendly.sh
./friendly.sh
```

Figure out how to set the guest_exec_content flag to "off" and do so permanently.  This flag controls whether user's associated with guest_u can run executables.
- web01:
```
sudo setsebool -P guest_exec_content false
```

On xubuntu-lan ssh to guest:
```
ls
./friendly.sh
ls -l
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f10b496f-7807-4793-8f22-f7cac4a5f980)

## Deliverable 11. Find a log entry that shows that SELinux prevented the execution of the script.

web01:
```
cat /var/log/audit/audit.log | grep friendly.sh
journalctl | grep friendly.sh
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b2c4a745-372b-43e5-b0e9-f5eea5154f84)

## Preventing sudo for a member of the wheel (sudoers) DAC group
- As root stop httpd
- add restricteduser to the wheel group
- Use sudo to restart httpd as restricteduser
```
systemctl stop httpd
systemctl status httpd
usermod -aG wheel restrictedduser 
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b6e3444a-d345-4517-b65c-9378cedcbf16)

Log in as restricteduser
```
systemctl restart httpd
systemctl status httpd
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/5a307100-59cc-4431-811c-e2ab9e3bded3)

Associate restricteduser to the user_u SELinux user.  Logout as the restricted user, login again and reattempt the restart of httpd.  This should fail.

### Deliverable 12.  Provide a screenshot that shows the PERM_SUDOERS error

![image](https://github.com/LilPest0/SEC-440/assets/90120192/764e081e-70d5-4935-97d9-e118475a65b3)
