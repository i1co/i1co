# Multi Space — Android virtualization prototype

This repository contains the remote build pipeline for evaluating the VirtuAndroid engine on a Samsung Galaxy S23 Ultra.

## Current status

- The first workflow builds the upstream VirtuAndroid debug APK as an **engine evaluation artifact**.
- This is **not yet a branded Multi Space release** and does not guarantee that Zalo or WhatsApp work correctly.
- The target of five isolated copies per app requires device testing and additional integration work.
- The upstream project README states GPL-3.0 and includes a notice that commercial use is forbidden under the upstream VirtualApp declaration. Review licensing before redistribution or commercial use.

## Build

Open **Actions → Build Multi Space engine APK → Run workflow**. When the run completes, open the run and download the artifact named `virtuandroid-engine-debug-apk`.

## Upstream

- https://github.com/virtuandroid/VirtuAndroid
