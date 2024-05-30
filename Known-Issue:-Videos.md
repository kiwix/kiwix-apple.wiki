Video playback currently has many limitations, on both iOS and macOS.
### **TLDR: The best video experience is from Safari 17, which is available from iOS 17, iPadOS 17, and on macOS Sonoma.**

Here is the current status depending on the OS version:

| macOS Sonoma +            |   |
| ------------------------- | - |
| plays audio / video       | 1 |
| user can seek             | 1 |
| fullscreen                | 1 |

| macOS Ventura -           |   |
| ------------------------- | - |
| plays audio / video       | 1 |
| user can seek             | 0 |
| fullscreen                | 1 |

| iOS / iPadOS 17 +         |   |
| ------------------------- | - |
| plays audio / video       | 1 |
| user can seek             | 1 |
| fullscreen                | 1 |

| iOS / iPadOS 16 -         |   |
| ------------------------- | - |
| plays audio / video       | 0 |
| user can seek             | 0 |
| fullscreen                | 0 |


Background:

The videos in ZIM files are using WEBM codec, for which there's native support from Safari 17. 
The playback is supported via a JavaScript player, which currently relies on html5's `<video>` tag.

### 1) iOS known issue: starting a new video enters full screen, but the screen is black.

Solution: switch to Picture in Picture mode or exit the full screen mode and resume the video. From this point on, entering full screen should work as expected with both video and audio playing.

### 2) Airplay is not working.

This is a known issue, and a limitation from Apple side, that WEBM is not yet supported for AirPlay.

### 3) on macOS the video is not "taking up" the full screen

This might happen depending on the initial size of the app screen. 
Solution: hide the side bar, and make the app itself full screen first using the green system icon (top left corner). After this make the video content full screen.

### 4) Playing / seeking is not working on Safari with a lower version than 17 (below iOS 17, and below macOS Sonoma).

Solution: update to the latest possible system (which will update as well WKWebView, supporting webm playback).

