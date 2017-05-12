**node-messenger-lib** is a simple and light library to support API of Facebook's Messenger platform.

## Installation:
```
npm install messenger-lib
```

## Fast Example:
```javascript
'use strict';
const fs = require('fs');
const app = require('express')();
const https = require('https');
const bodyParser = require('body-parser');

const Messenger = require('messenger-lib')({
	verify_token: 'FACEBOOK_VERIFY_TOKEN',
	page_token: 'FACEBOOK_PAGE_TOKEN'
});

app.use(bodyParser.urlencoded({extended: false}));
app.use(bodyParser.json());

app.get('/webhook', function(req, res){
	Messenger.webhook(req, res);
});

app.post('/webhook', function(req, res){
	Messenger.webhook(req, res);
});

https.createServer({
	key: fs.readFileSync('YOUR_SSL_KEY_FILE', 'utf8'),
	cert: fs.readFileSync('YOUR_SSL_CRT_FILE', 'utf8')
}, app).listen(2053);

Messenger.on('message', function(message){
	
	if(!message.isEcho){
		
		var msg = new Message(message.sender);
		
		msg.setText('Bot received your message: '+message.text);
		msg.send();
		
	}
	
});
```
Values to replace:
 * _**FACEBOOK_VERIFY_TOKEN**_ - Random string to verification when register a webhook.
 * _**FACEBOOK_PAGE_TOKEN**_ - https://developers.facebook.com/apps/<YOUR APP ID\>/messenger/
 * _**YOUR_SSL_KEY_FILE**_ - Path to your SSL key file, e.g. domain.com.key
 * _**YOUR_SSL_CRT_FILE**_ - Path to your SSL certificate file, e.g. domain.com.crt

## LICENSE
MIT