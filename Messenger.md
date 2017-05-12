## Construction
```javascript
const Messenger = new require('messenger-lib')({
	verify_token: 'FACEBOOK_VERIFY_TOKEN',
	page_token: 'FACEBOOK_PAGE_TOKEN'
});
```

## Methods

#### webhook(request, response)
You need to hook this function to requests listener for `POST` and `GET` methods on route `/webhook`. [Look example](https://github.com/SzymonLisowiec/node-messenger-lib/wiki)

#### Message(recipients)
 * `recipients` - Recipient id (_string_) or Array of multiple recipients ids

[Go to read about using Message (send, attachments etc.)](https://github.com/SzymonLisowiec/node-messenger-lib/wiki/Message)

#### MessengerProfile()
[Go to read about using MessengerProfile(Get Started Button, Persistent Menu etc.)](https://github.com/SzymonLisowiec/node-messenger-lib/wiki/MessengerProfile)

#### getUserProfile(userid[, callback])
 * `userid` - e.g. sender of message >> _string_
 * `callback` - Called when the requested data is available. >> _function_
   * `response` - object with keys: `first_name`, `last_name`, `profile_pic`, `locale`, `timezone`, `gender`, `last_ad_referral`

#### callAPI(action, method[, data, callback])
 * `action` - API action e.g. /me/messages >> _string_
 * `method` - method of request e.g. post >> _string_
 * `data` - json object to send using request >> _string_
 * `callback` - Called when the requested data is available. >> _function_
   * `response`
   * `body`

## Events
```javascript
//Simple event listener
Messenger.on('message', function(message){
	console.log('Received message: '+message.text);
});
```
You can remove event listener using a method **removeEventListener(type, listener)**.

#### message
 * `id` - Message id >> _string_
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `text` - Message content >> _string_
 * `attachments` - Message attachments [Read More](https://github.com/SzymonLisowiec/node-messenger-lib/wiki/Attachments) >> _array_
 * `time` - Timestamp >> _number_
 * `isEcho` - If `true`, the sender of the message is our bot >> _boolean_
 * `isQucikReply` - If `true`, user answered by using "Quick replies" >> _boolean_
 * `appId` - If sender is a page, this property have app_id of this page >> _number_
 * `metadata` - Your custom data, included when sending message and receiving with echo >> _string_

#### message_delivered
 * `ids` - Ids of delivered messages >> _array_
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `watermark` - Timestamp of last delivered message >> _number_
 * `seq` - Sequence number >> _number_

#### message_readed
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `watermark` - Timestamp of last readed message >> _number_
 * `seq` - Sequence number >> _number_

#### postback
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `payload` - Payload >> _string_
[Read More](https://developers.facebook.com/docs/messenger-platform/webhook-reference/postback)

#### quick_reply
 * `id` - Message id >> _string_
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `payload` - Payload >> _string_

#### account_linking
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `status` - `linked` or `unlinked`  >> _string_
 * `authorization_code` - Authorization code  >> _string_
[Read More](https://developers.facebook.com/docs/messenger-platform/webhook-reference/account-linking)

#### referral
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `referral` - Referral data >> _object_
    * `ref` - ref data if specified in the AD
    * `ad_id` - id of the AD
    * `source` - Source of visitor
    * `type` - referral type
[Read More](https://developers.facebook.com/docs/messenger-platform/webhook-reference/referral)