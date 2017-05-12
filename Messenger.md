`node-messenger-lib` is split into multiple parts. Currently: **Messenger (main)** and **MessengerProfile**.

## Methods

## Events
```javascript
//Simple event listener
Messenger.on('message', function(message){
	console.log('Received message: '+message.text);
});
```
You can remove event listener using a method **removeEventListener(type, listener)**.

### message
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

### message_delivered
 * `ids` - Ids of delivered messages >> _array_
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `watermark` - Timestamp of last delivered message >> _number_
 * `seq` - Sequence number >> _number_

### message_readed
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `watermark` - Timestamp of last readed message >> _number_
 * `seq` - Sequence number >> _number_

### postback
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `payload` - Payload >> _string_
[Read More](https://developers.facebook.com/docs/messenger-platform/webhook-reference/postback)

### account_linking
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_
 * `account_linking` - Accoung linking data [Read More](https://developers.facebook.com/docs/messenger-platform/webhook-reference/account-linking) >> _string_

### referral
 * `sender` - Sender account id >> _string_
 * `recipient` - Recipient account id >> _string_
 * `time` - Timestamp >> _number_