# Tagwise: efficiency in real use

Figures from 13 days of use on a real library (24 November to 6 December 2026), taken from the app's local database and `tagwise.log`. Tagwise sends no telemetry, so everything here came from the user's own machine. The period covers several versions, up to **1.1.9**.

## Summary

| Step | Result | Efficiency |
|---|---|---|
| Reading files and tags | 41,953 reads, 5 errors | **99.99%** |
| Audio fingerprints | 26,134 of 27,175 files | **96.2%** of the library |
| Online identification | 2,739 of 2,847 searches | **96.2%** found |
| Confidence of suggestions | 27,095 suggestions with confidence ≥ 90 | **99.7%** |
| Manual corrections needed | 49 of 27,175 suggestions | **0.18%** |
| Organizing files | 58,295 operations completed | **99.06%** without failure |
| Merging two libraries (HDD → SSD) | 6,812 songs moved, 5 wrongly set aside as duplicates | **99.92%** |
| Undo | 995 of 995 operations | **100%** |
| Tasks completed | 115 of 118 (not counting 3 cancelled by the user) | **97.5%** |
| Albums identified | 781 of 1,140 | **68.5%** |
| Lyrics found | 3,980 of 5,528 | **72.0%** |

The app never deleted or overwrote a song. When the destination already existed, it refused the operation. The only relevant classification error came from version 1.1.8, which set aside 5 songs as duplicates when they were not (section 10). They stayed intact in the duplicates folder. This was fixed in 1.1.9.

## The library

- **27,175 files**, 757 GB, about 1,732 hours of music.
- **76.0% lossless**: 20,587 FLAC, 3,527 MP3, 2,991 M4A, 70 APE/WavPack/OGG.
- The files were on a NAS and accessed over the network (SMB, 1 Gbps), not on a local disk. This affects the speeds and explains some of the errors.
- **121 tasks** in the period: reading, fingerprints, identification, albums, covers, lyrics, quality, organizing and undo.

## Step by step

### 1. Reading files and tags
- 20 tasks, **41,953 files read**, 5 errors: **99.99%**.
- In the end, only 2 files still had a read error in the database: one truncated (0 bytes) and one that disappeared from the disk during the read.
- Average speed of **~1,940 files per minute** over the network.

### 2. Fingerprints and sound check
- **96.2% of the library** got an audio fingerprint (26,134 files).
- In completed tasks: 19,255 files processed and 387 errors, or **98.0%**.
- **All 387 errors were lost connections to the NAS** (`WinError 53`, network path not found). Apart from the network, no error came from the app.
- Average speed of **~170 files per minute**, decoding the audio over the network.

### 3. Online identification
This step only searches files flagged with a problem. Files with correct tags are not looked up online.

| Result | Files | % |
|---|---|---|
| Found | 2,739 | **96.2%** |
| Unsure (goes to review) | 24 | 0.8% |
| Not found | 5 | 0.2% |
| Failed (the service did not answer) | 79 | 2.8% |

- All 79 failures were external services that did not answer in time (Last.fm and MusicBrainz). The app did not freeze in any of them.
- **Where songs were found:** Deezer 91.2%, iTunes 3.3%, Discogs 2.7%, MusicBrainz 2.6%, Last.fm 0.1%.
- **Extra confirmations:** 3,401 files confirmed by sound on AcoustID, 2,584 confirmed against the audio preview and 205 confirmed by 3 or 4 different sources.
- Average speed of **~53 files per minute**, including the waits needed to respect API limits.

### 4. Quality of the suggestions
- **99.2%** of the suggestions had confidence 100, and **99.7%** had confidence 90 or more.
- Only **31 suggestions (0.1%)** were below 70. These are highlighted for review.
- The user had to **edit only 49 suggestions by hand (0.18%)**.

### 5. Duplicates
- **7,092 files (26.1%)** were flagged as possible duplicates.
- The sound comparison keeps remixes, live and instrumental versions apart from the original, even when the beginning of the song is the same.

### 6. Audio quality
26,130 files were checked (96.2%), and **3,181 (12.2%)** were flagged:

| Problem | Files flagged |
|---|---|
| Low quality (≤ ~140 kbps) | 2,833 |
| FLAC that is probably a converted MP3 (from the frequency cutoff) | 261 |
| Corrupted file (cannot be decoded) | 52 |
| Fake "high resolution" (the sound only reaches ~21 kHz, like a CD) | 32 |
| Low sample rate | 5 |

### 7. Albums
- **781 of 1,140 albums identified (68.5%)**: 754 through Deezer and 27 through iTunes.
- Of those from Deezer: 373 complete (49.5%), 157 with 80% or more of the tracks (20.8%) and 224 with less than 80% (29.7%).
- Overall, the library had **73.8% of the official tracks** of these albums (6,680 of 9,046). The app lists the missing ones.

### 8. Lyrics and covers
- **Lyrics:** found for 3,980 of 5,528 songs searched, or **72.0%**.
- **Covers:** 4,887 suggestions with a cover. 41 cover downloads failed (HTTP error at the source).

### 9. Organizing files
68,429 operations were recorded. This includes files that go along with the songs, such as `.lrc` lyrics and covers, so it is higher than the number of songs.

| Result | Operations |
|---|---|
| Completed (move or copy) | 58,295 |
| Undone at the user's request | 995 |
| Skipped: the source file no longer existed | 8,583 |
| Refused: the destination already existed (overwrite protection) | 366 |
| Access denied by the network folder | 189 |
| Error in the app itself | 1 |

- Leaving out the skipped and undone ones, **99.06% of the operations were completed** (58,295 of 58,851). The app itself failed **once (0.002%)**.
- 7 operations finished with a warning: tags (6) or cover (1) not written. The file was still moved.
- **About the 8,583 skipped:** 8,557 came from two "separate duplicates" tasks run 2 minutes apart on the same analysis. The second one tried to move files the first had already moved, and the app safely skipped each one.
- **About the 366 refused:** 130 came from a single run on 6 December. They were songs in a new folder that already existed in the library with the same name and size, so identical copies. The app overwrote nothing and left the files where they were.
- **Undo:** 995 of 995 operations reverted (**100%**).
- Average speed of **~255 items per minute** over the network.

### 10. Real case: merging two libraries (HDD → SSD)
On 4 December, the user merged an old library on a hard drive with the main one on an SSD. The app moved the files and separated the duplicates.

- **6,812 songs moved**, none overwritten. In 2,035 cases a file with the same name was already there, and the app saved the new one with "(2)" in its name instead of replacing it.
- **~6,100 pairs of duplicates resolved (~90%).** About 644 possible duplicates remained: the same song in album folders with different names, which the comparison did not match.
- The duplicates folder had **5 songs that were not duplicates (0.08%)**: four instrumentals or alternate mixes and one live version. Version 1.1.8 confused them with the original because the audio began the same way. The app only moved them to the duplicates folder and deleted nothing. They were lost when the user deleted the folder without reviewing it.
- **Fix in 1.1.9:** the sound comparison now respects version markers (remix, live, instrumental, extended and so on). The 5 real cases were repeated with the stored fingerprints: 1.1.8 matches all 5, 1.1.9 keeps all 5 apart, and a true duplicate used as a control is still detected. All 166 automated tests pass.

### 11. Real case: new music (6 December)
A full run on 1,077 new files (recent downloads and an old folder):

- Reading took 45 s. Sound and quality for 925 songs took ~9 min (35 quality alerts).
- Only 31 songs had tag problems and were searched online: 30 found, 1 with no answer from the service.
- 11 duplicates separated before organizing.
- Organizing: 1,490 operations completed (683 songs, 800 lyrics and 7 covers) and 130 refused because they already existed at the destination (identical copies, see section 9).

## What could be better

This list was written in December 2026, for version 1.1.9.

1. **Old organizing plans.** After running a plan, the app still lets you run another one based on the same analysis. That caused the 8,557 skipped operations. The fix is to mark the plan as used or ask for a new analysis first.
2. **Network drops.** The 387 sound check errors were recoverable. Retrying after a few seconds would solve most of them.
3. **Services that do not answer.** Searches with no answer from Last.fm and MusicBrainz could be repeated later without the user asking.
4. **Coverage of lyrics (72.0%) and albums (68.5%).** More lyrics sources, and an album search that accepts regional or deluxe editions, would raise these figures.
5. **Covers.** The 41 failed downloads could use another source automatically.
6. **Duplicates against the organized library.** When reading a new folder, the app only looks for duplicates inside it. The 130 identical copies only showed up when moving, as "destination already exists". Comparing with the destination library would catch this earlier.
7. **The "Try again" message.** When the destination already has an identical file, repeating does not help. The app should say it is an identical copy and offer to set it aside as a duplicate.
8. **Duplicates with different album names.** The ~644 left over from the merge are the same song in album folders with different names. Comparing by sound across albums would solve most of them.
9. **Repeated tasks at the same time.** On 6 December, two lyrics searches ran in parallel on the same analysis (one automatic and one manual). The app should prevent this or join them.
10. **Reviewing the duplicates folder.** The 5 songs in section 10 were deleted with the folder, without review. Showing the matching "original" next to each file, and a warning when the only reason is similar sound, would make it easier to check before deleting.

## How the figures were calculated

- **Sources:** the `library.db` database (tables `jobs`, `files`, `proposals`, `operations`, `albums`) and `tagwise.log`, both in the app's local folder.
- **Efficiency of each step:** items completed without error ÷ items processed. When the error came from outside the app (network drop, NAS permission, online service down), the step says so.
- **Speeds:** items ÷ total time of the tasks in that step.
- No file name, path or personal data was included in this report.
