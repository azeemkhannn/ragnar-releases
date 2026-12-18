# Ragnar privacy policy

_Last updated: 18 December 2026_

Ragnar is an Android app for saving videos and audio from links you share with it. It is
made by **Azee studio**. This page explains what data the app handles. In short: Ragnar has
no accounts and no servers of its own, and it doesn't collect analytics. It shows ads from
Adsterra.

## What stays on your phone

- **Links you share or paste.** Ragnar sends them straight from your phone to the website the
  link points to (for example YouTube or TikTok) to find the video and download it. They
  aren't sent to Azee studio.
- **Downloaded files.** Everything is saved in `Download/Ragnar` on your phone, in folders
  by type (Videos, Music, Pictures, APK, Compressed, Documents, Other).
- **Your download list and settings** (such as "Wi-Fi only"). They are stored inside the app
  and deleted when you uninstall it.
- **Copied links.** When you open Ragnar, it looks at your clipboard for a link and offers to
  paste it. Android shows "Ragnar pasted from your clipboard" when this happens. The link
  isn't sent anywhere unless you tap Paste link; Ragnar keeps only the last link it offered,
  so it doesn't ask twice.
- **Browsing in Ragnar.** Sites you open in Ragnar's browser are loaded straight from your
  phone. Recent sites, cookies and sign-ins stay inside the app; Settings > Clear browsing data
  removes them. Searches go to DuckDuckGo, which doesn't track them.
- **Sign-ins for private videos.** If you sign in to a site in Ragnar's browser, Ragnar uses
  that sign-in to look up and download videos from the same site only (for example your
  own or private Instagram videos). It isn't sent anywhere else.

Ragnar has no Ragnar account, no analytics and no crash reporting.

## Connections the app makes

| To | When | Why |
|----|------|-----|
| The website in the link you share | When you look up or download a link | To get the video or audio you asked for |
| Websites you open in the browser | When you open them | To show the page, like any browser |
| DuckDuckGo (`duckduckgo.com`) | When you search in the Browser tab | To show search results |
| DuckDuckGo icons (`icons.duckduckgo.com`) | When the Browser tab shows your recent sites | To show each site's small icon (only the site name is sent) |
| GitHub (`api.github.com`, `github.com`) | Once a day, and when you tap "Update download engine" or "Check" | To check for and download updates to the download engine |
| GitHub (`api.github.com`, `github.com`) | When the app starts or you come back to it (at most once an hour) | To check whether a newer version of Ragnar is available, and to download it when you tap Update now |
| Adsterra | When an ad is shown | To show ads (see below) |

Like any website, these services receive your phone's IP address and basic request
information when Ragnar connects to them. GitHub's privacy statement:
https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement

## Ads

Ragnar shows ads from **Adsterra** to pay for its development:

- a banner at the bottom of the Browser start page, Paste Link and Downloads (never over a website);
- once a day, after you start a download, an ad page opens in your browser.

Adsterra's ad code runs inside the banner and in your browser. Adsterra and its advertisers may
receive your IP address and device and browser information, and may use cookies, to show and
measure ads. Ragnar doesn't give Adsterra your links, files or download list. Adsterra's
privacy policy: https://adsterra.com/privacy-policy/

## Permissions

- **Internet**: to look up and download links, check for updates and show ads.
- **Notifications**: to show download progress and finished downloads. You can turn them off.
- **Run in the background (foreground service)**: so downloads continue when you leave the app.
- **Storage** (Android 9 and older only): to save files in Download/Ragnar.
- **Install apps**: to install Ragnar's own updates. Android asks you to allow it, and shows its own
  Update screen.

## Children

Ragnar isn't directed at children under 13.

## Your responsibility

Only download content you have the right to download. Respect the terms of the websites you
use and the rights of the people who made the content.

## Changes and contact

If this policy changes, the new version is published here with a new date. Questions: open an
issue at https://github.com/azeemkhannn/ragnar-releases/issues
