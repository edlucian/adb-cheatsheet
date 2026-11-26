# adb-cheatsheet

Some `adb` / shell commands I keep forgetting. Just notes, nothing sensitive.

## Device

```bash
adb devices -l
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
```

## Install / uninstall

```bash
adb install -r app.apk
adb install -r -d app.apk      # allow downgrade
adb uninstall com.example.app
adb shell pm list packages -3   # third-party only
```

## Files

```bash
adb push local.txt /sdcard/Download/
adb pull /sdcard/Download/log.txt .
```

## Logs

```bash
adb logcat -c
adb logcat -v time *:E
adb logcat -d -b crash
```

## Screen

```bash
adb exec-out screencap -p > shot.png
adb shell input tap 540 1200
adb shell input swipe 540 1600 540 400 300
```