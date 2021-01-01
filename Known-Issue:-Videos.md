Video playback currently has many limitations, on both iOS and macOS.

Background: 

The videos in zim files are of webm codec, which iOS does not support natively. Playback is done via a JavaScript player. When the page loads, there is no `<video>` tag, but a `<canvas>` tag, and the video is rendered inside the `<canvas>` tag.

## Issue 1: Video playback is not in fullscreen

