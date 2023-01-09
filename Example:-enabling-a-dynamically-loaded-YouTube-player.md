Here's an example of how you can enable playback tracking for a YouTube video that is dynamically loaded, e.g. show a YouTube video in an overlay when the user clicks a button.

In your web page's code that loads the YouTube video dynamically, add a Custom Event at the end:

```javascript
var youtubeVideo = document.createElement('iframe');
youtubeVideo.src = "https://www.youtube.com/embed/..."; // the YouTube embed URL

/** START important code to add */
youtubeVideo.addEventListener('load', function() {
  // dispatch a Custom Event for Adobe Launch to detect
  var videoLoadedEvent = new CustomEvent('YouTube video loaded');
  this.dispatchEvent(videoLoadedEvent);
});
/** END important code to add */

// insert the YouTube video inside a particular <DIV> element
var placeholder = document.getElementById('youtube_video_placeholder');
placeholder.appendChild(youtubeVideo);
```

Then, in AEP Tags, create a Rule with a "Custom Event" Event Type that listens for the `YouTube video loaded` event. In that Rule, add the "Enable video playback tracking" Action Type from this extension.

If you're not familiar with Custom Events, not to worry. You can also use a Direct Call Event Type to perform the above function too. For example:

```javascript
/** START important code to add */
youtubeVideo.addEventListener('load', function() {
  // dispatch a Direct Call for Adobe Launch to detect
  _satellite.track('YouTube video loaded');
});
/** END important code to add */
```