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
- t2.micro instance type
- Select the SEC480 key pair
- Default network settings
- Review and launch