Video playback currently has many limitations, on both iOS and macOS.

### **The best video experience is from Safari 17, which is available from iOS 17, iPadOS 17, macOS Sonoma, macOS Ventura, and macOS Monterey.**

Background:

The videos in ZIM files are using WEBM codec, which for which there's native support from Safari 17. 
The playback is supported via a JavaScript player, which currently relies on html5's `<video>` tag.

## iOS issue: starting a new video enters full screen, but the screen is black. This is a current, known issue. Solution: switch to Picture in Picture mode or exit the full screen mode and resume the video. From this point on, entering full screen should work as expected with both video and audio playing.

