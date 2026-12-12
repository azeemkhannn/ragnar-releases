# Ragnar

Ragnar is an Android app for saving videos and audio from the links you share with it.
Share a link from YouTube, TikTok, Instagram or most other apps and pick Ragnar, or paste
it, then choose a quality and download.

This repository holds Ragnar's **releases** (APK files), its privacy policy and the licenses
of the open-source parts it uses. Ragnar isn't on Google Play.

## Download

Get the newest version from **[Releases](../../releases/latest)**:

- `ragnar-<version>-arm64-v8a.apk`: almost every Android phone (pick this one if unsure)
- `ragnar-<version>-x86_64.apk`: emulators and some Chromebooks

Ragnar needs Android 7.0 or newer. Your browser or Android may ask you to allow installing
apps from this source the first time.

**Updates:** Ragnar shows a banner when a new version is out. Updates install over the old
version and keep your downloads. Ragnar's download engine also updates itself, so most sites
keep working between app releases.

## Privacy

Ragnar has no accounts, no servers of its own and no analytics. It shows ads from Adsterra.
Read the **[privacy policy](PRIVACY.md)**.

## Help

Found a problem or a link that doesn't work? [Open an issue](../../issues).

Only download content you have the right to download.

## Open-source software in Ragnar

| Part | License | |
|------|---------|--|
| yt-dlp (download engine) | Unlicense | [licenses/yt-dlp-LICENSE.txt](licenses/yt-dlp-LICENSE.txt) |
| yt-dlp-ejs | Unlicense | [licenses/yt-dlp-ejs-LICENSE.txt](licenses/yt-dlp-ejs-LICENSE.txt) |
| LAME 3.100 (MP3 encoder, unmodified, as a separate library `libmp3lame.so`) | LGPL 2.0 or later | [licenses/lame-COPYING.txt](licenses/lame-COPYING.txt) · source: https://sourceforge.net/projects/lame/files/lame/3.100/ |
| Python 3.13 (via Chaquopy) | PSF License | https://docs.python.org/3/license.html |
| Chaquopy | MIT | https://github.com/chaquo/chaquopy/blob/master/LICENSE.txt |
| React Native, Expo | MIT | https://github.com/facebook/react-native · https://github.com/expo/expo |
