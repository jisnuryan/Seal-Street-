# Seal Street

Minimalistic software providing latest articles with sources for YOUR use.

Available for **Windows** and **Android**. Free to download and use.

## Download

Go to the [Releases](../../releases) page and download:

- **Windows:** `SealStreet-Setup-1.X.exe`
- **Android:** `SealStreet-1.X.apk`

### Windows

Requires Windows 10 or 11 with Microsoft Edge WebView2 (installed with Windows 11 and most current Windows 10 systems).

1. Run the installer.
2. Windows SmartScreen may warn that the app is from an unknown publisher, because the installer is not code-signed. Choose **More info → Run anyway** to continue.

### Android

Requires Android 8.0 (API 26) or later. Summaries also need a 64-bit phone with 4 GB of memory or more.

1. Open the APK on your phone.
2. Android will ask you to allow installs from this source. Allow it for the app you opened the file with, then install.

## What it does

- Reads 50 tech sources: news sites, research feeds and company blogs.
- Refreshes once a day (about 07:30). Opening the app also refreshes news that is more than 20 hours old.
- Keeps saved stories readable offline.
- Search across every source; star articles to keep them in favourites.
- Optionally writes a short summary of an article, on your own device.

### New in 1.2

- **Summaries.** Optional. Opening an article writes two or three sentences about it above the text, labelled as written on your device. The words appear as they are written, and a summary you have already seen shows at once. Switch it on in **Tuning**: this downloads a 519 MB language model once ([Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)), after which it works offline. Switching it off deletes the model and every summary.
- Each sentence is checked against the article: one that names a number or a name the article does not contain is left out. A summary can still be wrong, so the article is what counts.
- Writing one takes several seconds, depending on the device.

### New in 1.1

- **Stories.** When several outlets report the same event, the library shows it once ("3 SOURCES — NOVA LAKE-S"), led by the most complete version. Press → (or click the kicker) to see every outlet's version, with the words only that outlet used highlighted, so you can compare how each one framed it.
- **For you.** After five saved stories, each day of the feed leans towards the subjects and outlets you save. Days stay in order and nothing is hidden. "Start over" in Tuning forgets what it learned (your favourites stay).
- **Meaning search.** Optional. Search also finds stories that match by meaning ("chip shortage" finds "semiconductor supply"). Turning it on downloads a 31 MB language model once; turning it off deletes it.
- **Shortcuts.** Space Space search · Ctrl library · T tuning · K favourites · 1–9 a category · → / ← open or close a story · S save · F fullscreen · Esc back.

Each of the three can be switched on or off on its own in **Tuning** (T on Windows; the sliders key on Android).

On Android the same three features are in 1.1 too: tap "N SOURCES" on a story to lay out every outlet's version, and open Tuning from the sliders key on the main screen or in the library header. Meaning search runs on the phone itself.

### 1.1.1

- Both apps: a story you un-star while Favourites is opening no longer reappears.
- Android: the library's top bar now fits narrow phones and large display or text sizes (before, the close key could be pushed off the screen), and a rare crash when search results jumped back to the top is fixed.

## Privacy

The app has no accounts and no tracking. Articles, favourites and everything the app learns from them are stored on your device and never sent anywhere. The only network requests are to the public feeds and article pages of the sources listed in the app, plus, only if you turn on meaning search or summaries, a one-time download of each language model from Hugging Face (huggingface.co). Search queries and article text are never sent anywhere: meaning search and summaries run on your computer or phone.


## Updating

Download the newer version from the Releases page and install it over the old one. Your favourites are kept.

## License

Copyright © jisnuryan. All rights reserved.

Seal Street is free to use. See [LICENSE.txt](LICENSE.txt) for the full terms. Third-party components are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
