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

**This method have locale preferences. You must use submethod `addLocale()`, to specify them.**
```javascript
var greeting = MessengerProfile.greeting_text(true);
greeting.addLocale('default', 'Hello adventurer!'); //specify text for all locales
greeting.addLocale('en_US', 'Hello adventurer!'); //specify text for one locale
greeting.addLocale('pl_PL', 'Witaj wędrowcze!');
greeting.save();
```

#### persistent_menu(isEnabled)
This is [PersistentMenu](https://developers.facebook.com/docs/messenger-platform/messenger-profile/persistent-menu).
 * `isEnabled` - `true` or `false` >> _boolean_

**This method have locale preferences. You must use submethod `addLocale()`, to specify them.**
```javascript
var menu = MessengerProfile.persistent_menu(true);

var composer_input_disabled = true; //"Set to true to disable user input in the menu. This means users will only be able to interact with your bot via the menu, postbacks, buttons, and webviews."

var defaultLocale = menu.addLocale('default', composer_input_disabled); //specify menu option for all locales
defaultLocale.addAction({
	type: 'web_url',
	title: 'Google',
	url: 'http://google.com'
});

//Effect: All users see "Google" in persistent menu.

var polandLocale = menu.addLocale('pl_PL', composer_input_disabled); //specify menu option for Poland
polandLocale.addAction({
	type: 'postback',
	title: 'Weather',
	payload: 'SHOW_ME_WEATHER'
});

//Effect: Option "Weather" has been seen only users from Poland.

menu.save();
```
`addAction` object:
```json

```