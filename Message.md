Simple sending messages.

## Construction
```javascript
var recipient = ''; //id of our recipient
var msg = new Message(recipient);
```

## Methods

#### setText(text)
 * `text` - your message >> _string_

#### setAttachment(attachment)
 * `attachment` - attachment object (all supported attachments [HERE](https://github.com/SzymonLisowiec/node-messenger-lib/wiki/Attachments)) >> _object_

_Unfortunately Messenger not allow to send message with multiple attachments._

#### addQuickReply(quickreply)
 * `quickreply` - _object_ of quick reply, having:
   * `content_type` - `text` or `location` >> _string_
   * `title` - Caption of button (20 character limit) >> _string_
   * `payload` - Payload (1000 character limit). Not used when if `content_type` is set on `location`. >> _string_
   * `image_url` - Url to icon of quick reply >> _string_

#### send()
Sending message.

#### setTemplate_Buttons(text, sharable, buttons)
 * `text` - your message >> _string_
 * `sharable` - "Set to false to disable the native share button in Messenger for the template message." >> _boolean_
 * `buttons` - Array of buttons (supported buttons [HERE](https://developers.facebook.com/docs/messenger-platform/send-api-reference/buttons) >> _array_

On this moment, `node-messenger-lib` supporting only buttons template. [Read more about messages templates](https://developers.facebook.com/docs/messenger-platform/send-api-reference/templates)

## Examples

#### Send text message
```javascript
var msg = new Message(RECIPIENT);
msg.setText('Hello World!');
msg.send();
```

#### Send image
```javascript
var msg = new Message(RECIPIENT);
msg.setAttachment({
	type: 'image',
	payload: {
		url: 'http://example.com/smile.png'
	}
});
msg.send();
```

#### Send text message with quick replies
```javascript
var msg = new Message(RECIPIENT);
msg.setText('Are you sure?');

msg.addQuickReply({
	content_type: 'text',
	title: 'Yes',
	payload: 'ANSWER_YES'
});

msg.addQuickReply({
	content_type: 'text',
	title: 'No',
	payload: 'ANSWER_NO'
});

msg.send();
```