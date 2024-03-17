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

```
from requests_oauthlib import OAuth2Session
from flask import Flask, request, redirect, session, url_for
from flask.json import jsonify
import os
import json

fileObject = open("creds.json", "r")
jsoncontent = fileObject.read()
creds = json.loads(jsoncontent) 


app = Flask(__name__)


# This information is obtained upon registration of a new GitHub OAuth
# application here: https://github.com/settings/applications/new
client_id = creds['client_id']
client_secret = creds['client_secret']
authorization_base_url = 'https://github.com/login/oauth/authorize'
token_url = 'https://github.com/login/oauth/access_token'


@app.route("/")
def demo():
    """Step 1: User Authorization.

    Redirect the user/resource owner to the OAuth provider (i.e. Github)
    using an URL with a few key OAuth parameters.
    """
    github = OAuth2Session(client_id)
    authorization_url, state = github.authorization_url(authorization_base_url)

    # State is used to prevent CSRF, keep this for later.
    session['oauth_state'] = state
    return redirect(authorization_url)


# Step 2: User authorization, this happens on the provider.

@app.route("/callback", methods=["GET"])
def callback():
    """ Step 3: Retrieving an access token.

    The user has been redirected back from the provider to your registered
    callback URL. With this redirection comes an authorization code included
    in the redirect URL. We will use that to obtain an access token.
    """

    github = OAuth2Session(client_id, state=session['oauth_state'])
    token = github.fetch_token(token_url, client_secret=client_secret,
                               authorization_response=request.url)

    # At this point you can fetch protected resources but lets save
    # the token and show how this is done from a persisted token
    # in /profile.
    session['oauth_token'] = token

    return redirect(url_for('.profile'))


@app.route("/profile", methods=["GET"])
def profile():
    """Fetching a protected resource using an OAuth 2 token.
    """
    github = OAuth2Session(client_id, token=session['oauth_token'])
    return jsonify(github.get('https://api.github.com/user').json())


if __name__ == "__main__":
    # This allows us to use a plain HTTP callback
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"

    app.secret_key = os.urandom(24)
    # app.run(debug=True)
    app.run(ssl_context="adhoc")
```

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


