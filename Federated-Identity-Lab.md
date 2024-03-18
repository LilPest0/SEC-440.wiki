## Step 1 -Create OAuth “Test” App in Github

OAuth Settings in Github
- Under Settings->Developer Settings, Create an OAuth Application in Github which will generate
- A client ID (this is public)
- A client Secret (guard this like a private key)
- You will need to specify the Home Page and Callback URL of your application similar to the screenshot below

![image](https://github.com/LilPest0/SEC-440/assets/90120192/8839a881-1cce-4dc7-9968-432b16e6cef1)

- Create a client secret

![image](https://github.com/LilPest0/SEC-440/assets/90120192/e4ad06cf-da5c-4da2-8062-b157a2a95595)

## Step 2: Get your Test  environment up and running.  

Step 2 Overview
- Create a Flask web app to run under python3's “venv” module
- The web app source [code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) works, but you are going to need to adjust it so that sensitive data is not mixed with your source code and that the application runs over tls (self signed is just fine).  See below and demo for specific guidance.

On xubuntu-lan:
```
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
sudo apt install python3.10-venv
pip3 install virtualenvwrapper
mkdir oauthlab
cd oauthlab
sudo nano creds.json
```

creds.json: 
```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```

- Replace potato with the client id from the oauth Test app
- Replace carrot with the client secret generated from the oauth Test app

```
sudo nano webapp.py
```

* Copy [Flask Web App Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) to a file called webapp.py
* Some customizations:
  * Have it “import json”
  * Have it read in creds.json

![image](https://github.com/LilPest0/SEC-440/assets/90120192/63ae5217-34dd-47fe-b149-81f6e6e0b67e)

In terminal:
```
python3 -m venv venv
source venv/bin/activate
pip3 install wheel
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oauthlib
python3 webapp.py
```

Open local Firefox and browse to https://127.0.0.1:5000/

- Should see the JSON content of the users github profile!


### Deliverable 2:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/d75282e1-c3d2-461b-8c5e-11213ba80ede)

## Step 3: Monitor the OAuth Process

### Deliverable 1:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/40b363c2-25ab-4249-876a-48cf76af8dc3)

### Deliverable 3:

I found my plaintext password 💀

### Deliverable 4: 

![image](https://github.com/LilPest0/SEC-440/assets/90120192/4787eeb7-d15c-4a07-90f6-24c2eaa58e22)

### Deliverable 5:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/6e9b5425-df17-4a2a-a67a-3f9e3dd7fe47)

### Deliverable 6.  Upload your application to git, make sure your credentials are not uploaded.  Provide a screenshot that shows your src directory and a listing of your .gitignore file similar to the one below 

```
pip3 freeze > requirements.txt
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/08cb8d74-9670-4f11-bd94-fc472993d24f)


