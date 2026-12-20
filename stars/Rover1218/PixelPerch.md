---
project: PixelPerch
stars: 1663
description: A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.
url: https://github.com/Rover1218/PixelPerch
---

PixelPerch
==========

**A Dynamic Island and a glass dock for Windows 11. One small file, written in Rust.**

### ⬇ Download PixelPerch-Setup.exe

> **PixelPerch 1.3.0 is the most stable version so far**, and the smallest in a while: about 3 MB. If you have an older one, please update.
> 
> **Free here on GitHub, forever.** The Microsoft Store version is changing to a one-time price of **1.99 USD**. It is the same app with the same features and the same updates. The price is for the convenience: Microsoft checks and signs it, so Windows shows no warning, and the Store updates it for you.
> 
> **Updates about once a week.** Open issues and pull requests are looked at every 7 days, and if something needs fixing, a new version follows. The latest release is always the main, stable one.

PixelPerch sits at the top of your screen as a small pill with the time. Point at it and it opens: music, search, clipboard history, notes, reminders, quick settings and more. If you like, it also replaces the taskbar with a glass dock.

-   **Light.** The download is about 3 MB. It usually takes 15 to 40 MB of memory and next to no processor time.
-   **Private.** No account and no tracking. What it keeps stays in one folder on your PC.
-   **Out of the way.** It hides for games and fullscreen videos, and shrinks to a thin line over maximised windows. It can also hide completely until you point at it, which is good for OLED screens.

Contents
--------

Install · The island · The dock · File preview · Updates · Uninstall · What goes online · Your data · Questions · Build it yourself · Contributing · Licence

Install
-------

You need Windows 11. There are two ways. Pick one, not both: only one copy runs at a time, and each has its own settings.

### From the Microsoft Store (changing to 1.99 USD)

Open PixelPerch in the Microsoft Store and click **Get** or **Install**. Windows shows no warning, and the Store keeps it up to date.

### With the setup file (free)

1.  Download PixelPerch-Setup.exe and open it.
2.  Windows may say "Windows protected your PC", because the file isn't signed with a paid certificate. Click **More info**, then **Run anyway**.
3.  Choose a folder if you want another one, and click **Install**.
4.  Windows asks for permission once. Say **Yes** if you want notifications in the island. With **No**, everything else still works, and you can allow it later in the Notifications tab.

That's all. PixelPerch starts right away, and again each time you sign in. You can switch that off in Settings.

**What is that one permission for?**

Windows lets an app read notifications only if the app belongs to a _package_, and takes a package only if it trusts the certificate that signed it. PixelPerch carries a tiny package with its own certificate. Adding the certificate to this PC's "Trusted People" needs an administrator's Yes. The key behind the certificate signed this one package and was then destroyed, so nothing else can be signed with it. Uninstalling takes both away again.

On PCs with **Smart App Control** switched on, Windows may block the setup altogether, as it does with most small unsigned apps.

### Portable, without installing

Download PixelPerch-portable-x64.zip, unzip it anywhere and open `pixelperch.exe` inside. It is the same app: its settings stay in a `data` folder beside it, and updates replace it where it is.

The island
----------

Point at the pill to open it. Right-click PixelPerch's icon near the clock for Settings. Every tab can be switched on or off there. PixelPerch speaks 13 languages: English, Deutsch, Español, Français, हिन्दी, 日本語, 한국어, Português (Brasil), Русский, Türkçe, Tiếng Việt, 简体中文 and עברית. It follows Windows, or pick one in **Settings, General**.

**Music**: whatever plays on your PC, with a seek bar, volume and, if you like, synced lyrics. The closed island can show the time beside the music.  

**Search** (Alt+Space): apps, settings and files. Paste a path, and Enter opens that file or folder. With nothing typed, the last 10 things you opened.  

**AI**: ChatGPT, Claude, Gemini and others, one click away in your browser.  

**Calendar**: the month, and reminders. Write "call mum 6pm", and the island tells you then.  

**Notes**: write something down. It is saved by itself.  

**File shelf**: drop files on the island, go to another folder or app, and drag them out again.  

**Widgets**: weather, your drives and a timer.  

**Wallpapers**: sections such as Calm, Nature and Space, cut to your screen. "Daily" brings a new one every day.  

**Tools**: screenshots, and files into other formats.  

**Task Manager**: what your PC is doing, and an ✕ to end an app.  

**Screen time**: how long you used each app, today and in the last 7 days.  

**Clipboard**: what you copied, to paste, pin, search or drag out.  

**Notifications**: the same ones as in Windows' notification centre. A small count on the closed island says how many are new; click one to open its app, or swipe it aside.  

**Quick Controls**: volume, brightness, Wi-Fi, Bluetooth, night light and more.  

**Todo**: tasks to tick off. Write "pay rent friday" and it gets that day; overdue ones turn red, and done ones fold away under "3 done".

**Popups**: volume, brightness, microphone, Caps Lock, Bluetooth devices, reminders and new notifications show in the island for a moment. A Wi-Fi network joined or left, and a Bluetooth device going away, can too: both are off at first, in **Settings, Popups**.

**Colours**: in **Settings, Appearance** there are several sets. "Wallpaper" takes its colour from your desktop picture and changes with it. **Windows accent colour** uses the one you picked in Windows, and **Opacity** sets how much of what is behind shows through the island and the dock.

**When nothing is playing**, the closed island can show a clock, a thin line, an empty pill, or nothing at all until you point at it (**Hidden**, good for OLED screens). That is in **Settings** too.

**Drives** in Widgets open in File Explorer with a click.

_The pictures are drawn by the app itself with made-up content._

### Keys

Key

What it does

Alt+Space

Search. Enter opens, Ctrl+Enter shows the file's folder, Esc closes

Ctrl+Print Screen

Screenshot: drag over an area or click a window; Enter takes the whole screen, Esc nothing

Space on a file in Explorer

Preview

Win+1 to Win+9

The dock's apps, while the dock is on

Search and screenshots can have other keys, or none, in Settings. Alt+Space normally opens a window's menu; that comes back when you pick another key.

### Reminders

Type what and when into the box in the Calendar tab, and press Enter. While you type, the line above says what was understood.

You write

You are told

call mum 6pm

today at 18:00, or on the day you picked in the calendar

dentist tomorrow 9:30

tomorrow at 9:30

report friday 10am

next Friday at 10:00

tea in 5 min

five minutes from now

Days with a reminder have a dot. If the island is hidden at that time, for example behind a game, you hear the sound and see the reminder afterwards. If the PC was off, you see it at the next start.

### Your calendars

The Calendar tab can show the events of Google Calendar, Outlook or Todoist too, each calendar with a colour of its own. In **Settings, Calendar**, pick where your calendar is, follow the three steps to copy its secret link, and press **Paste link**: PixelPerch checks it at once and says how many events it found. There is no sign-in, and PixelPerch only reads the calendar, every half hour. Ten minutes before an event, the island says so; that can be switched off on the same page.

### The file shelf

Hold the files over the pill until it opens, and drop them on "Keep on the shelf". They stay where they are; the shelf only remembers them. The switch at the top says what dragging out does:

-   **Copy**: like copy and paste. The original stays, and the file stays on the shelf for the next place.
-   **Move**: like cut and paste. The file goes to the new folder and leaves the shelf.

### Convert files

Open the Tools tab and choose files, or drag files onto the island and drop them on "Convert". The new file goes next to the original, which is never changed or overwritten.

From

Into

Pictures

PNG, JPG, TIFF, BMP, or one PDF of several

Sound

MP3, M4A, WAV, FLAC

Video

MP4, a smaller MP4, or just the sound

PDF

Word, text, a picture of each page

Word, RTF, ODT, text

PDF, Word, text, RTF, pictures

Excel, ODS, CSV

PDF, Excel, CSV (a file for each sheet)

PowerPoint, ODP

PDF, PowerPoint, pictures

Documents need Microsoft Office or LibreOffice (free) on the PC. Pictures, sound, video and PDF pages need nothing. Everything happens on your PC. Files with a password, and videos Windows can't play, can't be converted.

### Quick Controls

A click on a tile switches it. The **›** opens a page inside the island: Wi-Fi networks, Bluetooth devices, accessibility, projecting and casting. Scroll over the tiles for the second page. What your PC doesn't have, such as Wi-Fi on a desktop with a cable, is grey and comes last.

The dock
--------

Off at first. Switch it on in **Settings, Taskbar**, and it takes the place of Windows' taskbar:

-   your pinned apps, running apps, and live previews of their windows
-   tray icons (on the main screen or on every one), battery, microphone, and a clock if you want one
-   unread notifications counted on the apps
-   at the bottom, top, left or right, on one screen or all
-   hanging from the edge like the island, or floating
-   hidden while a window is maximised, always, or never

With **Tray icons** set to **Main screen**, only the date and time follow the apps on other docks. Choose **Every screen** for all system controls.

Drag apps to reorder them. Drop a file on an app to open it there. Right-click the Start button for Windows' quick links menu (as Win+X), and an app for its Jump List (recent items and tasks), plus **End task** when it is on in Windows' settings. To get Windows' own taskbar back, right-click the dock or PixelPerch's tray icon. Right-clicking the dock also gives Windows' Task Manager, Settings, Pause notch, Restart and Quit, so the tray icon can be switched off in **Settings, General** while the dock is on; with the dock off the icon stays, since it is then the way to Settings and Quit. If PixelPerch ever stops unexpectedly, Windows' taskbar comes back by itself.

File preview
------------

Select a file in Explorer or on the desktop and press **Space**. The arrow keys go on to the next file; Space or Esc closes it. Pictures and text always work; other files, such as PDF and Office ones, work when Windows has a preview for them. A folder lists what it holds: click an item to look at it, double-click to open it.

Updates
-------

A new version comes about once a week, when there is something to fix or add. It is the same for both; the Store's can be a few days later, because Microsoft checks each one first.

**From the Microsoft Store:** the Store updates it.

**With the setup file:** PixelPerch looks for a new version here on GitHub every ten minutes. When there is one, an **Update** button shows in the island. One click puts it in place, and your settings stay. Nothing is installed without that click, and only updates signed with this project's own key are accepted.

To look right now: **Settings, Data & about**. To switch it off: **Settings, General**.

Uninstall
---------

**Windows Settings, Apps, Installed apps, PixelPerch, Uninstall.** You can keep your settings and history, or delete them too. The copy from the Store always takes them with it, screenshots too, so copy the ones you want to keep first.

What goes online
----------------

Only this. There is no account and no tracking, and nothing about you or your files is sent.

Service

When

What it gets

GitHub

only with the setup file's copy: every ten minutes, with "Look for updates" on

a request for the newest version

Open-Meteo

in the Widgets tab, once you typed a place

that place

Wallhaven, Picsum, Bing

in the Wallpapers tab, and once a day with "Daily" on

the section you look at

LRCLIB

while music plays, with "Synced lyrics" on (off at first)

the song's title and artist

Your calendar's service (Google Calendar, Outlook, Todoist)

every half hour, once you pasted its link in Settings, Calendar

a request for that calendar, by its link

Google

only when you pick "Search the web for …"

the words you typed

As with any website, these services see your internet address. The whole privacy page is short, too.

Your data
---------

Everything is in the `data` folder next to `pixelperch.exe`. Unless you chose another folder, that is `%LOCALAPPDATA%\Programs\PixelPerch\data`. The copy from the Store has a folder of its own, which **Settings, Data & about** opens.

What

Where

Settings

`config.toml`

Clipboard history (at most 200 items; pictures at most 200 MB)

`clipboard\`

Screenshots, until you delete them

`screenshots\`

Wallpapers you picked, and a copy of your own one

`wallpapers\`

The last things opened from Search

`search.json`

Notes

`notes.json`

Reminders, until a week after their time

`reminders.json`

The links of the calendars you follow, always encrypted (their events are not kept)

`calendars.json`

Where the files on the shelf are, not the files themselves

`shelf.json`

How long each app was in front and in the background, for at most 14 days

`screentime.json`

Copies from password managers are encrypted, so only your Windows account can read them. You can also leave them out, in Settings. The copy from the Store leaves them out at first, and encrypts everything in this table except settings and pictures.

**Screen time** never leaves your PC. It counts only names of apps and minutes, not what you do in them. "Background" is how long an app ran behind another one, also in the tray, while you were at the PC; it counts for apps you have opened in the last days, and isn't part of the total. To stop it, switch the tab off in **Settings, Tabs**; the bin in the tab deletes what was counted.

Questions
---------

**I see every notification twice.** Windows still shows its own banner. Turn off "Show notification banners" in Windows Settings, System, Notifications.

**A song doesn't show up.** The app that plays it must appear in Windows' own media controls. Browsers, Spotify and most players do.

**Something is wrong.** Open an issue and say what you did, what happened, and your Windows version.

Build it yourself
-----------------

You need Rust with the Visual Studio C++ build tools.

git clone https://github.com/Rover1218/PixelPerch
cd PixelPerch
cargo test
cargo build \--release

`target\release\pixelperch.exe` is the app. Renamed to `PixelPerch-Setup.exe` it is the setup. How the code is put together and how releases are made is in CLAUDE.md, for people as well as for coding agents.

Contributing
------------

Want to help? Thank you! Here is how it works:

1.  Pick an open issue, or open one first if yours isn't there.
2.  Open a pull request that names it (`Fixes #123`). It gets checked, tested and merged if all is well.
3.  **Keep it small: one fix or one feature per pull request**, not 10 or 15 issues together. Small ones are checked and merged much sooner.
4.  Fill in the pull request template and follow CONTRIBUTING.md.

Licence
-------

MIT. The logos in `res/brands` belong to their owners and are only used to point to their services; see res/brands/LICENSE.txt. PixelPerch has nothing to do with Microsoft, Apple or any of the services it links to.
