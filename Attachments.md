## All supported attachments (and example array of attachments)
```json
[
	
	{
		"type": "image",
		"payload": {
			"url": "http://example.com/image1.jpg"
		}
	},
	
	{
		"type": "video",
		"payload": {
			"url": "http://example.com/video.mp4"
		}
	},
	
	{
		"type": "audio",
		"payload": {
			"url": "http://example.com/audio.mp3"
		}
	},
	
	{
		"type": "file",
		"payload": {
			"url": "http://example.com/file.pdf"
		}
	},
	
	{
		"type": "location",
		"payload": {
			"coordinates": {
				"lat": 52.2304641,
				"long": 21.0116848
			}
		}
	}
	
]
```

Raw documentation from Facebook, here: [https://developers.facebook.com/docs/messenger-platform/webhook-reference/message](https://developers.facebook.com/docs/messenger-platform/webhook-reference/message)