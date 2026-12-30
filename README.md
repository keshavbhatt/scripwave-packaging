<p align="center"><img src="screenshots/banner.png" alt="Scripwave, audio and video to text, offline"></p>

# Scripwave: offline transcription and subtitles for Linux

Scripwave transcribes audio and video to text and subtitles on your own computer. Open an
interview, a meeting, a lecture, a podcast or a voice note, and the transcript appears line by
line, each line with its time. Edit it beside the recording, mark who said what, and export
plain text or SRT, VTT and LRC subtitles. Nothing is uploaded: speech to text runs on your
computer, in 99 languages.

<p align="center">
  <a href="https://snapcraft.io/scripwave"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://github.com/keshavbhatt/scripwave-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
</p>

<!-- screenshots:lead:begin -->
![Transcribe audio and video to text](screenshots/store/01-transcript.png)

<p align="center">A meeting transcribed on the computer: every line with its time and its speaker, the video playing beside it.</p>
<!-- screenshots:lead:end -->

## Install on Linux

On any Linux distribution with [snap](https://snapcraft.io/docs/installing-snapd):

```sh
sudo snap install scripwave
```

To try the newest build before it is released:

```sh
sudo snap install scripwave --edge     # or, when already installed:
sudo snap refresh scripwave --edge
```

Start it from the applications menu, or run `scripwave`. Updates arrive by themselves.

To record from the microphone, allow it once (the app tells you when it is needed):

```sh
sudo snap connect scripwave:audio-record
```

### AppImage

For a distribution without snap, download `scripwave-<version>-x86_64.AppImage` from the
[latest release](https://github.com/keshavbhatt/scripwave-packaging/releases/latest), then:

```sh
chmod +x scripwave-*-x86_64.AppImage
./scripwave-*-x86_64.AppImage
```

It needs nothing installed and runs on distributions from 2022 on (x86_64). It does not update
itself: download the file of a new release when one appears. Your transcripts and settings stay.

## Features

- **Transcribe audio and video:** MP3, WAV, M4A, FLAC, OGG, OPUS, MP4, MKV, WebM, MOV and more,
  in 99 languages, detected on their own or picked by hand.
- **Three models** named by what they are for: Fast, Balanced and Accurate. Each downloads once,
  the first time it is used, and is checked before use.
- **Graphics card or processor:** it uses the graphics card when one helps.
- **Record** from the microphone, with the lines appearing a few seconds after you speak; record a
  meeting (your microphone and the computer's sound, marked You and Others), or the computer's
  sound alone.
- **Speakers:** mark who speaks by hand, or let Scripwave tell the voices apart, on your computer.
- **Edit beside the recording:** the line being spoken is highlighted; edit the text and the
  times, split, join and delete lines, find and replace, undo and redo. Edits save on their own.
- **Export** plain text, SRT, VTT or LRC, with subtitle lines kept short enough to read, or copy
  all the text in one click.
- **A queue** for many files, transcribed one after another.
- **Light and dark**, larger text and controls, and a key for every main action.

## Screenshots

<!-- screenshots:begin -->
| | |
|---|---|
| ![Correct it in place](screenshots/store/02-edit.png)<br>Edit a line's text and its start and end, split or join lines, and find and replace across the transcript, with undo. | ![Subtitles in SRT, VTT and LRC](screenshots/store/03-subtitles.png)<br>Export subtitles as SRT or VTT, LRC or plain text, with the characters per line and the longest subtitle set to suit. |
| ![Watch with the subtitles](screenshots/store/04-video.png)<br>Videos play with the line being spoken shown as a subtitle, in the window or full screen. | ![A whole folder in one go](screenshots/store/05-queue.png)<br>Several files go in a queue and are transcribed one after another, with the time left for the one under way. |
| ![Offline, on your computer](screenshots/store/06-home.png)<br>Pick Fast, Balanced or Accurate and the language, or let it be detected. Every transcript is kept on the start page. | |
<!-- screenshots:end -->

## Help

- [Guide](GUIDE.md): models, recording, speakers, editing, export and every key.
- [Changes](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/scripwave-packaging/issues).

## Licence

See [LICENSE](LICENSE). This repository holds the guide, the screenshots and the issue
tracker; the application's source is not published here.
