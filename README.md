# 👻 Ghost Gallery

A dark-themed Android gallery app with a hidden vault, neon themes and custom wallpapers.

## Features

- **All, Photos, Videos, Albums** tabs
- **Hidden Gallery**: double-tap the logo (top left) to open it
- **PIN lock** for the app and for the Hidden Gallery, each with its own on/off switch
- **Two delete options**:
  - Temporary Delete: moves files to *Recently Deleted* (can be restored)
  - Permanent Delete: removes files forever
- **Settings**:
  - Neon background colors
  - Built-in wallpapers or your own photo
  - Blur on/off switch for the wallpaper
- Multi-select with long press, swipe through photos in the viewer

## Install

1. Go to the **Releases** section of this repository.
2. Download `app-debug.apk`.
3. Open it and tap **Install**. Allow "Install unknown apps" if asked.
4. Open Ghost Gallery and allow the photos and videos permission.

Requires Android 11 or newer.

## Build it yourself

This repository builds the APK automatically with GitHub Actions.
Go to **Actions → Build APK**, open the latest run, and download the **GhostGallery-APK** artifact.

## Notes

- Hiding or deleting files shows a confirmation popup. This is an Android security rule.
- Blur works on Android 12 and newer.
- Videos open in your phone's default video player.
