# AquaPlay IPTV for Samsung TVs

A lightweight IPTV player for Samsung Smart TVs (Tizen). **Free, with everything included.**

![Live TV with the guide beside it](screenshots/01-live-tv-and-guide.jpg)

**[Download the latest version](https://github.com/AquaPlayIPTV/aquaplay-samsung/releases/latest)** · [Install guide](https://aquaplayiptv.github.io/samsung.html) · [Support AquaPlay on Ko-fi](https://ko-fi.com/devdolev)

This repository holds the releases of the Samsung app, ready to install with [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung). 

## What it does

**Setup and playlists**
- M3U playlists, Xtream Codes accounts and MAG (Stalker) portals, several at once
- Setup from your phone: scan a code on the TV and type the details on your phone. The playlist is encrypted on the phone and only your TV can read it.
- An Xtream account can have a guide (EPG) address of its own, from the TV or from the phone
- Reload a playlist on its own, or together with its guide; a catch-up type for each playlist
- Linked devices: link your TVs and boxes with a code, and they share playlists, favourites and Continue watching; a new TV can be set up like another one
- The date your playlist expires, with reminders, and a User-Agent for each playlist
- Send playlists and settings to another TV, and back up to your phone or a file, or send a backup from your phone to the TV

**Live TV and the guide**
- Groups, favourites, recently watched and a catch-up group; pin, hide, lock and sort groups, and make your own (hold OK)
- All favourites: one list with the favourites of every playlist
- Backup channels for one that fails, or on to the next channel by itself
- Sort favourites and give them their own numbers, number each group from 1, put a group in the main menu, and hide country codes in names
- Categories in the TV Catalogue (films, sport, news and more) and programme pictures, where your guide has them
- Hide channels with no guide, and press Left or Right on the list to change group (settings)
- Two layouts: the schedule beside the channel list, or a guide grid
- A full programme guide: now and next on every channel, and a TV Catalogue over several days
- A programme's episode number and title next to its title, where your provider's guide gives them
- Programme reminders, and search across channels and programmes
- Catch-up where your provider has it: replay programmes, start one over, and rewind live TV; the past days earlier guide reads brought are kept; when a programme ends, keep watching or go back
- Record to a USB stick in the TV (2019 sets and later), while AquaPlay is open, with a full-screen Recordings page where you carry on where you stopped
- Save a catch-up programme to the USB stick
- CH+ and CH- can page the channel list a page at a time, either way round
- Stream quality for each channel, and a channel's guide chosen by hand
- Your own channel numbers and remote buttons, and a number pad on the screen for remotes without digit keys

**Movies and series**
- Movies & Series on a screen of their own: sort, hide what you have watched, and jump by letter
- Continue watching and Recently watched, which you can clear, Recently added, episodes marked as watched, and Skip intro and Up next
- Sorted as your provider sends it, newest added, A to Z, year or rating, with a Default sort of your own, and quick even in a huge library
- A page for each film, with its story, cast and director, and series in the same look with their cast and director and a row of episodes
- Films and series from addons you add, with the address sent from your phone
- New since last time and a New badge, a menu for each category (hide or lock it), the right film when the details are wrong, and descriptions translated with your own Google Gemini key
- Trailers play inside AquaPlay
- OK over a film or an episode shows the info bar first, with Pause ready; OK again pauses
- Mark what you watch on your Simkl account

**Playback**
- Hold OK while watching for a menu with everything
- Subtitles in a panel beside the picture: found online (OpenSubtitles), in your language, with sync, size and colour
- Audio and subtitle tracks remembered for each channel, film or series, picture size; the remote's Subtitle and Audio buttons step through them
- DVB subtitles on TVHeadend channels
- A channel, film or episode that drops reconnects by itself, films and episodes from where they stopped
- A choice of HLS player for live channels that keep stopping
- A delay warning, a sleep timer and a clock in the corner

**Yours**
- Profiles, each with their own favourites and history
- Aqua, OLED and Custom themes with 24 accent colours, four text sizes up to Extra large
- 25 languages: English, Spanish, French, German, Portuguese, Italian, Polish, Russian, Hindi, Japanese, Korean, Hebrew, Arabic, Chinese, Turkish, Finnish, Vietnamese, Dutch, Romanian, Greek, Ukrainian, Swedish, Czech, Persian and Indonesian
- Settings with a search, a parental PIN and channel locks
- No advertisements, no tracking, no account

AquaPlay is a player only and comes with no channels or content: you need a playlist from your own provider.

| | |
|---|---|
| ![Your movies and series](screenshots/02-movies-and-series.jpg) | ![Add your playlist from your phone](screenshots/03-add-from-phone.jpg) |
| ![The full TV guide](screenshots/04-tv-guide.jpg) | ![Start over and rewind live TV](screenshots/05-start-over-and-rewind.jpg) |
| ![Continue where you stopped](screenshots/06-continue-watching.jpg) | ![Subtitles your way](screenshots/07-subtitle-style.jpg) |
| ![Make it yours: themes, accent colours, text size and layouts](screenshots/08-make-it-yours.jpg) | |

The pictures show made-up channels and films: AquaPlay plays what is in your own playlist.

## Install

You need a Samsung Smart TV from 2017 or later (Tizen 3.0 or newer) and a computer (Windows, macOS or Linux) on the same network.

1. **Turn on Developer Mode on the TV.** Open *Apps*, then press **1 2 3 4 5** on the remote (or on the on-screen number pad). Switch *Developer mode* on, type your computer's IP address, choose OK, and restart the TV: hold the power button until it switches off and on again.
2. **Get [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung)** on your computer and open it. It finds your TV.
3. **Download AquaPlay**: the `.wgt` file from the [latest release](https://github.com/AquaPlayIPTV/aquaplay-samsung/releases/latest).
4. **Install it**: in Apps2Samsung, choose your TV, choose to install your own package, and pick the AquaPlay file. The first time, Apps2Samsung may ask you to sign in to a Samsung account, to make the certificate your TV needs.
5. **Open AquaPlay** from the TV's Apps and add your playlist, from the remote or from your phone.

The `.wgt` is unsigned on purpose: Apps2Samsung signs it for your TV as it installs it.

## Updating

Download the new `.wgt` and install it the same way, from the same computer. It replaces the old one and keeps your playlists and settings. From version 1.0.54, AquaPlay updates itself. From 1.0.56 it asks GitHub for this repository's latest release each time it opens, downloads a newer one by itself, checks it, and opens in it the next time you start AquaPlay (Settings → Advanced → New versions: update automatically, only say so, or off). Versions 1.0.40 to 1.0.53 only tell you when a new version is out.

A copy installed from a different computer was signed with a different certificate, and the TV will not install over it. Back up to your phone first (AquaPlay's Settings), then delete AquaPlay on the TV (Apps, then the settings gear) and install again.

## Support AquaPlay

AquaPlay is free on Samsung TVs. If you enjoy it, you can say thank you with a donation on **[Ko-fi](https://ko-fi.com/devdolev)**. It is in the app too: Settings, then *Support AquaPlay*.

Join the **[Discord](https://discord.gg/5A5mDrwK8w)** · Follow **[@AquaPlayIPTV](https://x.com/AquaPlayIPTV)**

## Also on Android TV

AquaPlay is on [Google Play](https://play.google.com/store/apps/details?id=com.aquaplay.tv) for Android TV and Google TV, with multi-view as well (some features are Premium there).

## Questions, problems and ideas

Ask on our **[Discord](https://discord.gg/5A5mDrwK8w)**, report a bug with an [issue](https://github.com/AquaPlayIPTV/aquaplay-samsung/issues), or write to devdolev@gmail.com. The [privacy policy](https://aquaplayiptv.github.io/privacy.html) says what AquaPlay keeps and sends.

## Licence

Free to use and to share unmodified: see [LICENSE](LICENSE). AquaPlay is not made or endorsed by Samsung; Samsung and Tizen are trademarks of Samsung Electronics.
