You can use CSS selector(s) to specify the YouTube IFrame elements that you want to enable video playback tracking on.

In this example, a `data-track-playback` attribute has been added to the first `<iframe>` element:

```html
<!-- this IFrame has the "data-track-playback" attribute -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/r_SRf063ffo" data-track-playback="yes" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<!-- this IFrame does NOT have the "data-track-playback" attribute -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/9mdMm7fJp2Q" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

Then, in the "Enable video playback tracking" Action Type from this extension:
1. Choose the "specific players" radio button.
2. Enter this in the "Players matching the CSS selector" field: `iframe[data-track-playback="yes"]`

When the web page is loaded, only the first YouTube IFrame element (the one for https://www.youtube.com/embed/r_SRf063ffo) will have its playback tracked.