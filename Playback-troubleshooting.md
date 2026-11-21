# Playback troubleshooting

## Requirements
- **Kodi 19 (Matrix) or later.**
- The **[YouTube add-on](https://kodi.wiki/view/Add-on:YouTube)** (`plugin.video.youtube`), installed from the official Kodi repository. GMA.tv only finds the videos: the YouTube add-on plays them, so most playback problems are problems of the YouTube add-on or of YouTube itself.

## A video does not start
- **Try the video in the YouTube add-on.** If it fails there too, the cause is on the YouTube side: update the YouTube add-on, and check its own settings and its [issues](https://github.com/anxdpanic/plugin.video.youtube/issues). YouTube changes often, and a new version of the YouTube add-on usually follows.
- **Your country.** Some GMA videos can only be watched in the Philippines: YouTube then refuses them (*This video is not available in your country*).
- **A removed video.** GMA sometimes removes a video from YouTube after a while: the episode stays listed but can't be played.
- Check your Internet connection, and raise *HTTP request time out* in the *Advanced* settings on a slow network.

## The video freezes after a few seconds
On some devices, the picture freezes a few seconds after the start while the sound may go on. Turning off the hardware acceleration of Kodi usually solves it: *Settings* > *Player* > *Videos* (set the settings level to *Advanced* or *Expert* at the bottom left if the option is not shown), then turn off *Allow hardware acceleration*. The name of the option depends on the device: *VideoToolbox* on a Mac, *DXVA2* on Windows, *MediaCodec* on Android and Fire TV. It doesn't happen on every device: leave it on if your videos play well, as decoding without it uses more processor.

## A show or an episode is missing
See [Catalog](Catalog#when-something-is-missing-or-wrong).

## Reporting a bug
Open an [issue](https://github.com/cmik/plugin.video.gmatv/issues) with your device and platform, the add-on version, how to reproduce it, and the lines of `kodi.log` (turn on *Enable debug mode* in the *Advanced* settings, level INFO or more, then reproduce). The [Kodi Logfile Uploader](https://kodi.wiki/view/Add-on:Kodi_Logfile_Uploader) add-on helps share the log. **Read the log before posting it.**
