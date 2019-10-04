### Welcome to the Gideon wiki!

### Bot Self-hosting Setup Instructions:
* Clone the repo and install the dependencies
```
git clone https://github.com/adrifcastr/Gideon.git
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
```
* Run the bot

_Windows OS:_\
`node index.js`\
`nodemon index.js (monitors file changes)`\
`start.bat (lazy & monitors file changes)`

_Linux/Mac OS_\
`node index.js`\
`nodemon index.js (monitors file changes)`