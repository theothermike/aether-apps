# Aether for Android

Aether plays films, shows, music, photos, books and podcasts from a computer at home, yours or a friend's. These are its apps for phones, tablets and TVs.

**You need an invite from someone who runs an Aether server.** The server and the code aren't public yet.

| For | Download |
|---|---|
| A phone or tablet with Android 8 or later | [**aether-phone.apk**](https://github.com/theothermike/aether-apps/releases/latest/download/aether-phone.apk) |
| A TV with Google TV, or an NVIDIA Shield | [**aether-tv.apk**](https://github.com/theothermike/aether-apps/releases/latest/download/aether-tv.apk) |

On an iPhone, iPad or computer you don't need an app. Open the address of the server in a browser there.

## On a phone or tablet

1. Open this page on it, and press **aether-phone.apk** above. Your browser may say that the file could be harmful. It says so about every app that isn't from the store.
2. Open the file. Android asks whether apps from your browser may be installed. Allow that, go back, and press **Install**.
3. Open Aether. Press **Scan a code** and point it at your invite. Or copy the link of the invite, and press **Paste an invite**.

## On a TV with Google TV

1. In the TV's **Settings**, go to **System** > **About**. Press **Android TV OS build** at the bottom until it says that you're a developer. Without this, the TV doesn't let you allow anything in step 4.
2. Install the app **Downloader** from the store. It's by AFTVnews, and orange.
3. Open it, and type the address of the server with `/tv` behind it, such as `192.168.1.20:8447/tv`. In a house without the server, it's `github.com/theothermike/aether-apps/releases/latest/download/aether-tv.apk`.
4. The TV says that it may not install apps from there. Press **Settings**, allow it for Downloader, and go back. Press **Install**.
5. Open Aether. It finds the server by itself, and shows four letters. Type them in Aether on your phone or computer, under **Settings** > **Your devices**. In a house without the server, scan the code that it shows with Aether on your phone.

## On an NVIDIA Shield

The same, without step 1. The place to allow it is **Settings** > **Device Preferences** > **Security & restrictions** > **Unknown sources** > **Downloader**.

## New versions

They come by themselves. The server fetches them from here, and then the app offers them.

All of them are signed with the same key, so Android refuses an update from anybody else. The SHA-256 of its certificate is `7cfd116e7ff5a8909d15434874bfa13648ff0c19833b38a1c81d6058347b924a`.

## FFmpeg

The apps play some kinds of sound with FFmpeg. This software uses code of [FFmpeg](https://ffmpeg.org) licensed under the [LGPLv2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) and its source can be downloaded [here](https://github.com/theothermike/aether-apps/releases/latest/download/ffmpeg-source.tar.xz).
