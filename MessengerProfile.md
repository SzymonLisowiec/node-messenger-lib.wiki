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
This is [Persistent Menu](https://developers.facebook.com/docs/messenger-platform/messenger-profile/persistent-menu). **Warning! Persistent Menu not working if get_started isn't enabled.**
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

//You can add submenu:
//var submenu = defaultLocale.addSubMenu('My submenu');
//submenu.addAction(...);

menu.save();
```
`addAction` object:
```javascript
{
	"type": "", //`web_url` or `postback`
	"title": "", //Button title
	
	"url": "",  //only if `type` is set on `web_url`
	"payload": "", //only if `type` is set on `postback`
	
	"webview_height_ratio": "", //"Height of the Webview. Valid values include compact, tall, full."
	"messenger_extensions": false, //"Must be true if using Messenger Extensions."
	"fallback_url": "", //"URL to use on clients that don't support Messenger Extensions. If this is not defined, the url will be used as the fallback. It may only be specified if messenger_extensions is true."
	"webview_share_button": "", //"Set to hide to disable sharing in the webview (for sensitive info)."
}
```

#### whitelisted_domains(isEnabled[, domains, callback])
This is [Domain Whitelisting](https://developers.facebook.com/docs/messenger-platform/messenger-profile/domain-whitelisting).
 * `isEnabled` - `true` or `false` >> _boolean_
 * `domains` - Array of domains. **Required if `isEnabled` is set on `true`!** >> _array_
 * `callback` - Called when the requested data is available.
   * `response`
   * `body`

#### account_linking(isEnabled[, account_linking_url, callback])
This is [Account Linking URL](https://developers.facebook.com/docs/messenger-platform/messenger-profile/account-linking-url).
 * `isEnabled` - `true` or `false` >> _boolean_
 * `account_linking_url` - Authentication callback URL. Must use https protocol. **Required if `isEnabled` is set on `true`!** >> _string_
 * `callback` - Called when the requested data is available.
   * `response`
   * `body`

#### target_audience(isEnabled[, audience_type, whitelist, blacklist, callback])
This is [Target Audience](https://developers.facebook.com/docs/messenger-platform/messenger-profile/target-audience).
 * `isEnabled` - `true` or `false` >> _boolean_
 * `audience_type` - Audience type. Valid values include `all`, `custom`, or `none`. **Required if `isEnabled` is set on `true`!** >> _string_
 * `whitelist` - "List of ISO 3166 Alpha-2 codes. Users in any of the whitelist countries will see your bot on discovery surfaces on Messenger Platform." **Required if `isEnabled` is set on `true`!** >> _array_
 * `blacklist` - "List of ISO 3166 Alpha-2 codes. Users in any of the blacklist countries won't see your bot on discovery surfaces on Messenger Platform." **Required if `isEnabled` is set on `true`!** >> _array_
 * `callback` - Called when the requested data is available.
   * `response`
   * `body`

#### home_url(isEnabled[, url, webview_height_ratio, in_test, webview_share_button, callback])
This is [Chat Extension Home URL](https://developers.facebook.com/docs/messenger-platform/messenger-profile/home-url).
 * `isEnabled` - `true` or `false` >> _boolean_
 * `url` - "The URL to be invoked from drawer. **Must be whitelisted**. The URL must be on https. We don't support non-https protocol." **Required if `isEnabled` is set on `true`!** >> _string_
 * `webview_height_ratio` - "Controls the height of webview. Only allowed value is `tall`." **Required if `isEnabled` is set on `true`!** >> _string_
 * `in_test` - "Controls whether public users (not assigned to the bot or its Facebook page) can see the Chat Extension.
This should be set to true until the Chat Extension is ready to be used by others." **Required if `isEnabled` is set on `true`!** >> _boolean_
 * `webview_share_button` - "Controls whether the share button in the webview is enabled. Either `show` or `hide`, defaults to `hide`." **Required if `isEnabled` is set on `true`!** >> _string_
 * `callback` - Called when the requested data is available.
   * `response`
   * `body`