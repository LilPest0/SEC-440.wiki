# Application Management using MS AppLocker

## What you need- Pre-lab steps?
- AD01 will be used as our domain controller.
- wks01 will be client within our domain

Download the following EXEs using Powershell wget from 10.0.17.40/software
- putty.exe
- winrar.exe
- 7zip.exe
- Example: `wget 192.168.7.240/putty.exe -OutFile putty.exe`


## Objectives: Configure AppLocker to
- Block EXEs not signed by Microsoft: Test by blocking Installation of Notepad++
- Allow an EXE not signed by Microsoft to run: Test with 7zip
