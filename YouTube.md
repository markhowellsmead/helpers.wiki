## Control an embedded YouTube video player

* [Using the API](https://developers.google.com/youtube/iframe_api_reference)
* [Controls reference](https://developers.google.com/youtube/iframe_api_reference#Playback_controls)

```javascript
$('.youtube_player_iframe').each(function(){
	this.contentWindow.postMessage('{"event":"command","func":"stopVideo","args":""}', '*')
	this.contentWindow.postMessage('{"event":"command","func":"playVideo","args":""}', '*')
});
```