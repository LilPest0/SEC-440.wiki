# Application Management using MS AppLocker

## What you need- Pre-lab steps?
- AD01 will be used as our domain controller.
- wks01 will be client within our domain

Download the following EXEs using Powershell wget from 10.0.17.40/software
- putty.exe
- winrar.exe
- 7zip.exe

On AD01:
```
wget 10.0.17.40/software/putty.exe -OutFile putty.exe
wget 10.0.17.40/software/winrar.exe -OutFile winrar.exe
wget 10.0.17.40/software/7zip.exe -OutFile 7zip.exe
```

## Objectives: Configure AppLocker to
- Block EXEs not signed by Microsoft: Test by blocking Installation of Notepad++
- Allow an EXE not signed by Microsoft to run: Test with 7zip

***

## Step 1: AD OU and GPO:
On the DC under your -adm account, start Group Policy Management and AD Users and Computers, and then:
- Create a new OU “New Organizational Unit” named AppLocker.
- Move the -reg user account and wks01’s computer object into the new OU.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/117e2d74-23eb-4f8d-8211-74af1e1bc2ce)

For the new OU, create a GPO & name it AppLocker as well.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f6e5c1e1-5794-4b1d-afd0-41937a5c7d0f)

Edit the new GPO.
- Go to “Computer Configuration” → Policies → Windows Settings → Security Settings → Application Control Policies → Applocker

![image](https://github.com/LilPest0/SEC-440/assets/90120192/6207491f-10e6-4184-b2d7-c7ad00bc2ce3)

Creating AppLocker Rules:
- Right click by Executables
- Then “Create Default Rules” - this will apply the default AppLocker rules
- Then, Right Click Executable Rules and  create a custom rule
- This could be done to run executables that are not signed by Microsoft.

When creating your executable rule:
- Right click to create a new executable rule
- Select Deny for the Action
- Leave users or groups as Everyone since we would not want users running these programs at all on our client systems.
- Select the type of rule to be Publisher.

- Allow Putty (putty.exe) to be used as a main reference for this rule. NOTE: Putty is just a reference EXE for a non-MS signed executable

![image](https://github.com/LilPest0/SEC-440/assets/90120192/ac76f50d-a7ad-4ae4-a185-fd75416a2311)

We need a Microsoft signed executable to be used as an exception to this reference, therefore let us use the Microsoft Internet Explorer (iexplorer.exe).

![image](https://github.com/LilPest0/SEC-440/assets/90120192/ec64f757-0e21-4d96-a511-d7fafea916be)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/45be664f-4bfb-4fa9-83f0-92ca953c72d5)

## Deliverable #1: Submit a screenshot showing your default rules and the deny .EXE rule added, as seen in the screenshot below:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/f17de390-cc87-4dda-92f7-4749bdf820e7)

Go back to AppLocker in the left pane, then on the right make sure you “Configure Rule Enforcement”.

Check the Configured box under Executable Rules. Then click OK as seen below:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/bd0ff30a-027a-4720-ab54-b99f50868296)

Before moving to the service and the client side testing, save all your policy edits and exit Group Policy Editor.

In Group Policy Manager, make sure to enforce this GPO on the OU, and that it is linked to the OU that we created for this domain.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/3dd9d1fb-0977-4975-9199-56c3749da12c)

## Enable Application Identity Service: 
- For the DC use service.msc to search and find the Application Identity and start it, as seen below:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/eb224c00-8ea5-4060-aacd-d5222b0450c8)

- For wks01 - log in as your -reg user.  Open services.msc as administrator and start the Application Identity service

## Client Side (wks01-yourname)
- From a command line, run gpupdate /force to make sure the GPO is updated 

- On wks01 under your regular AD account, download [Notepad++](https://notepad-plus-plus.org/downloads/v7.8.8/) 64-bit application installer.

- Try to install the notepad++ application.

## Deliverable #2: Submit a screenshot similar to the one below showing your test of installing Notepad++ on wks01.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/d8b6c9fb-cd5f-4577-b91d-85320d6d20fb)

### Using Group Policy Object (GPO) with Software Restriction Policies:

Create a New Software Restriction Policy:
- Open the Local Group Policy Editor (gpedit.msc).
- Navigate to Computer Configuration > Windows Settings > Security Settings > Software Restriction Policies.
- Right-click on Software Restriction Policies and choose New Software Restriction Policies.

- Add Hash Rules:
 - Under Additional Rules, right-click and select New Hash Rule.
 - Browse to and select 7zip.exe, then repeat for winrar.exe.
 - Click OK to add the hash rules.

Enforce the Policy:
- Once you've added the hash rules, the policy should be enforced immediately.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/9fc56cd3-450b-4155-90c5-21b334730df2)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/55a2913b-2550-46d6-9e33-ed7f365264d1)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/13304242-a59d-41b8-a5ed-6cf94f60446a)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/dc91f975-f9ab-4372-98b5-627cca047968)

## Deliverable #3: Create a rule that will Allow 7zip.exe and winrar.exe to run based on their hash values. Provide the screenshots for the GPO rules and showing that the app can run (may still need to provide admin creds).

![image](https://github.com/LilPest0/SEC-440/assets/90120192/1b7981b0-6583-4eff-afd8-cd98c54390fa)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/0212a55e-d61a-42c8-8427-1d3bae163f86)

![image](https://github.com/LilPest0/SEC-440/assets/90120192/fdf90c3d-4183-4090-b8df-c441752f313e)
