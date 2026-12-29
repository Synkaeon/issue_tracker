# Synkaeon issue tracker

Report bugs and request features for Synkaeon here.

## Before you report

- Update to the latest official build for your device.
- [Search the open and closed issues](https://github.com/Synkaeon/issue_tracker/issues?q=is%3Aissue) first. If yours is there, add your details to it instead of opening a new one.
- Turn off root modules and go back to the stock kernel, then check if it still happens.
- One bug per issue, in English.

Unofficial builds aren't supported here. Ask whoever built yours.

[Open an issue](https://github.com/Synkaeon/issue_tracker/issues/new/choose)

## Getting logs

Crashes and things that stop working need a log. Take it right after the bug happens.

| Problem | Command |
|---|---|
| App crash, or something doesn't work | `adb logcat -d > logcat.txt` |
| The whole phone restarted | `adb shell su -c "cat /sys/fs/pstore/*" > pstore.txt` (needs root) |
| Wrong blur, glass or flicker | `adb shell dumpsys SurfaceFlinger > sf.txt`, while it's on screen |
| Doesn't boot | `adb logcat > logcat.txt`, while it's stuck |

Attach the file to the issue. Logs can hold account names, phone numbers and Wi-Fi names, and issues are public, so look through them first.

## What happens next

The device's maintainer gets notified. Official devices are listed in [OTA](https://github.com/Synkaeon/OTA/tree/cnb/devices).

For questions and help, use [Telegram](https://t.me/SynkaeonChat) or [Discord](https://discord.gg/kRJuWw3cHW).
