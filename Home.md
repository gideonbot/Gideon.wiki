### Welcome to the Gideon wiki!

### Bot Self-hosting Setup Instructions:
* Clone the repo and install the dependencies
```
git clone https://github.com/adrifcastr/Gideon.git
[Windows] npm install --global --production windows-build-tools
[Linux/Mac OS] sudo apt-get install gcc
npm install
npm install -g nodemon
```
* Setup dotenv (`.env`) environment variables
```
CLIENT_TOKEN=yourdiscordapitoken
OPS_USER=youropensubtitlesusername
OPS_PASS=youropensubtitlespassword
OPS_UA=youropensubtitlesuseragent
IMG_CL=yourimgurimageclient
LOG_WEBHOOK_URL=yourwebhookurl
GOOGLE_API_KEY=yourgoogleapikey
GITHUB_OAUTH_TOKEN=yourgithuboauthtoken
WITAI_TOKEN=yourwitaitoken
```
* Run the bot

_Windows OS:_\
`start.bat (monitors file changes)`

_Linux/Mac OS_\
`./start.sh (monitors file changes)`