You can use CSS selector(s) to select the YouTube videos that you want to enable video playback tracking for. This provides you with the flexibility of choosing specific videos that you want to track, instead of choosing all videos by default.

# Example

In this example, a `data-track-playback` attribute has been added to the first YouTube video, because we want to track the playback behaviour of that first video only.

```html
<!-- this IFrame has the "data-track-playback" attribute -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/r_SRf063ffo" data-track-playback="yes" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<!-- this IFrame does NOT have the "data-track-playback" attribute -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/w7MvvbRbI7s" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
```

# Setup

Follow the steps described in [Tutorial 1: basic implementation](./Tutorial-1:-basic-implementation) to setup the Rules and Data Elements.

However, you will need to change the "Enable video tracking" Rule to track specific players that match the provided CSS selector.

## Rules

### Enable video tracking

In this Rule, use this Action:

![[Rule: Enable video tracking | Action: YouTube Playback > Enable video playback tracking]](./Tutorial-2/rule-enable-video-tracking-action-youtube-playback-enable-video-playback-tracking.png?raw=true)
- Extension: YouTube Playback
- Action Type: Enable video playback tracking
- Action Configuration settings:
    - Use this extension with: specific players
    - Players matching the CSS selector: `iframe[data-track-playback="yes"]`
    - Load YouTube IFrame API script if it hasn't been loaded yet: selected

In our example, this CSS selector will select the first YouTube video.

> **Important!**
>
> Ensure that the "Enable video tracking" Rule has _one_ Action only, which is the one shown above. Do not include the Action from Tutorial 1. If you include that Action too, then you will end up tracking _all_ YouTube videos, instead of the specific ones.

Continue with the rest of Tutorial 1 to finish setting up the video playback tracking.

# How it works

When the user opens a web page that embeds your YouTube videos, then the "Enable YouTube video tracking" Rule runs and goes through all of the videos in that page. It finds those videos that match the CSS selector (in the video's `<iframe>` HTML code) and enables tracking _for only those videos_. Any other YouTube video that does not match the CSS selector will not be enabled.

So, in our example, only the first YouTube video (the one for https://www.youtube.com/embed/r_SRf063ffo) will have its playback tracked. Playback for the second YouTube video (https://www.youtube.com/embed/w7MvvbRbI7s) will _not_ be tracked at all.