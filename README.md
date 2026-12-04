# Forex Alarm

<a href="https://github.com/Hakaantkn/Forex-Factory-News-Alert-App/releases/latest/download/ForexAlarm-macOS-universal.zip"><strong>Download for Mac</strong></a>

A native macOS app that lists this week’s red-impact USD news from Forex Factory. Select individual headlines or use **Select all**, then save them to Apple Calendar with an alert 10 minutes before the news.

## Requirements

- macOS 14 or later
- Internet connection
- Apple Calendar access when saving events
- Universal build for Apple Silicon and Intel Macs

## First launch

This release is not notarized with an Apple Developer ID. If macOS blocks it, after unzipping the app in Downloads, open Terminal and run:

```sh
xattr -dr com.apple.quarantine "$HOME/Downloads/Forex Alarm.app"
```

If the app is in another folder, change the path in that command. Then open **Forex Alarm.app**.

See the [latest release](https://github.com/Hakaantkn/Forex-Factory-News-Alert-App/releases/latest) for the ZIP and SHA-256 checksum.
