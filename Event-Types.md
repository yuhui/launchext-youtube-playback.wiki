<table>
  <tr>
    <th>Event Type</th>
    <th>Description</th>
    <th>Available configuration options</th>
  </tr>
  <tr>
    <td>API Changed</td>
    <td>The YouTube player has loaded (or unloaded) a module with exposed API methods.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Autoplay Blocked</td>
    <td>The user's browser blocks autoplay or scripted video playback features, collectively referred to as "autoplay"..</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Player Error</td>
    <td>An error has occurred in the YouTube player.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Player Ready</td>
    <td>The YouTube player is loaded and ready to receive events from the YouTube IFrame API.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Player Removed</td>
    <td>The YouTube player is unloaded from the browser window, e.g. when the browser navigates to another page, when the browser tab/window is closed, etc.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Playback Quality Changed</td>
    <td>The video playback quality has changed.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Playback Rate Changed</td>
    <td>The video playback rate has changed.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Buffering</td>
    <td>The YouTube player is buffering a video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Cued</td>
    <td>The YouTube player has cued a video for playing.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Ended</td>
    <td>The YouTube player has finished playing a video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Milestone</td>
    <td>
      The YouTube player has reached a particular moment ("milestone") in the playing video.<br />
      &nbsp;<br />
      For "live" videos, milestones are based on when the video has started playing.
    </td>
    <td>
      Set fixed thresholds by percentages or seconds, e.g. "25, 50, 75 per cent".<br />
      &nbsp;<br />
      Only seconds-based thresholds can be used with "live" videos.
    </td>
  </tr>
  <tr>
    <td>Video Paused</td>
    <td>The YouTube player has paused a video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Playing</td>
    <td>The YouTube player is playing a video.</td>
    <td>Set it differently based on the playback state:
      <ul>
        <li>When the video has started playing after it had been first loaded.</li>
        <li>When the video has resumed playing after it had been paused.</li>
        <li>When the video has restarted playing after it had ended.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Video Unstarted</td>
    <td>The YouTube player has loaded a video but is not playing it.</td>
    <td>&nbsp;</td>
  </tr>
</table>