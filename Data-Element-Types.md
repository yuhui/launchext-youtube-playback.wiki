<table>
  <tr>
    <th>Data Element</th>
    <th>Description</th>
    <th>Data type</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>Player State</td>
    <td>Current state of the YouTube player.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Error Code</td>
    <td>Numeric code that identifies the type of error that has occurred.</td>
    <td>Integer</td>
    <td>Only available with the "Player Error" Event Type.</td>
  </tr>
  <tr>
    <td>Error Message</td>
    <td>Message about the error that occurred.</td>
    <td>String</td>
    <td>Only available with the "Player Error" Event Type.</td>
  </tr>
  <tr>
    <td>Module Names</td>
    <td>Comma-separated list of module names that have been loaded.</td>
    <td>String</td>
    <td>Only available with the "API Changed" Event Type.</td>
  </tr>
  <tr>
    <td>Video Current Time</td>
    <td>Elapsed time in seconds since the video started playing.</td>
    <td>Floating point number</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Duration</td>
    <td>Duration in seconds of the currently playing video.</td>
    <td>Integer</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video ID</td>
    <td>YouTube ID of the currently loaded/playing video.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Loaded Fraction</td>
    <td>Fraction of the video between <code>0</code> and <code>1</code> that the player shows as buffered.</td>
    <td>Floating point number</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Milestone</td>
    <td>Milestone that has been played for the currently playing video.</td>
    <td>String</td>
    <td>Only available with the "Video Milestone" Event Type.</td>
  </tr>
  <tr>
    <td>Video Muted</td>
    <td>Whether the video is muted (<code>true</code>) or unmuted (<code>false</code>).</td>
    <td>Boolean</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Playback Quality</td>
    <td>New playback quality of the currently playing video.</td>
    <td>String</td>
    <td>Only available with the "Video Playback Quality Changed" Event Type.</td>
  </tr>
  <tr>
    <td>Video Playback Rate</td>
    <td>Playback rate of the currently playing video.</td>
    <td>Floating point number</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Played Segment Time</td>
    <td>Duration of seconds since the video was last played.</td>
    <td>Floating point number</td>
    <td>Only available with the "Video Paused", "Video Ended" and "Player Removed" Event Types.</td>
  </tr>
  <tr>
    <td>Video Played Total Time</td>
    <td>Total duration of seconds between all the video plays and pauses.</td>
    <td>Floating point number</td>
    <td>Only available with the "Video Paused", "Video Ended" and "Player Removed" Event Types.</td>
  </tr>
  <tr>
    <td>Video Title</td>
    <td>YouTube title of the currently loaded/playing video.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Type</td>
    <td>Type of the currently loaded/playing video: <code>live</code><code>video-on-demand</code>.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video URL</td>
    <td>YouTube URL of the currently loaded/playing video.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Volume</td>
    <td>The player's current volume between <code>0</code> and <code>100</code>.</td>
    <td>Integer</td>
    <td>&nbsp;</td>
  </tr>
</table>