# Voice Chapter Art

**An Android audiobook player that shows each chapter's artwork while you listen.**

Some audiobooks come with illustrations in a separate PDF or folder, so you only see them before or after listening. This project puts the pictures inside the M4B file and changes the cover at the right moment.

It has two parts:

- **The app**: a modified version of [Voice](https://github.com/PaulWoitaschek/Voice), the open source audiobook player by Paul Woitaschek.
- **`m4b_pictures.py`**: a small script that adds pictures to an M4B audiobook.

## Features

- The cover changes at each picture's time, including in the middle of a chapter
- Whole pictures are shown, without cropping
- Tap a picture to open it full screen, then pinch or double-tap to zoom
- Lock screen and notification artwork changes with each chapter
- Voice's own features are still there, such as playback speed, sleep timer, bookmarks and skip silence
- Installs next to the original Voice app instead of replacing it

## Get the app

Requires Android 9 or newer.

1. Sign in to GitHub and open the **Actions** tab.
2. Open the latest successful run of **Build Voice Chapter Art**.
3. Under **Artifacts**, download `voice-chapter-art-apk` and unzip it.
4. Copy the `.apk` to your phone and open it to install.

GitHub deletes old downloads after a while. If there isn't one, fork this repository and run the workflow from your fork's **Actions** tab.

> **Updating:** each build is signed with a new key, so you have to uninstall the old version first. That erases your listening positions and bookmarks in this app, but not your audiobook files.

## Add pictures to an audiobook

You need Python 3 and an M4B file without DRM. The audio is copied without re-encoding, and your original file isn't changed.

**1. Get the pictures ready.** Put JPG or PNG files in a folder named `pictures`. If the artwork is in a PDF, this saves each page as a JPG:

```
pip install pymupdf
python m4b_pictures.py extract art.pdf pictures
```

**2. List the chapters.**

```
python m4b_pictures.py list book.m4b pictures.csv
```

**3. Fill in `pictures.csv`** with a plain text editor. Spreadsheet apps can change the times when they save.

```
time,chapter,picture
0:00:00.000,Prologue,
0:21:14.000,Chapter 1,harbor.jpg
0:35:40.000,,"storm, at night.jpg"
0:48:02.000,Chapter 2,cover
```

- A picture stays until the next one.
- `cover` goes back to the book's cover.
- An extra row with your own time changes the picture mid-chapter.
- Changing a name in the `chapter` column renames that chapter.
- Names with commas need straight double quotes around them.

**4. Build the new audiobook.**

```
python m4b_pictures.py build book.m4b pictures.csv book-art.m4b
```

To see the chapter names stored in a file, run `python m4b_pictures.py check book.m4b`.

## How it works

The pictures are stored as a chapter picture track, a long-standing part of the QuickTime/MP4 format that few Android players support. Other players should still play the audio, but may only show the normal cover.

This repository holds a patch instead of a full copy of Voice. The workflow downloads a fixed version of Voice, applies `voice-chapter-images.patch` and builds the app.

## Limits

- Lock screen artwork changes only when a chapter starts, not mid-chapter.
- Pictures over 20 MB are skipped. Around 2000 pixels on the long side works well.

## Credits and license

Voice is made by [Paul Woitaschek](https://github.com/PaulWoitaschek/Voice) and its contributors, and is licensed under the GNU GPLv3. This project is distributed under the same license.

This is an unofficial version and isn't affiliated with or supported by the Voice project. Please report problems with it here, not to Voice.

No audiobooks or artwork are included. Only use files you have the right to use, and please don't upload them here.
