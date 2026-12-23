# ViD

A small desktop app to download YouTube videos or just their audio. It was my first project, so it is simple and a bit rough around the edges.

## Features

- Download a video in the best resolution available (from 1080p down to 144p)
- Download only the audio as an `.mp3` file
- Choose the download folder (it is remembered the next time you open the app)

## Requirements

- Python 3.8 or newer, with Tkinter (it comes with the standard Python installer)
- [FFmpeg](https://ffmpeg.org/download.html), installed and available in your `PATH`
- The packages in `requirements.txt`

## Installation

```bash
git clone https://github.com/<your-user>/<your-repo>.git
cd <your-repo>
python vid.py
```

## Usage

1. Click **Select directory** and pick where the files will be saved.
2. Paste the video link in the text box.
3. Click **Download video** or **Download audio**.

Progress and errors are printed in the console. Videos are saved with a random number as their name.

## Optional

If you add an `img` folder with `icon.ico` and `logo.png`, the app will use them as its icon and logo. Without them it works the same.

## Known issues

- `pytube` is no longer actively maintained and YouTube changes often, so downloads may fail. If that happens, try updating it (`pip install --upgrade pytube`) or switch to a fork such as `pytubefix`.
- The window can freeze while a download is running.

## Disclaimer

Only download content you have the right to download. Respect YouTube's Terms of Service and copyright law.
