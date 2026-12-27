# Multi Space for Android

Multi Space is a personal-use Android app build based on the VirtuAndroid virtualization project. It is intended to let a user install and run separate virtual copies of apps on a non-rooted Android phone.

## Implemented in the current build pipeline

- Branded app name and original Multi Space icon.
- Android package visibility permission for the app picker on Android 11 and later.
- Separate virtual app installations using the upstream virtualization engine.
- A maximum of five virtual installations per selected app.
- Vietnamese labels for the main app actions and clone-limit error.
- Reproducible upstream source pin: `virtuandroid/VirtuAndroid` commit `06ca38b925d3d038cdfabee25cce7196ca03e00d`.

## Compatibility status

The Android project compiles in GitHub Actions. Compilation is not proof that every guest app works on every device. Zalo, WhatsApp, notification delivery, camera, microphone, contacts, media access, and Samsung One UI background behavior still require real-device testing on the Galaxy S23 Ultra. Do not uninstall or clear data from the original apps while testing.

The five-copy limit is a software limit in the modified installer. It does not guarantee that every app can run five sessions concurrently; memory, app integrity checks, Google services, and guest-app restrictions can affect compatibility.

## Build

Open **Actions → Build Multi Space Android APK → Run workflow**. Download the `multi-space-debug-apk` artifact from a successful run.

## Upstream and licensing

- Engine source: https://github.com/virtuandroid/VirtuAndroid
- The upstream project declares GPL-3.0 and also carries a notice referring to a separate VirtualApp commercial-use restriction. This repository is for a personal evaluation build. Obtain a proper rights and licensing review before public redistribution or commercial use.
- The upstream source and license notices must be retained with any source distribution.
