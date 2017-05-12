## Construction
```javascript
var MessengerProfile = new Messenger.MessengerProfile();
```

## Methods

#### get_started(isEnabled[, payload, callback])
This is [Get Started Button](https://developers.facebook.com/docs/messenger-platform/messenger-profile/get-started-button), displayed when first open message window with bot.
 * `isEnabled` - `true` or `false` >> _boolean_
 * `payload` - Payload. **Required if `isEnabled` is set on `true`!** >> _string_
 * `callback` - Called when the requested data is available.
   * `response`
   * `body`

#### greeting_text(isEnabled)
This is [Greeting Text](https://developers.facebook.com/docs/messenger-platform/messenger-profile/greeting-text), displayed when first open message window with bot.
 * `isEnabled` - `true` or `false` >> _boolean_