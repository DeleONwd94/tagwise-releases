# Tagwise: strengths, weaknesses and what comes next

An honest look at Tagwise 1.2.0.9 (December 2026), with figures from real use and from a side-by-side test with MusicBrainz Picard. It is here to help you decide whether Tagwise is for you.

## In one paragraph

Tagwise **identifies, fixes and organizes** a whole music collection with little work from you, and **never deletes a song on its own**. It is very accurate when the songs exist in the online sources. It is also still new: the desktop app only runs on Windows, the installer is not digitally signed, and rare music depends on what the online sources have.

## Strengths

### 1. Often right, rarely wrong
- **Real use, 13 days, 27,000 songs on a NAS:** only **0.18%** of the suggestions needed manual correction, and **99.7%** had confidence 90 or more ([efficiency report](EFFICIENCY-REPORT.md)).
- **Blind test** (100 songs with no tags, and numbered file names), Tagwise 1.2.0 against Picard 3.0.6:

  | | Tagwise 1.2.0 | Picard 3.0.6 |
  |---|---|---|
  | Correctly identified | 91 | 91 |
  | Wrongly identified | 0 | 0 |
  | Album same as the original | **77** | 52 |
  | Not identified, left aside | 9 | 9 |
  | Time | 3 min 40 s | **2 min 49 s** |

  The 9 songs neither one recognized are the same (8 Brazilian songs and one missing from AcoustID).
- **Normal test** (songs with tags): 100 of 100 correct in 2 min 36 s.

### 2. Safe by default
- **It never deletes or overwrites a song on its own.** If the destination exists, it refuses or saves with "(2)".
- **Undo works:** 995 of 995 operations reverted in real use.
- **When in doubt, it leaves the song alone:** what was not confirmed goes to review, not to the library with the wrong name.
- In **Copy** mode, the original files stay intact.

### 3. More than tag fixes
- **Sound check:** compares the audio with the official 30-second preview and warns you when the name matches but the sound does not.
- **Quality:** flags low bitrate, FLAC converted from MP3, fake high resolution and corrupted files.
- **Albums:** shows the missing tracks of each album.
- **Covers and lyrics:** covers were larger than Picard's in the test (median of 1000 px against 500 px), and lyrics are synced when available. Picard needs a plugin for lyrics.
- **Swaps in the better version** (automatic organizing): when a real FLAC arrives for a song you have as MP3, it takes its place and the old file is kept aside.

### 4. Easy to use
- You choose one folder and Tagwise creates and configures the rest. Then there are three steps: **Analyze → Review → Organize**.
- Interface in English, Spanish and Portuguese.
- Works without any sign-up (Deezer, iTunes and MusicBrainz). Discogs, Last.fm and AcoustID are optional.
- Works with network folders (NAS) and slows down when the computer is busy.

### 5. Private and open
- Open source under GPL-3.0: [github.com/DeleONwd94/tagwise](https://github.com/DeleONwd94/tagwise).
- No telemetry. Your music never leaves your computer. Only artist, title, album and, if you want, the audio fingerprint are sent to the sources.

## Weaknesses

- **The desktop app is Windows only.** On macOS and Linux, you need server mode (Docker), in the browser. Picard runs on all three.
- **The installer is not digitally signed.** Windows shows a warning the first time.
- **No plugins or scripts**, unlike Picard.
- **Automatic organizing is only in server mode.** Watching a folder requires the Docker version, whose public image is recent.
- **It depends on online sources.** Regional, independent or little-known music may be missing from Deezer, MusicBrainz and AcoustID. Those songs are left for you to review.
- **Slower than Picard in the blind test** (3 min 40 s against 2 min 49 s for 100 songs).
- **Different spellings of the same artist** ("Black Eyed Peas" and "The Black Eyed Peas") can still become two folders.
- **Lyrics and albums are incomplete:** in real use, it found lyrics for 72% of the songs searched and identified 68.5% of the albums.
- **Sources change their rules:** Last.fm now requires a Pro subscription and MusicBrainz limits requests. Tagwise turns off a source that refuses the key, tells you and continues, but coverage drops.

## What could improve

1. A desktop app for macOS and Linux.
2. A digitally signed installer.
3. Joining different spellings of the same artist.
4. More sources for lyrics and for regional or deluxe albums.
5. A warning when a download app fetches a song that is already in the library.

## Who it is for

| Good for | Maybe not for |
|---|---|
| People with a large, messy collection who want to fix it all at once | People on macOS or Linux who do not want to use Docker |
| People who want covers, lyrics and quality alerts along with the tags | People who want fine control with scripts and plugins (Picard is better at that) |
| People who often download music and want an organized inbox | People whose collection is almost all rare or independent music |
| People afraid of losing files | |

## Conclusion

For a typical collection, with music that exists in stores and streaming services, Tagwise fixes, checks and organizes everything in one place. In the blind test it matched Picard in correct songs, got more albums right and made no wrong identification. Its weaknesses are mostly about reach (Windows-only app, no plugins, unsigned installer).

**How it was measured:** real use, with figures from the app's local database (no telemetry); a comparison of 100 songs (15 in Portuguese and 85 in English) run in both apps with the same AcoustID service, on 15 December 2026. The author of Tagwise ran the tests. No personal data was included.

<sub>MusicBrainz Picard, Deezer, iTunes, MusicBrainz, Discogs, Last.fm, AcoustID, LRCLIB and Aurral belong to their respective owners. Tagwise is not affiliated with these services.</sub>
