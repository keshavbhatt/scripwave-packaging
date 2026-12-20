# Scripwave guide

## Transcribe a file

Drop audio or video files on the window, or click **choose files** (Ctrl+O). Before you do, pick
a model and the language on the start page:

| Model | Good for | Download | Memory it needs |
|---|---|---|---|
| Fast | Quick drafts and clear speech | 148 MB | about 500 MB |
| Balanced | Most recordings | 488 MB | about 1 GB |
| Accurate | Accents, noise, names | 574 MB | about 2 GB |

A model downloads the first time it is used and is checked before use; after that, transcribing
needs no internet connection. Settings, Models shows what is downloaded and removes what you no
longer need.

The language is detected on its own, or pick it from the list of 99. The transcript appears
line by line while it is made, and the newest line stays in view. Scroll back to read and it
stays where you are; **Newest lines**, or Ctrl+End, follows again.

Several files go in a queue and are transcribed one after another. **Stop after this file**
lets the current one finish and holds the rest. Quitting keeps the queue for the next start,
and the file being transcribed carries on from where it stopped.

## Record

**Record** (Ctrl+R) opens the choices before anything starts: the microphone (speak and watch
the bars move), the model and the language. Then **Start recording**. The lines appear a few
seconds after you speak. Space pauses and goes on; Esc stops.

The recording is kept as a WAV file in your Music folder, under "Scripwave recordings", and plays
beside its transcript. Removing a transcript never removes the recording.

**Record a meeting** (Ctrl+Shift+R) takes your microphone and the computer's sound together, so
a call is transcribed with each line marked You or Others. Record can also take the computer's
sound alone, such as a video or a talk. Tell the others the meeting is transcribed: in many
places the law asks for it.

In the snap, the microphone has to be allowed once:

```sh
sudo snap connect scripwave:audio-record
```

## Speakers

Point at a line and click **Who?** to say who said it, for that line or for every line until the
next change. Each speaker gets a colour, and the Speakers list beside the player plays a few
seconds of each voice. Rename a speaker there and every line of theirs follows, in exports too.
Join two speakers who are one person from their menu.

While recording, the row of names under the recording says who speaks now: click a name or press
their number; **Someone new**, or N, adds one.

**Tell speakers apart**, under the language on the start page, marks every line of the next files
and recordings with who said it, each voice in its own colour. It runs on your computer after the
lines are made, and you can read and edit meanwhile. Two small voice models (about 36 MB) download
the first time. A transcript made earlier can be told apart from its Speakers list, saying how
many people spoke if you know.

## Edit

Click a time to play from there; the line being spoken is highlighted, and with **Follow
playback** the list keeps it in view. Select a line and press Enter, or click **Edit**, to change
its text, its start and its end, split it at the cursor, join it with the next line, or delete
it. Edits save on their own, and Undo and Redo cover every change.

Find (Ctrl+F) and Find and replace (Ctrl+H) work across the transcript. **Transcribe again**
makes a new transcript of the same file with another model or language; the first one, with its
edits, is kept.

Drag the line beside the player to make the picture larger, or watch a video full screen with F
or a double click; Esc comes back.

## Export

**Export** (Ctrl+E) writes plain text (with or without times), SRT or VTT subtitles, or LRC. For
subtitles, choose the characters per line, the lines per subtitle and the longest time a
subtitle stays on screen; longer lines are wrapped and longer subtitles split. With speakers,
each line or subtitle can start with the name of who said it.

**Copy text** copies the whole transcript, with or without the time of each line.

## Keys

| Key | What it does |
|---|---|
| Ctrl+O | Open files |
| Ctrl+R | Record from the microphone |
| Ctrl+Shift+R | Record a meeting |
| Ctrl+, | Settings |
| F10 | Main menu |
| F1 | All keyboard shortcuts |
| Ctrl+Q | Quit |
| Space | Play from the selected line; while recording, pause or go on |
| Enter or F2 | Edit the selected line |
| Ctrl+Shift+Delete | Delete the line being edited |
| Ctrl+F, Ctrl+H | Find, find and replace |
| F3, Shift+F3 | Next and previous match |
| Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y | Undo, redo |
| Ctrl+Shift+C | Copy all the text |
| Ctrl+E | Export |
| Ctrl+End | Go to the newest line while lines arrive |
| F | Watch a video full screen |
| Alt+Left | Back to the list |
| Esc | Stop recording |
| 1 to 9, N | While recording: who speaks now, someone new |

## Settings

Settings (Ctrl+,) holds the models, the graphics card and the number of processor threads, the
default language, the subtitle limits, the theme and the size of text and controls. Search finds
any setting, and every change is saved as it is made.

## When something goes wrong

- **No sound from a file:** the file may be damaged or have no audio track; Scripwave says so in
  the queue.
- **Not enough memory for a model:** Scripwave checks before it loads one and offers a smaller
  model.
- **The microphone is not heard:** in the snap, run the `snap connect` line above; then check the
  microphone chosen in Record.
- **A transcript's file was moved:** open the transcript and point it to the file again.

Something else? [Open an issue](https://github.com/keshavbhatt/scripwave-packaging/issues), or
use **Report a problem** in the menu, which gathers what helps to find the cause.
